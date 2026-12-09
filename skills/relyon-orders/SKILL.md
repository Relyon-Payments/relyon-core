---
name: relyon-orders
description: Record orders in a store app with @relyon/store-kit - the app's createOrder and its exactly-once claim, durable state, kit.reportFulfillment for shipped, delivered and canceled orders, and verifying Relyon webhooks on the kit's route.
---

# Relyon orders

<!-- BEGIN relyon-store-first-rules (generated from the shared rules source; edit it there) -->
If the request already chooses an integration (for example “use Relyon Core”), name that choice and proceed: “use Relyon Core” selects path (3). Do not repeat a question the request answered. Otherwise, before building, ask the user: 'Do you want to (1) accept card payments in your own app — no Relyon product catalog or shopping pages; (2) also list products so AI shopping agents can find and buy them; or (3) also have Relyon's kit build the shopping pages for you?' Don't choose for them. Then follow the matching quickstart.

## Choose the integration before applying kit guidance

Payments: https://core.getrelyon.com/docs/payments-quickstart and `relyon-payments`.
Products and agent selling: https://core.getrelyon.com/docs (catalog,
agent checkout and AI visibility are optional additions).
Shopping pages: https://core.getrelyon.com/docs/quickstart and `relyon-setup`.
Never install the kit or build catalog, /cart or shopping pages for payments only.
The kit-specific rules below apply only after the user chooses shopping pages.
Live payments support human buyers and agents in every integration after staff
approval and processor onboarding, with existing payment safety checks intact.
Use one secret key, kept server-side as RELYON_API_KEY; browser code never gets a key.

## Relyon Setup MCP: connect, then keep building

The Relyon Setup MCP (https://core.getrelyon.com/mcp; guide: https://core.getrelyon.com/docs/mcp)
is how a coding agent works with the merchant's Relyon account and dashboard. It is not a gate:
building and Test never wait for it. It is required for a complete setup and for Live.
Builders without it keep using the prompt blocks.

1) Only when no live Relyon Setup MCP connection exists, nudge the user to connect: OAuth through Relyon sign-in, or a connection key on hosts without OAuth. With a live connection, do not ask again: call `get_instructions` or `get_status` first, then proceed with the choice already stated.
2) Once connected, check Test and Live status with `get_status`.
3) Build, or carry on building.
4) Afterwards, pull `get_ranked_fixes` and `get_instructions`; update the kit if `get_instructions` says it is behind, apply the fixes and re-run `npx @relyon/store-kit doctor`.

Until it is connected, say this exact nudge in three places:

- in the start summary: "Connect to Relyon to see your dashboard and keep this store updated."
- at the keys/webhook step: "Connect to Relyon to see your dashboard and keep this store updated."
- before reporting the store done: "Connect to Relyon to see your dashboard and keep this store updated."

The Relyon Setup MCP connection is how your agent talks to your Relyon account and dashboard. The store still needs its own server-side Test key: you create it in your Relyon workspace at https://core.getrelyon.com/settings/api-keys (Account Settings → API keys) and save it in the host's secret settings as RELYON_API_KEY. Copying that key is expected; never paste it into chat. The connection never hands it out.

Sign-in: the client opens Relyon sign-in in a browser (create the Relyon account first if the
client's local sign-in window is short). A headless agent needs one interactive login (`/mcp` or
the client's login command). If the browser cannot reach localhost, paste the final redirect URL
back into the client where it supports that, or choose "Use a connection key" on the connect page. After a timeout or an expired session, run the same login again.

Ask before inventing: ask the owner anything the store brief leaves open (shop name, products,
shipping, tax, policies) before inventing placeholders. Send the answers through the Relyon Setup
MCP when connected, and replace any marked placeholders once answers exist.
Owner answers: ask the owner the verbatim questions, submit only confirmed answers (`answer_owner_questions` when connected); Test applies directly, Live waits for owner confirmation in the dashboard.
Live is read-only through the Relyon Setup MCP; Live changes stay in the dashboard.

When using the optional kit and uncertain about its version, run `npm view @relyon/store-kit version`.
Compare it with the store project's actually installed version; never downgrade.
Install the exact returned version with the project's package manager (npm install
--save-exact, pnpm add --save-exact, yarn add --exact, or bun add --exact), then run
`npx @relyon/store-kit doctor` afterward. If the lookup fails, say it is unavailable;
do not guess a latest version. Respect package-age holds without changing settings.

## Test setup and hand-over

