---
name: xcelsior-gpu
description: Rent and manage GPU compute on Xcelsior directly from your agent — browse the marketplace, check published rates, estimate cost, launch and monitor instances, and check your wallet balance using the official TypeScript SDK.
---

# Xcelsior GPU Compute

Xcelsior is a GPU cloud where you rent verified GPUs, billed by the second (or run
serverless inference), and pay in CAD. Every GPU model has one published rate, the same
on every host, and it locks when the run starts. Every rental is on demand. This skill lets an agent drive the platform
through the official SDK — typed, with real error classes, rather than hand-rolled HTTP.

## Setup

1. Get an access token: open <https://xcelsior.ca/dashboard/mcp> (Quick Connect shows a
   token ready to copy) or go to Settings → API & SSH. Agent keys look like `xcel_ai_...`.
2. Export it. Quick Connect and the MCP CLI use `XCELSIOR_ACCESS_TOKEN`. The SDK
   README uses `XCELSIOR_API_TOKEN` for the same bearer value. Read whichever is set.
   ```bash
   export XCELSIOR_ACCESS_TOKEN="xcel_ai_..."
   ```
3. Install the SDK in the working directory:
   ```bash
   npm install @xcelsior-gpu/sdk
   ```

Construct a client once and reuse it:

```ts
import { XcelsiorApiClient } from "@xcelsior-gpu/sdk";

const token = process.env.XCELSIOR_ACCESS_TOKEN || process.env.XCELSIOR_API_TOKEN;
const client = new XcelsiorApiClient({ token });
```

The published client exposes `artifacts`, `auth`, `billing`, `inference`, `instances`,
`marketplace`, `marketplaceV2`, `serverless`, and `volumes`. Request arguments are
snake_case (`job_id`, `customer_id`, `gpu_model`), matching the API.

## Core operations

### Find a GPU

```ts
const listings = await client.marketplace.list();
const filtered = await client.marketplace.searchGet({
  gpu_model: "RTX 4090",
  min_vram: 24,
});
const v2 = await client.marketplaceV2.search({
  gpu_model: "RTX 4090",
  min_vram_gb: 24,
});
const rates = await client.billing.referencePricing();
```

V1 filtered search is `marketplace.searchGet`. V2 search is `marketplaceV2.search`.
The published rate card is `billing.referencePricing()`.

SDK versions up to 0.0.10 still list spot and reservation calls (`getSpotPrices`,
`getSpotHistory`, `createReservation`) and `instances.listTiers`. The platform no longer
sells spot or reserved rentals. Do not call them.

### Estimate cost before launching (always do this first)

```ts
const quote = await client.billing.estimateCost({
  gpu_model: "RTX 4090",
  duration_hours: 1,
});
```

Pass the GPU and duration you intend to launch. An empty call uses the spec default:
RTX 4090, 1 hour.

### Launch an instance

An agent key launches through a **launch plan** the user approves. Preparing a plan is
free and allocates nothing; the user approves it in their dashboard; then you execute
it. `client.instances.create` (`POST /instance`) refuses agent keys with
`409 launch_plan_required`, and an agent key cannot approve a plan itself.

The SDK has no typed launch-plan methods yet, so use its authenticated passthrough,
`client.fetch`, which sends your token like every other call:

```ts
const json = { "content-type": "application/json" };

// 1. Prepare the plan. Nothing is allocated or billed.
const plan = await (
  await client.fetch("/api/v1/launch-plans", {
    method: "POST",
    headers: json,
    body: JSON.stringify({
      name: "my-training-run",
      gpu_model: "RTX 4090",
      num_gpus: 1,
      max_runtime_minutes: 120,
    }),
  })
).json();
// plan.plan_id, plan.estimate.hourly_burn_micros (CAD micros per hour), plan.approval_url

// 2. Show the user the price and send them to approve it:
//    `https://xcelsior.ca${plan.approval_url}`. Wait until they say they have.

// 3. Execute the approved plan. Repeating this returns the same job, never a second one.
const run = await (
  await client.fetch(`/api/v1/launch-plans/${plan.plan_id}/execute`, {
    method: "POST",
    headers: json,
    body: JSON.stringify({ confirm: true }),
  })
).json();
// run.job.job_id
```

Executing before approval answers `409` with code `plan_not_approved`: ask the user
to approve, and do not retry in a loop. An expired quote answers `plan_expired`; prepare
a new plan. A plan
the user does not want is withdrawn with `POST /api/v1/launch-plans/{plan_id}/revoke`.

The plan body is the launch spec. A plan an agent prepares must carry a spending limit:
`max_runtime_minutes` or `max_spend_micros`, never both. The instance stops before the
limit is reached. Leave `pricing_mode` out: the only value the API accepts is
`"on_demand"`, the default, and anything else is refused with a `422`.

Other fields: `vram_needed_gb`, `whole_machine` (every GPU on one machine), `max_rate_micros`
(refuse the launch if the rate is higher), `placement_preference`, `volume_ids`, `image`,
`command`, `git_repo`, and `init_script`. Field names are snake_case. The request schema at
<https://docs.xcelsior.ca> is current; the `JobIn` type in SDK 0.0.10 is older than it.

### Watch, list, and stop instances

```ts
const all = await client.instances.list();
const one = await client.instances.get({ job_id: "JOB_ID" });
const logs = await client.instances.getLogs({ job_id: "JOB_ID" });

await client.instances.cancel({ job_id: "JOB_ID" });
```

### Check wallet balance

```ts
const wallet = await client.billing.getWallet({ customer_id: "CUSTOMER_ID" });
```

## Error handling

The SDK throws typed errors, so distinguish a real failure from a timeout:

```ts
import { XcelsiorApiError, XcelsiorApiTimeoutError } from "@xcelsior-gpu/sdk";

try {
  await client.instances.get({ job_id: "JOB_ID" });
} catch (err) {
  if (err instanceof XcelsiorApiTimeoutError) {
    // retry — the request may or may not have landed
  } else if (err instanceof XcelsiorApiError) {
    // err.statusCode / err.body carry the API's own message
  }
}
```

A `401` means the access token is missing or expired — mint a fresh one from Quick
Connect rather than retrying.

## Guardrails

- **Estimate the launch you mean.** Call `client.billing.estimateCost()` with that
  `gpu_model` and `duration_hours`. The plan's estimate is the price that
  will be charged; tell the user what it is when you ask them to approve.
- **Never ask the user for a way around approval.** If a plan is not approved, the
  launch does not happen. That is the design, not an error to work around.
- **Always set a limit.** Use `max_runtime_minutes` or `max_spend_micros`, sized to the
  task, so a forgotten instance stops itself.
- **Stop what you start.** Cancel idle instances; the user is billed per second, in CAD,
  while they run.
- **Never print or commit the access token.** Treat both env vars as secrets.
- **Do not invent fields.** If you are unsure of a parameter, read the request
  schema at <https://docs.xcelsior.ca> instead of guessing at the wire format.

## Full reference

Interactive API docs, request/response schemas, and more examples:
<https://docs.xcelsior.ca>
