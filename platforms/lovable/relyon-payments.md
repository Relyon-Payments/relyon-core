<!-- Relyon skill relyon-payments for Lovable (1 of 7). Generated from the Relyon skills pack; paste the whole file. -->

# Relyon payments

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

## Building on Lovable

Read this first. It says what of the Relyon skill below works on Lovable.

- A Lovable app is a browser app. Its server code runs in Supabase Edge
  Functions (Deno), at the Supabase project's own URL, not at the store's
  domain. Lovable's hosting serves the app's pages and can't run the kit's
  handlers on the store's domain paths.
- **Works in functions (untested on Lovable so far):** creating the kit with
  `npm:@relyon/store-kit@0.1.63`, `priceCart` and `createOrder` reading the app's
  Supabase tables, `kit.syncCatalog`, `kit.cardFields`, `kit.createPayment`
  and `kit.reportFulfillment`. Use the two checkout functions in the
  "Checkout on a builder platform" section.
- **Doesn't work here:** the kit's agent and discovery routes
  (`/.well-known/ucp`, `/ucp/*`, `/acp/*`, `/mcp`, `/llms.txt`,
  `/sitemap-products.xml`, `/.well-known/relyon-verification`) must be served
  by a server on the store's own domain. Lovable can't do that today, so a
  Lovable store takes card payments on its own checkout page but agents can't
  check out through it. Tell the merchant so, and that agent checkout needs the
  store to run on a server it controls (Express, Next.js or Hono). Don't build
  anything to imitate those routes.
- Domain verification: use the TXT record.
- Keep `RELYON_API_KEY` (a `rly_test_…` key) in Supabase's function secrets,
  never in the Lovable app's code or environment variables the browser can read.
- Functions are short-lived: use a durable `events.store` and `state` (Supabase
  tables) and call `await kit.events.flush({ force: true })` before each
  function returns. Agent activity reporting stays on.
- `@relyon/store-kit` is the intended npm package. If it can't be installed,
  stop and tell the merchant; don't recreate it.


For payments only, follow https://core.getrelyon.com/docs/payments-quickstart.md.
That is the shared, maintained quickstart; do not duplicate its implementation
from an old example. No kit, catalog, feed, doctor or /cart page is required.
Products and agent selling and kit-built shopping pages are optional additions,
not payment prerequisites.

Read the public contract at https://core.getrelyon.com/v1/openapi.yaml
(or `<service origin>/v1/openapi.yaml`). Use the currently served contract,
not a copied historical version. Versions are dated: send
`Relyon-Version: 2026-11-21`. A key is pinned to the version current when it was
created; the previous version, `2026-10-30`, is still accepted during the
project-space rename window.

1. Use one secret key, kept server-side as `RELYON_API_KEY`; browser code gets
   only the payment session's client token, never a key. Never request secret
   values in an agent prompt.
   Create the Test key at https://core.getrelyon.com/settings/api-keys
   (Account Settings → API keys); init never creates one.
2. Use https://core.getrelyon.com/api/v1/payment_sessions with an idempotency key
   and the amount, currency and your order reference.
3. Pass the client token to hosted card fields. Card numbers go directly to
   the processor, never through your server, Relyon's API or logs.
4. Send the encrypted result to your server; call `/v1/payments` with
   `payment_method.type: "hosted_card"`, `payment_session`, `encrypted_data`
   and `key_id`. Include your order's cart breakdown and final amount; the
   cart body is order data, not a Relyon catalog or a shopping-page requirement.
5. Verify webhooks before trusting a payment. Register an https endpoint with
   `POST /v1/webhook_endpoints` (`url`, `events`, an `Idempotency-Key`); its
   one-time `secret` goes in server-side secret settings as
   `RELYON_WEBHOOK_SECRET`, never printed, logged or committed. Read the
   `Relyon-Signature` header, falling back to `X-Relyon-Signature` (what Relyon
   sends today): `t=<unix seconds>,v1=<hex>`, where `v1` is the HMAC-SHA256 of
   `<t>.<raw body>` keyed with the whole secret. Verify the raw request body
   before parsing it, compare in constant time, refuse timestamps more than
   300 seconds off, answer 2xx quickly and de-duplicate on the event `id`.
   Mark an order paid only on a verified `payment.succeeded`, never because
   the shopper's browser returned to your page. Verifier code, events and
   retries:
   https://core.getrelyon.com/docs/webhooks.md
6. Retry unknown payment outcomes using the original idempotency key and
   identical request, never a new charge. Confirm recorded outcomes before
   saying payment succeeded.

Each workspace has one project space, selected automatically for sessions,
payments and refunds; to run another store, create another workspace. Only an
older workspace with more than one project space needs
`Relyon-Project-Space: prj_…` or
`Relyon-Project-Space-Hostname: your verified hostname`; otherwise it gets
`400 project_space_required`. A key limited to one project space always uses it.
Optional product-selling policies use `/v1/project_space_policies`.

Live payments work for payments-only human-buyer apps and agents alike.
Staff approval, an active onboarded processor, Live keys, payment limits and
existing safety checks still apply. Never ask for or display Live secret values;
the user sets them in deployment secrets. Activate Live only on explicit instruction.
Test mode: no real money moves.