- Start the store as a separate detached background process, using the host's
  process manager or `setsid nohup npm run start >store.log 2>&1 < /dev/null &`.
  Never run it in the agent's own foreground session. Stop a recorded PID;
  never use a `pkill` pattern that can match the shell issuing it.
- On a public Test URL, call `kit.ensureDomain(hostname)` and then
  `kit.verifyDomain(domain.hostname)` after the verification route is reachable.
  Domain verification is not only for Live.
- Say exactly “Test mode: no real money moves” when handing over a Test store.
  Never say shoppers can buy or pay for real while the store is in Test.
- Server-only `loadTestConfig` supplies both `apiKey` and `webhookSecret`.
  Wire them into `relyon.apiKey` and `rules.webhookSecret`; never expose either
  in browser code or agent prompts.
- With an environment API key, `webhook` never writes a secret file.
  A set `RELYON_WEBHOOK_SECRET` in environment or dotenv overrides key-only
  runtime recovery. Unset it, or update it in host settings, then restart.
  Rotation exits 1 if an override differs from the current secret. Do not
  treat that exit as a failed rotation: the endpoint may already be rotated.
  Never read or print the override value; never ask for it in an agent prompt.

## Relyon store-first rules

These seven kit rules are identical in every Relyon skill. They apply only to the shopping-pages integration, never to payments-only apps.

1. Install `@relyon/store-kit@0.1.63` from npm and mount its handlers on the app's own server (Express `@relyon/store-kit/express`, Next.js `@relyon/store-kit/next`, Hono `@relyon/store-kit/hono`).
2. Catalog, cart and pricing stay in the app: the app owns `listProducts`, `getProduct`, `priceCart` and `createOrder`. Relyon never prices a cart. It charges exactly the final amount the store sends.
3. Checkout runs on the store's own domain. The only Relyon element in the shopper's browser is the card fields component. Card numbers never touch the app's code, server or logs.
4. The app calls Relyon only from its server, and only for payment, agent verification, fraud and limits, and recording.
5. Agent activity reporting stays on: never stub, disable or throttle-to-zero the kit's event reporting.
6. Start in Test. Live is enabled by Relyon staff, never approved by the agent; after staff approval, the agent activates it at the merchant's explicit instruction (set the env vars by name, redeploy, run the Live doctor for shopping pages) and never asks for or pastes a Live secret key. Build before requesting keys: missing credentials defer credential-dependent verification, never the local build. Show checkout as **waiting for a Test secret key**, record pending checks honestly, and resume them after configuring a real Test secret key without rebuilding. Never fabricate a credential, payment or order.
7. No Relyon-hosted checkout, redirect to a Relyon page, CNAME, proxy, forwarding Worker or `quote.request`/pricing endpoint.

### Test defaults — not merchant policy

| Item | Test default |
| --- | --- |
| Brand | Store name, unless the merchant supplies another brand. |
| MPN | SKU, unless the merchant supplies another MPN. |
| Stock | Available unless told otherwise; no invented inventory count. |
| Returns/support, shipping, tax | Ask the owner first; until they answer, these are pending merchant items. Never invent them or submit placeholders as real policy data. |

Explicit merchant facts override these Test defaults. Proceed with local Test
building; ask before asserting missing merchant promises or syncing policies.
Never invent supplier claims, GTINs, tax treatment or policy terms. Pending
merchant information blocks only the checks that require it, not the build.
<!-- END relyon-store-first-rules -->

Reference only. Open a section when the quick start names it; no whole-skill prerequisite.

Contract: the approved public v1 contract dated **2026-10-30**, at
`https://core.getrelyon.com/v1/openapi.yaml` (another deployment:
`<service origin>/v1/openapi.yaml`).

The canonical API base is `https://core.getrelyon.com/api`; `/v1/orders`
therefore means `https://core.getrelyon.com/api/v1/orders`. The download URL
above and the store's own routes are separate. Retain operator-confirmed API
base overrides for other deployments.

For the quick start's purchase evidence and handover, verify
exactly-once recording, existing-order recovery across retries and restarts,
and fulfilment reporting for a Test agent order with a real Relyon order ID.
Use the actual `payment.order_id`, including for a store-page purchase. If no
order ID is returned, record that specific blocker, never invent an ID or
claim fulfilment reporting passed.

## createOrder: once per succeeded payment

The app writes `createOrder(cart, payment)`; the kit calls it after a payment
succeeds, on the store's own checkout (`kit.createPayment`) and on a paid agent
checkout (`/ucp`, `/acp`, `/mcp`).

- `cart` is the store's own priced cart that was charged. `payment` is the
  payment as Relyon reported it (`id`, `status: "succeeded"`, `amount`,
  `currency`, and more).
- **Exactly once:** before calling it, the kit claims the payment ID in its
  `state` store (`claimOrder`). Only the claim's winner calls `createOrder`.
  If `createOrder` throws, the kit releases the claim (`releaseOrder`) so a
  retry can create the order; `kit.createPayment` returns `orderError`.
- The claim is only as strong as the `state` store. The default is one
  process's memory. In production, use a shared store whose `claimOrder` is an
  atomic insert (see `relyon-setup`, `references/durable-state.md`).
- Make the app's own orders table unique on the payment ID as well, and return
  the existing order when it is already there.
- Record what the app needs to fulfill: lines, totals, the payment ID and,
  for agent checkouts, Relyon's order ID (below). Never store card data; the
  payment carries only the card brand and last four digits, when present.
- Fulfill from the order `createOrder` wrote, never from a thank-you page
  load or a browser message.

An example is in the `relyon-catalog` skill (`references/example-store.md`).

## Paid but the order is not saved

A succeeded payment is not a saved order. If `result.orderError` exists or
there is no saved `result.order.id`, preserve the payment evidence and say
exactly: "Your payment went through. Your order is still being placed".
Keep Pay disabled, link to order status, and recover with the same attempt,
cart, payment method, order reference and Idempotency-Key. A same-attempt
replay retries order placement without a second charge. Make `createOrder`
transactional and idempotent by payment ID; return the already saved order
when it exists. Do not claim completion or start fulfillment until the order
is saved.
Never start a second charge to recover an unsaved order.

`PaymentOutcomeUnknownError` is different: a charge may or may not have
succeeded. Preserve and replay the exact recorded attempt; say the payment
is being confirmed and not to pay again. Never say nothing was charged or
create an order based only on an uncertain answer. Once payment success is
known, a later outage must not erase that evidence.

## Report fulfillment

```js
await kit.reportFulfillment(relyonOrderId, {
  status: "shipped",                // "shipped" | "delivered" | "canceled"
  carrier: "ups",
  tracking_number: "1Z999AA10123456784",
  tracking_url: "https://www.ups.com/track?tracknum=1Z999AA10123456784",
});
```

- Shopping agents and dispute evidence read it. Send each change as it
  happens.
- The `Idempotency-Key` comes from the order and the update, so resending the
  same report is safe. Relyon problems and outages are thrown: keep the
  report in the app's own retry queue and send it again later.
- `relyonOrderId` is Relyon's order ID (`ord_…`). Relyon creates one for
  every succeeded payment: an agent checkout (UCP, ACP or MCP, including one
  handed off to the store's page) and a payment on the store's own checkout
  page (`pay_…`). The kit passes it to `createOrder` as `payment.order_id`
  (for agent checkouts today's server also uses it as `payment.id`). Save it
  on the app's order and use it to report fulfillment.
- If a payment ever arrives without `order_id`, there is nothing to report for
  it yet. Don't invent an order ID.
- Refunds: the contract has no operation for the app to report one. Relyon
  records refunds it makes itself.

## Verify Relyon webhooks on the kit's route

The kit serves `/relyon/webhooks`. Register it as described in
`relyon-agents` and set `rules.webhookSecret` from the one-time `secret`.
On every delivery the kit:

- verifies the `Relyon-Signature` (or today's `X-Relyon-Signature`) header, an
  HMAC-SHA256 over the exact raw body with a 300-second timestamp tolerance,
  using a constant-time comparison,
- answers `400` to a missing or bad signature, and refuses everything when no
  secret is configured,
- answers Relyon's `doctor.challenge` itself with the signed
  `Relyon-Doctor-Acknowledgement`, so the doctor's `webhook` check passes with
  the kit's route alone,
- refreshes agent rules on `agent_rules.updated` and answers `200` to other
  valid events without acting on them.

So the kit's route is not where orders come from: `createOrder` is. If the app
needs other events (refunds, disputes), add the app's own receiver as shown in
[the webhook receiver reference](references/webhook-receiver.md); it answers
the doctor's challenge too.

Keep secrets apart: each endpoint has its own, Test and Live have their own,
and none of them is ever logged, sent to the browser or committed.

The signature scheme, for the app's own receiver: the header is
`t=<unix seconds>,v1=<hex>`, where `v1` is the HMAC-SHA256 of
`<t>.<raw body>` keyed with the endpoint's whole secret. Full guide, with a
Node verifier, the events and the retry schedule:
https://core.getrelyon.com/docs/webhooks.md
