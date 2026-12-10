<!-- Relyon skill relyon-checkout for Lovable (4 of 7). Generated from the Relyon skills pack; paste the whole file. -->

# Relyon checkout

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

1. Install `@relyon/store-kit@0.2.0` from npm and mount its handlers on the app's own server (Express `@relyon/store-kit/express`, Next.js `@relyon/store-kit/next`, Hono `@relyon/store-kit/hono`).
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
  `npm:@relyon/store-kit@0.2.0`, `priceCart` and `createOrder` reading the app's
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


Reference only. Open a section when the quick start names it; no whole-skill prerequisite.

Contract: the approved public v1 contract dated **2026-10-30**, at
`https://core.getrelyon.com/v1/openapi.yaml` (another deployment:
`<service origin>/v1/openapi.yaml`). The kit calls `POST /v1/payment_sessions` and
`POST /v1/payments` for the app.

The canonical API base is `https://core.getrelyon.com/api`; `/v1/payments`
therefore means `https://core.getrelyon.com/api/v1/payments`. The download URL
above and the store's own routes are separate. Retain operator-confirmed API
base overrides for other deployments.

For the quick start's checkout and Test purchase, wire transactional
`createOrder` and read-only `findOrderByPaymentId`
here as checkout prerequisites, not as a deferred placeholder: a successful
purchase must save its order and safely replay it. The orders reference covers broader
order recovery and fulfilment behavior. Shipping regions, rates and tax come from the
merchant: ask, and check what `relyon-store-brief.md` says, but never invent
them.

## Facts first: types, money, channels and the card fields

Everything here is exported by `@relyon/store-kit`; don't read the package's
build output to find it.

| Name | What it is |
| --- | --- |
| `Cart` | The priced cart `priceCart` returns: `currency`, `lines`, optional `discounts`, `shipping_options`, `shipping_option_id`, `shipping_address`, and `totals`. |
| `CartLine` | One priced line of a `Cart` (`merchant_product_id`, `title`, `quantity`, `amount`, optional `id`, `unit_amount`, `discount`, `options`). There is no `LineItem` type in the kit. |
| `CartLineInput` | One line `priceCart` receives: `{ product_id, quantity, options? }`. |
| `Address` | The shipping address (see [The address shape](#the-address-shape)). |
| `PaymentChannel` | `"web" \| "google" \| "chatgpt" \| "mcp" \| "agent"`. |
| `PriceCart`, `CreateOrder`, `FindOrderByPaymentId` | The app's functions the kit calls. |
| `CreatePaymentResult` | What `kit.createPayment` returns. |
| `CheckoutStateStore`, `AgentEventStore` | The durable stores (below). |

- **Money** is an integer in minor units (cents for USD, whole yen for JPY).
- **Currency** is an ISO 4217 code in upper case (`"USD"`, never `"usd"` or
  `"$"`). One cart has one currency: `cart.currency`, `cart.totals.currency`
  and the `currency` passed to `kit.cardFields` are the same code.
- **Channel.** Leave `channel` out on the store's own checkout: it is `web`.
  For a handed-off shopper pass the `channel` that `kit.landing` returned
  (`google` for UCP, `chatgpt` for ACP, `mcp` for MCP, `agent` for another
  agent). Never set it from a browser value.
- **Card fields** come from one Relyon script, served next to the API at
  `https://core.getrelyon.com/api/public/relyon-card-fields.js`.
  `kit.cardFields(...)` returns the script tag and the `<relyon-card-fields>`
  element for a fresh payment session; put `fields.html` in the page. The app
  never writes that URL itself and never builds its own card inputs.

```ts
import { StoreRefusal, type Address, type Cart, type CartLine, type CartLineInput, type PaymentChannel, type PriceCart } from "@relyon/store-kit";

const PRODUCTS: Record<string, { title: string; unitAmount: number }> = {
  "lavender-candle": { title: "Lavender candle", unitAmount: 2400 },
};
const GROUND = { id: "ground", label: "Ground (3-5 days)", amount: 599 };

export const priceCart: PriceCart = async (lines: CartLineInput[], address: Address | null, coupons: string[]) => {
  const currency = "USD"; // ISO 4217, upper case
  if (coupons.length > 0) throw new StoreRefusal("coupon_invalid", "That code isn't valid.", 422);
  const priced: CartLine[] = lines.map((line, index) => {
    const product = PRODUCTS[line.product_id];
    if (!product) throw new StoreRefusal("product_unavailable", "That product isn't sold here.", 422);
    return {
      id: `line_${index + 1}`,
      merchant_product_id: line.product_id,
      title: product.title,
      quantity: line.quantity,
      unit_amount: product.unitAmount,
      amount: product.unitAmount * line.quantity, // minor units
    };
  });
  const subtotal = priced.reduce((sum, line) => sum + line.amount, 0);
  const shipping = address ? GROUND.amount : 0;
  const cart: Cart = {
    currency,
    lines: priced,
    shipping_options: [GROUND],
    ...(address ? { shipping_option_id: GROUND.id, shipping_address: address } : {}),
    totals: { currency, subtotal, discount: 0, shipping, tax: 0, total: subtotal + shipping },
  };
  return cart;
};

// The only values a payment channel can take.
export const CHANNELS: readonly PaymentChannel[] = ["web", "google", "chatgpt", "mcp", "agent"];
```

## Durable state the kit relies on

The kit keeps five kinds of state. The defaults hold them in one process's
memory, which is fine for a local Test run only. A deployed store, or any app
with more than one server process, gives the kit shared stores that survive
restarts (`state` and `events.store` when creating the kit; see `relyon-setup`
and its durable-state reference for Postgres).

| State | Where it lives | What it must guarantee |
| --- | --- | --- |
| Checkout records | `CheckoutStateStore` `get`, `byAgentCheckoutId`, `put` | `put` saves the whole `CheckoutRecord` and `get` returns it unchanged (including `orderPending`, `handoffToken` and `handoffTokenAt`); `byAgentCheckoutId` finds the newest record for Relyon's agent checkout ID. |
| Exactly-once order claims | `claimOrder`, `completeOrder`, `releaseOrder`, `orderClaimStatus` | `claimOrder` is one atomic statement: exactly one caller gets `true` per payment ID across every process. An unfinished claim may be taken over only after `leaseMs`; a claim marked by `completeOrder` never is. `releaseOrder` frees the claim only while `claimId` still holds it. `orderClaimStatus` answers `"created"`, `"creating"` or `null`. |
| Payment records and idempotency | `getStorePayment`, `putStorePayment` (both or neither) | Keyed by the payment's `Idempotency-Key` (derived from the order reference and attempt); saved before the kit answers, so another server never tells a charged shopper "nothing was charged". |
| Hand-off token claims | `claimHandoffToken` (and `setHandoffToken`) | `claimHandoffToken` returns `true` once per token digest until `expiresAt`, across every process (a unique insert). `setHandoffToken` is one compare-and-set on the record's current token and inputs that also sets `handoffTokenAt` and `updatedAt` to `now`. |
| Agent events | `AgentEventStore` `append`, `peek`, `remove`, `size` | Events stay, in order, until Relyon accepted them (`remove` is called only then); a repeated `id` is ignored; `append` is never a no-op. |

The app's own orders table is separate: make it unique on Relyon's payment ID.

```ts
import type { AgentProtocol, CheckoutRecord, CheckoutStateStore, StorePaymentRecord } from "@relyon/store-kit";

/** The app's database client: one parameterized statement, rows back. */
export type Sql = <Row = Record<string, unknown>>(text: string, params?: unknown[]) => Promise<Row[]>;

export function checkoutState(sql: Sql): CheckoutStateStore {
  return {
    async get(protocol: AgentProtocol, sessionId: string) {
      const [row] = await sql<{ record: CheckoutRecord }>(
        "select record from relyon_checkouts where protocol = $1 and session_id = $2", [protocol, sessionId]);
      return row?.record ?? null;
    },
    async byAgentCheckoutId(agentCheckoutId: string) {
      const [row] = await sql<{ record: CheckoutRecord }>(
        "select record from relyon_checkouts where agent_checkout_id = $1 order by updated_at desc limit 1", [agentCheckoutId]);
      return row?.record ?? null;
    },
    async put(record: CheckoutRecord) {
      await sql(`insert into relyon_checkouts (protocol, session_id, agent_checkout_id, record, updated_at)
        values ($1, $2, $3, $4, $5) on conflict (protocol, session_id) do update
        set agent_checkout_id = excluded.agent_checkout_id, record = excluded.record, updated_at = excluded.updated_at`,
        [record.protocol, record.sessionId, record.agentCheckoutId, JSON.stringify(record), record.updatedAt]);
    },
    // Exactly once: one atomic statement; an unfinished claim is taken over only after its lease.
    async claimOrder(paymentId, options) {
      const claimId = options?.claimId ?? null;
      const now = options?.now ?? Date.now();
      const expiresAt = options ? now + options.leaseMs : null;
      const rows = await sql(`insert into relyon_order_claims (payment_id, claim_id, created, expires_at)
        values ($1, $2, false, $3) on conflict (payment_id) do update
        set claim_id = excluded.claim_id, expires_at = excluded.expires_at
        where not relyon_order_claims.created and relyon_order_claims.expires_at <= $4
        returning payment_id`, [paymentId, claimId, expiresAt, now]);
      return rows.length === 1;
    },
    async completeOrder(paymentId: string) {
      await sql("update relyon_order_claims set created = true, expires_at = null where payment_id = $1", [paymentId]);
    },
    async releaseOrder(paymentId: string, claimId?: string) {
      await sql("delete from relyon_order_claims where payment_id = $1 and not created and ($2::text is null or claim_id = $2)",
        [paymentId, claimId ?? null]);
    },
    async orderClaimStatus(paymentId: string, now: number) {
      const [row] = await sql<{ created: boolean; holding: boolean | null }>(
        "select created, expires_at > $2 as holding from relyon_order_claims where payment_id = $1", [paymentId, now]);
      if (!row) return null;
      return row.created ? "created" : row.holding ? "creating" : null;
    },
    // Payment records, by Idempotency-Key.
    async getStorePayment(idempotencyKey: string) {
      const [row] = await sql<{ record: StorePaymentRecord }>(
        "select record from relyon_store_payments where idempotency_key = $1", [idempotencyKey]);
      return row?.record ?? null;
    },
    async putStorePayment(idempotencyKey: string, record: StorePaymentRecord) {
      await sql(`insert into relyon_store_payments (idempotency_key, record) values ($1, $2)
        on conflict (idempotency_key) do update set record = excluded.record`, [idempotencyKey, JSON.stringify(record)]);
    },
    // Hand-off tokens: one attributed landing per token digest, across every process.
    async claimHandoffToken(tokenDigest, { expiresAt }) {
      const rows = await sql(`insert into relyon_handoff_claims (token_digest, expires_at) values ($1, $2)
        on conflict (token_digest) do nothing returning token_digest`, [tokenDigest, expiresAt]);
      return rows.length === 1;
    },
  };
}
```

It uses the `relyon_checkouts` and `relyon_order_claims` tables from the
`relyon-setup` durable-state reference, plus two more:

```sql
create table if not exists relyon_store_payments (
  idempotency_key text primary key,
  record jsonb not null
);
create table if not exists relyon_handoff_claims (
  token_digest text primary key,
  expires_at bigint not null -- the kit's clock (ms)
);
```

A claim taken without a lease (`options` absent) never expires. Expired
hand-off claims (`expires_at` in the past) may be deleted by a cleanup job.

## A replayed payment: `already_created` and the existing order

A retry, reload or background job replays a payment with the same
`orderReference`, so Relyon returns the same payment and nothing is charged
again. When that payment's order was already saved by an earlier call,
`kit.createPayment` answers `orderCreated: false` and
`orderStatus: "already_created"`: the order exists, and `createOrder` was not
called again. Treat it as paid with its order saved.

To get that order back on the replay, give the kit the optional, read-only
`findOrderByPaymentId` when creating it. It must only look the order up by the
payment ID that `createOrder` received, never create one, and return `null`
when there is none. On `already_created` the kit puts what it returns in
`result.order`; if it is missing, returns `null` or throws (the error is
logged), `result.order` is absent and the payment still counts as succeeded.
`orderStatus: "in_progress"` means another request is still creating the order:
keep the checkout pending and ask again.

```ts
import { createStoreKit, type Cart, type CreatePaymentResult, type PaymentLike, type PriceCart, type StoreKit } from "@relyon/store-kit";

interface Order { orderNumber: string; paymentId: string }
const orders = new Map<string, Order>(); // the app's orders table, unique on the payment ID

// storeUrl: the store's own origin from the required STORE_PUBLIC_URL (no example default).
export function createKit(apiKey: string, priceCart: PriceCart, storeUrl: string): StoreKit {
  return createStoreKit({
    relyon: { baseUrl: "https://core.getrelyon.com/api", apiKey },
    store: { name: "Example Candle Co", hostnames: [new URL(storeUrl).hostname], publicUrl: storeUrl },
    priceCart,
    createOrder: (cart: Cart, payment: PaymentLike) => {
      const order = { orderNumber: `#${1000 + orders.size + 1}`, paymentId: payment.id };
      orders.set(payment.id, order);
      return order;
    },
    findOrderByPaymentId: (paymentId: string) => orders.get(paymentId) ?? null,
  });
}

export function savedOrder(result: CreatePaymentResult): Order | null {
  if (result.payment.status !== "succeeded") return null;
  if (result.orderStatus === "created" || result.orderStatus === "already_created") return (result.order as Order | undefined) ?? null;
  return null; // in_progress or failed: still pending, replay the same attempt
}
```

## Test purchases, end to end

1. **The card fields.** The server calls `kit.cardFields({ amount, currency,
   orderReference })` and puts `fields.html` in the checkout page. That loads
   the Relyon card-fields script and its `<relyon-card-fields>` element, which
   fires `relyon-ready` when it can be used.
2. **The Test card.** A new sandbox has no processor account, so in Test the
   element shows "Test mode: no card details are collected" instead of card
   inputs. Nobody types a card number. `tokenize()` resolves to a mock
   `hosted_card` payment method that only the Test processor accepts. A
   sandbox that Relyon staff connected to a processor's own test account shows
   that processor's card inputs instead: use only that processor's published
   test card numbers there. Never enter a real card in Test.
3. **The outcome is set by the amount.** The Test processor reads the last two
   digits of `totals.total` in minor units: `…02` is declined
   (`card_declined`), `…19` is declined (`insufficient_funds`), `…65` is
   declined (`authentication_required`), and `…99` is a processor error whose
   outcome is unknown (handle it like any "may have gone through" answer).
   Every other amount succeeds. Use a price such as 24.00 for the happy path
   and a cart ending in `02` to see a decline.
4. **A successful Test purchase looks like this:** `result.payment.status` is
   `"succeeded"`, `result.payment.livemode` is `false`, `result.payment.id`
   starts with `pay_`, `result.payment.channel` is `"web"` (or the hand-off
   channel), `result.orderCreated` is `true` with `orderStatus: "created"`, and
   the app's orders table has exactly one order holding that payment ID.
   Replaying the same order reference returns the same payment ID with
   `orderStatus: "already_created"`, and no second order or charge appears.
5. If the payment is refused with `processor_not_configured`, the sandbox
   can't take Test payments yet; record it as blocked (see `relyon-go-live`).

## The address shape

`Address` is the **shipping** address: what `priceCart` receives (or `null`
before one is known) and what a cart's `shipping_address` holds. It has
`name`, `line1`, optional `line2`, `city`, optional `region`, `postal_code`
and `country`, and nothing else:

- `region` is the state, province or county. There is no `state` field.
- `country` is a two-letter ISO 3166-1 code in upper case (`"US"`).
- There is no email, phone or billing address. Keep the shopper's email and
  phone in the app's own order record; the card fields handle what the
  processor needs.
- `shipping_address`, `shipping_options` and `shipping_option_id` apply only to
  goods that are shipped. A pickup option has no address, and `priceCart` must
  price a cart without one.
- Unknown fields are refused, so map a form explicitly rather than spreading
  it into the address.

```ts
import type { Address } from "@relyon/store-kit";

/** A typical checkout form. */
interface CheckoutForm {
  fullName: string;
  email: string;
  phone?: string;
  street: string;
  apartment?: string;
  city: string;
  state?: string;
  zip: string;
  country: string;
}

export function shippingAddress(form: CheckoutForm): Address {
  // form.email and form.phone stay in the app's own order record.
  return {
    name: form.fullName.trim(),
    line1: form.street.trim(),
    line2: form.apartment?.trim() || undefined, // left out of the JSON when empty
    city: form.city.trim(),
    region: form.state?.trim() || undefined, // region, not state
    postal_code: form.zip.trim(),
    country: form.country.trim().toUpperCase(), // "US"
  };
}
```

## The flow

1. The shopper builds a cart in the app. The app stores it server-side.
   Required storefront pages: /, /products/<id>, /cart, /checkout and the policy pages. /cart is a real server-rendered or routed page that answers 200, lists the cart's line items (or an empty state) and links to /checkout. A drawer may also exist but does not replace /cart.
2. The app's checkout page (default path `/checkout`, on the store's domain)
   prices the cart with the app's own `priceCart` and shows every line,
   discount, shipping, tax and the total.
3. The server calls `kit.cardFields(...)` for exactly that total and puts the
   returned HTML in the page.
4. In the browser, `tokenize()` turns the card into a payment method. The page
   sends the order reference and the payment method, and nothing else, to the
   app's server.
5. The server re-prices the stored cart, checks the total hasn't changed,
   records the attempt and calls `kit.createPayment(...)`. On success the kit
   calls `createOrder` once.
6. If the answer is lost anywhere (store to Relyon, or browser to store), the
   checkout stays "pending": the page keeps Pay disabled, points to the order
   status and asks the server, which only replays the recorded attempt.

The server half is the checkout flow reference (`references/checkout-flow.md`, below)
(`checkout-flow.js`); a complete server is in the `relyon-setup` skill
(`references/express-server.md`); the browser script is in
the checkout page reference (`references/checkout-page.md`, below).

## priceCart: the store prices every cart

The kit calls the app's `priceCart` for every agent checkout step and every
hand-off landing; the app calls it for its own checkout page too.

```js
async function priceCart(lines, address, coupons, context) { /* returns a Cart */ }
```

- `lines`: `[{ product_id, quantity, options? }]`. `product_id` is the app's
  `merchant_product_id`.
- `address`: the shipping address, or `null` before the shopper or agent gave one.
- `coupons`: codes to apply (validate them; refuse unknown ones).
- `context`: `{ protocol, operation, shippingOptionId, agentCheckoutId }`.
  `protocol` is `ucp`, `acp`, `mcp` or `web`.

Return a `Cart` with one line per input line, in the same order:

```json
{
  "currency": "USD",
  "lines": [
    { "id": "line_1", "merchant_product_id": "lavender-candle", "title": "Lavender candle", "quantity": 2, "unit_amount": 2400, "amount": 4800 }
  ],
  "discounts": [{ "code": "WELCOME10", "label": "10% off your first order", "amount": 480 }],
  "shipping_options": [{ "id": "ground", "label": "Ground (3-5 days)", "amount": 599 }],
  "shipping_option_id": "ground",
  "totals": { "currency": "USD", "subtotal": 4800, "discount": 480, "shipping": 599, "tax": 302, "total": 5221 }
}
```

It must add up: the lines' `amount` sum to `totals.subtotal`, `discounts` sum
to `totals.discount`, and `totals.total` is subtotal − discount + shipping +
tax, all integers in minor units, with matching currencies. Relyon checks the
sums and charges exactly `totals.total`; it never changes a price. To refuse a
cart (out of stock, invalid option or coupon), throw
`new StoreRefusal(code, message, status)` from `@relyon/store-kit`: agents get
it in their protocol's error format.

## Card fields on the store's page

```js
const fields = await kit.cardFields({ amount: cart.totals.total, currency: cart.currency, orderReference });
// fields.html = fields.scriptTag + fields.element; fields.session is the payment session
```

- Creates a fresh payment session (`POST /v1/payment_sessions`) for exactly
  that amount. Sessions are single use: call it on every page render and
  every new attempt.
- `orderReference` is the app's own reference for this checkout attempt. Store
  it server-side with the cart.
- Optional: `fieldStyles` (styling passed to the fields), `elementId`,
  `metadata` (no card or personal data).
- `fields.html` is the only Relyon markup in the page. Don't load other Relyon
  scripts, frames or pages in the shopper's browser.
- Throws `PaymentUnavailableError` when Relyon can't be reached. Creating card
  fields never charges, so show "try again shortly"; never fall back to
  collecting card data yourself.

## createPayment: charge the store's total

```js
const result = await kit.createPayment({
  cart,                 // re-priced on the server just now; totals.total is charged
  paymentMethod,        // exactly what tokenize() returned, unchanged
  orderReference,       // same reference the card fields were created for
  channel, agentCheckoutId, // from kit.landing for a handed-off shopper; omit otherwise
  request,              // the shopper's Web Request, so agent rules apply at the edge
});
```

- The `Idempotency-Key` is derived from `orderReference`: retrying with the
  same reference never charges twice and returns the same payment. A new
  attempt after a decline needs a new reference and new card fields.
- Re-price the stored cart before charging. If the total changed since the
  card fields were created, don't charge: show the new total, create new card
  fields and get the shopper's confirmation again.
- `result.payment.status === "succeeded"`: the kit called `createOrder` once
  (`result.orderCreated`, `result.order`). `result.orderError` means the
  payment succeeded but `createOrder` threw: the shopper was charged, so show
  it as pending (never "didn't go through"), keep the attempt (cart and
  payment method) and replay it with the same reference, which charges
  nothing new and retries the order. A replay whose order already exists
  answers `orderStatus: "already_created"` (see
  [A replayed payment](#a-replayed-payment-already_created-and-the-existing-order)).
- Any other status: nothing to fulfill. Tell the shopper and let them retry.
- `PaymentOutcomeUnknownError`: Relyon answered `202 pending`, timed out,
  failed or sent an unusable reply, so **a charge may have succeeded**. It
  carries `orderReference`, `idempotencyKey` and `reason`. Keep the open
  checkout and the exact attempt (the same cart and payment method), tell the
  shopper the payment is being confirmed and not to pay again, and replay
  that same attempt with the same reference (from the page or a background
  job) until Relyon gives a final answer. The replay reuses the
  `Idempotency-Key`, so it never charges twice. Never start a new reference,
  re-price into a different cart, create an order, or tell the shopper
  nothing was charged on this error.
- Other errors: `AgentRefusedError` (`agent_refused` or `channel_paused` from
  the store's agent rules) and `RelyonProblemError` with a `code`:

| Code | What to do |
| --- | --- |
| `amount_mismatch` | The amount differs from the payment session or the cart doesn't add up. Fix `priceCart`, create new card fields and charge again. Nothing was charged. |
| `processor_not_configured` | No processor account in this environment yet. Relyon staff set it up; report it (see `relyon-go-live`). |
| `card_data_rejected` | A request carried something that looks like card data. Remove it; never rename or encode it. |
| `idempotency_key_reused` | The same order reference was used with a different cart or amount. Use a new reference for a new attempt. |
| `permission_denied` | The key lacks a scope. Report it; don't switch keys. |

**One cart shape:** agent checkout and `POST /v1/payments` both accept the
contract `Cart` (`currency` in any case, line `id`/`merchant_product_id`,
shipping options and address, terms) that the app's `priceCart` returns.
Leave `paymentCartFormat` unset (the default is `contract`). The old
`paymentCartFormat: "server-legacy"` still works but is deprecated: the kit
logs a warning at startup and Relyon answers with a deprecation header.
Missing discount, shipping or tax totals count as 0, and harmless extra
fields (such as `notes`) are ignored; fields that try to set an amount
(`price`, `total`, `tax_amount`, ...) are still refused, naming the field.

For known charged but unsaved orders show exactly:
"Your payment went through. Your order is still being placed".
Keep Pay disabled and the original attempt; retry order placement with that
same reference, never a second charge. Unknown payment outcomes instead keep
the cautious confirmation message. Neither case permits a completed-order or
fulfillment claim before a saved order exists.

## Lost answers, retries and reloads: never two charges

Use `checkout-flow.js` (checkout flow reference (`references/checkout-flow.md`, below))
or keep the same guarantees in the app's own code:

- Record the attempt (cart and payment method) with one conditional write
  before calling `createPayment`. Only the request that wins it sends.
- After that, every retry, second click, status check, background job or
  reload replays that recorded attempt with the same order reference, so the
  `Idempotency-Key` is the same. A new payment method from the browser is
  ignored.
- The browser treats a lost connection, a timeout, a `5xx` or `pending` as
  "the payment may have gone through": keep Pay disabled, say so, link to the
  order status and keep asking the server. Enable Pay again only when the
  server says nothing was sent (`open`).
- Remember the shopper's order reference (a cookie or local storage). A
  reload while it is pending shows its status, never new card fields.
- Only a final answer closes a checkout: a declined payment, or a refusal of
  the first send. Then a reload starts a new checkout with a new reference.

## Hand-off landings (`relyon_cart`)

Policy setup is explicit, not a checkout-read side effect: follow the complete
print-on-demand example in `relyon-setup`. Saved privacy/terms links and supported
shipping/return links travel in existing protocol `links`; do not invent policy
summary properties. Contact uses `support.url`, `support.email`, `support.phone`.
Only describe `defective_only` as defects/damage-only, including its reporting
window and cost. Zero days promises no reporting period; `none` accepts no
returns. Keep plain-text conditions intact and never insert them as active HTML.

When an agent hands a shopper over to the store to finish paying, the shopper
lands on the store's checkout path with `?relyon_cart=…`.
`await kit.landing(request)` returns:

- `attributed: true`, `cart` (re-priced through `priceCart` just now),
  `inputs`, `agentCheckoutId`, `protocol` and `channel` for a valid link.
  Charge with `channel` and `agentCheckoutId` from it.
- `refusal` when `priceCart` refused the landed cart (show its message).
- `attributed: false` for no, expired or tampered links: a normal checkout
  with the app's own cart. It never throws because of the link.

The kit records the landing as agent activity. Links come from
`kit.handoffUrl(protocol, sessionId)` (see `relyon-agents`).

The same call lands a Google cart transfer (`?relyon_transfer=…`, never
attributed) and accepts a URL, `URLSearchParams` or a Next.js `searchParams`
object as well as a `Request`. Show `landing.inputs` (variant lines carry their
`options`) and put the checkout marker `data-relyon-cart-items` on the page:
see `references/checkout-page.md`.

## Google Merchant trust facts

Before Google Live checkout, ask the merchant for real legal identity, postal/support
details, shipping origin/timing/costs, return destination/window/fees and proof each
reference price was charged for 30 days. Never invent facts or generate reviews. Publish
substantive shipping, returns, privacy and terms on the verified origin with footer links;
disclose identity and charges before payment and remove test/dummy/sample products.
Server-rendered pages and JSON-LD must match feed/checkout price, currency and availability.

Follow Core's `google_trust` and `google_account_issues` from `npx @relyon/store-kit doctor
--live`; do not duplicate heuristics or edit storefront copy. The merchant resolves account
issues in Merchant Center and reconnects if access is denied, not treats them as clean.

## Never

- Never take a price, total or discount from the browser or from an agent
  message; always re-price on the server.
- Never enable Pay again, start a new order reference or tell the shopper the
  payment didn't go through after a payment was sent, unless the server has a
  final answer.
- Never fulfill on a thank-you page load alone. A succeeded `createPayment`
  result and `createOrder` are the record of payment.
- Never collect card numbers in the app's own inputs, and never log the
  payment method object.

## Checkout on a builder platform

The checkout page is one of the app's own pages. Three server functions do the
Relyon work: `checkout-session` prices the shopper's cart and creates the card
fields, `checkout-pay` re-prices and charges, and `checkout-confirm` reports a
payment's outcome (replaying the attempt already sent, never a new one). The
page never sends a price. `checkout-flow.js` is in `relyon-checkout`
(`references/checkout-flow.md`).

```js checkout-functions.js
// Web-standard handlers for three server functions. Only these talk to Relyon.
import { PaymentUnavailableError, StoreRefusal } from "@relyon/store-kit";
import { createCheckoutFlow } from "./checkout-flow.js";

const json = (status, body) =>
  new Response(JSON.stringify(body), { status, headers: { "content-type": "application/json" } });

/**
 * `priceCart` is the app's own (relyon-checkout). `checkouts` is a durable
 * table keyed by order reference with `get`, `insert`, a conditional
 * `update` and `confirming` (see checkout-flow.js; durable-state.js has a
 * Postgres one). `readCart(request)` returns the signed-in shopper's cart
 * inputs ({ lines, address, coupons, shipping_option_id }) from the app's own data.
 */
export function createCheckoutFunctions(kit, { priceCart, checkouts, readCart }) {
  const flow = createCheckoutFlow(kit, { priceCart, checkouts });
  // Queued agent events are sent before the function returns.
  const flushed = async (work) => {
    try {
      return await work();
    } finally {
      await kit.events.flush({ force: true });
    }
  };
  const answer = (view) => json(view.httpStatus, view.body);

  // Body: { previousOrderReference?, startNew? }. The page keeps the last order
  // reference in localStorage, so a reload during a payment shows its status.
  async function session(request) {
    if (kit.checkoutStatus === "waiting for sandbox key") return json(503, { state: "waiting", error: "sandbox_key_pending", message: "Checkout is waiting for sandbox key." });
    const { previousOrderReference, startNew } = await request.json().catch(() => ({}));
    const inputs = await readCart(request);
    if (!inputs) return json(400, { error: "empty_cart" });
    let opened;
    try {
      opened = await flow.open({ inputs, previous: previousOrderReference, startNew: startNew === true });
    } catch (error) {
      if (error instanceof StoreRefusal) return json(error.status, { error: error.code, message: error.message });
      if (error instanceof PaymentUnavailableError) return json(503, { error: "payments_unavailable", message: error.message });
      throw error;
    }
    if (opened.view) return answer(opened.view); // pending or paid: no new card fields
    const { orderReference, cart, fields } = opened;
    const scriptSrc = /src="([^"]+)"/.exec(fields.scriptTag)[1].replaceAll("&amp;", "&");
    // The page shows `cart` and renders <relyon-card-fields client-token="…">.
    return json(200, { state: "open", orderReference, cart, scriptSrc, clientToken: fields.session.client_token });
  }

  async function pay(request) {
    if (kit.checkoutStatus === "waiting for sandbox key") return json(503, { state: "waiting", error: "sandbox_key_pending", message: "Checkout is waiting for sandbox key." });
    const { orderReference, paymentMethod } = await request.json().catch(() => ({}));
    return answer(await flow.pay({ orderReference, paymentMethod, request }));
  }

  async function confirm(request) {
    const { orderReference } = await request.json().catch(() => ({}));
    return answer(await flow.confirm(orderReference));
  }

  return {
    session: (request) => flushed(() => session(request)),
    pay: (request) => flushed(() => pay(request)),
    confirm: (request) => flushed(() => confirm(request)),
    // Call from a scheduled function every minute or so.
    reconcile: () => flushed(() => flow.reconcile()),
  };
}
```

Each platform function creates the kit once per instance (as `relyon-setup`
shows, with `npm:@relyon/store-kit@0.2.0`), awaits `kit.start()`, and answers with
`session`, `pay` or `confirm`. A scheduled function calls `reconcile`. The page:

- calls `checkout-session` with the order reference it saved last (if any).
  A `sandbox_key_pending` response shows **waiting for sandbox key**, disables
  Pay and does not load card fields. Catalog, pages and feeds still run.
  An answer with `state: "pending"` or `"paid"` is shown as the order status,
  with no card fields. Otherwise it shows every line and total from `cart`,
  saves `orderReference` in localStorage, loads `scriptSrc` once with a
  `<script>` element, and renders `<relyon-card-fields client-token={clientToken}>`,
- on submit calls the element's `tokenize()` and sends only
  `{ orderReference, paymentMethod }` to `checkout-pay`,
- handles every answer the way `checkout.js` in `relyon-checkout`
  (`references/checkout-page.md`) does: `paid` shows the thank-you page;
  `pending`, a lost connection or a timeout keeps Pay disabled, shows that
  the payment may have gone through with the order status, and keeps calling
  `checkout-confirm`; `open` enables Pay again. A definite non-charge
  (`closed` or `not_found`, with no payment evidence) never leaves Pay stuck:
  it becomes **Try again**, which calls `checkout-session` with
  `startNew: true` for a new order reference, never paying again under the
  closed one.

---

<!-- Reference references/checkout-flow.md -->

## Reference: Checkout flow on the server: one attempt, never two charges

`checkout-flow.js` is the server half of the store's own checkout. The Express
server (`relyon-setup`, `references/express-server.md`) and the builder-platform
functions both use it. It keeps one record per order reference and guarantees:

- **A payment is recorded before it is sent.** One conditional write moves the
  checkout from `open` to `confirming` and stores the exact attempt (the
  re-priced cart and the payment method). Only the request that wins that write
  sends it.
- **Anything already sent is only ever replayed.** A retry, a second click, a
  status check or a reload replays the stored attempt with the same order
  reference, so `kit.createPayment` reuses the same `Idempotency-Key`. A new
  payment method from the browser is ignored once an attempt exists.
- **An unknown outcome stays unknown.** `PaymentOutcomeUnknownError`, a crash
  or any unexpected error leaves the checkout `confirming`. It is never shown
  as "didn't go through" and never closed until Relyon gives a final answer.
- **Paid but not saved is still pending.** When the payment succeeded but the
  app's `createOrder` threw, the checkout stays `confirming` (marked paid) and
  a replay charges nothing new and retries the order.
- **An order an earlier call already saved is found, not waited for.** When a
  replay's payment succeeded and the kit answers `orderStatus: "already_created"`
  (an earlier call's `createOrder` saved it, for example before a crash), the
  flow looks the order up by payment ID with the app's `findOrder` and finishes
  the checkout. `in_progress` (another request is still creating it) stays
  pending.
- **A reload never starts a second payment while one may be in flight.** A
  checkout that is `confirming` (or `paid`) is shown as its status, not as new
  card fields. Only an `open` checkout, where nothing was sent, is replaced.

The browser half is the checkout page (`references/checkout-page.md`). For
Google Pay it sends `event.detail.paymentMethod`, never the whole event
detail; the flow closes a wrapped or untyped method (`wallet_payload_wrapped`,
`payment_method_missing_type`) before anything is sent. A bundled page can use
the kit's `attachRelyonWallet` helper from `@relyon/store-kit/browser`.

States the browser sees (`state` in every JSON answer):

| `state` | HTTP | Meaning | The page |
| --- | --- | --- | --- |
| `open` | 200 | Nothing was sent for this checkout. | Pay may be enabled. |
| `pending` | 202 | A payment was sent; the outcome isn't final, or it's paid and the order is still being saved. | Pay stays disabled; keep checking the order status. |
| `paid` | 200 | Charged and the order saved. | Show the thank-you page. |
| `closed` | 409 | Declined or refused; nothing was charged. | A reload starts a new checkout. |
| `not_found` | 404 | No such checkout. | A reload starts a new checkout. |

The starter's `pending` answer also carries `payment_succeeded`: `true` means
the payment went through but the store order is not saved yet. This is the
store's own response field, not a Relyon API field. Keep that evidence in the
rendered status page so a reload or a lost polling answer cannot turn a known
successful payment into an uncertain one.

```js checkout-flow.js
// Server-only. The store's own checkout records, so a payment attempt is sent
// under one order reference and only ever replayed, never sent twice.
import {
  AgentRefusedError, PaymentMethodShapeError, PaymentOutcomeUnknownError, RelyonProblemError, StoreRefusal,
  paymentErrorCode,
} from "@relyon/store-kit";

/**
 * Checkout records for one process (development, tests). In production use
 * the app's database (`postgresStoreCheckouts` in relyon-setup's
 * durable-state.js): `update` must be one conditional write there.
 */
export function memoryCheckouts() {
  const rows = new Map();
  return {
    async get(ref) { return rows.get(ref) ?? null; },
    async insert(ref, row) { rows.set(ref, row); },
    // Writes `row` only while the stored state is still `expected`.
    async update(ref, expected, row) {
      const current = rows.get(ref) ?? null;
      if (current?.state !== expected) return { updated: false, row: current };
      rows.set(ref, row);
      return { updated: true, row };
    },
    async confirming() { return [...rows].filter(([, row]) => row.state === "confirming").map(([ref]) => ref); },
  };
}

// The request is replayed for agent rules; credentials and cookies are not kept.
const PRIVATE_HEADER = /^cookie$|authorization$/;
const snapshot = (request) => request
  ? { url: request.url, method: request.method, headers: [...request.headers].filter(([name]) => !PRIVATE_HEADER.test(name)) }
  : null;
const rebuild = (saved) => saved ? new Request(saved.url, { method: saved.method, headers: saved.headers }) : undefined;

const MESSAGES = {
  open: "No payment was sent for this checkout. You can pay now.",
  pending: "We can't confirm your payment yet. Don't pay again: we're checking whether it went through.",
  paidUnsaved: "Your payment went through. Your order is still being placed",
  paid: "Your order is paid.",
  notFound: "We can't find this checkout. Reload to start again.",
};

/** What the browser is told about a checkout record. */
export function checkoutView(ref, row) {
  if (!row) return { httpStatus: 404, body: { state: "not_found", order_reference: ref ?? null, message: MESSAGES.notFound } };
  const body = { order_reference: ref };
  switch (row.state) {
    case "open": return { httpStatus: 200, body: { ...body, state: "open", message: MESSAGES.open } };
    case "paid": return { httpStatus: 200, body: { ...body, state: "paid", order: row.order ?? null, message: MESSAGES.paid } };
    // `code` is the stable payment error code when there is one (references/troubleshooting.md).
    case "closed": return { httpStatus: 409, body: { ...body, state: "closed", error: row.error, ...(row.code ? { code: row.code } : {}), message: row.message } };
    default: return { httpStatus: 202, body: { ...body, state: "pending", payment_succeeded: row.paid === true, message: row.paid ? MESSAGES.paidUnsaved : MESSAGES.pending } };
  }
}

/**
 * `priceCart` is the app's own (the same function the kit calls for agents).
 * `checkouts` is `memoryCheckouts()` or a durable store with the same methods.
 * `findOrder(paymentId)` returns the app's saved order for a payment, or null
 * (`findOrderByPayment` in the example store; a lookup by the orders table's
 * unique payment ID in production).
 */
export function createCheckoutFlow(kit, { priceCart, checkouts, findOrder = async () => null }) {
  const price = (inputs) => priceCart(inputs.lines, inputs.address, inputs.coupons, {
    protocol: "web", operation: "landing", shippingOptionId: inputs.shipping_option_id, agentCheckoutId: null,
  });

  async function close(ref, expected, row, error, message, code = null) {
    const { attempt, ...rest } = row;
    const saved = await checkouts.update(ref, expected, { ...rest, state: "closed", error, code, message });
    return checkoutView(ref, saved.row);
  }

  /** Sends (or replays) the stored attempt. Same order reference, so the same Idempotency-Key. */
  async function send(ref, row, { first }) {
    const { attempt } = row;
    let result;
    try {
      result = await kit.createPayment({
        cart: attempt.cart, paymentMethod: attempt.paymentMethod, orderReference: ref,
        channel: row.channel ?? undefined, agentCheckoutId: row.agentCheckoutId ?? null,
        request: rebuild(attempt.request), info: attempt.info ?? undefined,
      });
    } catch (error) {
      // The kit refused the payment method's shape before sending anything
      // (wallet_payload_wrapped, payment_method_missing_type): nothing was
      // sent on this or any earlier send, so the checkout closes.
      if (error instanceof PaymentMethodShapeError) {
        console.warn(`payment refused for ${ref}: ${error.code}`);
        return close(ref, "confirming", row, error.code, "The payment couldn't be made and nothing was charged. Reload checkout to try again.", error.code);
      }
      // A first send that is refused never reached a charge.
      if (first && error instanceof AgentRefusedError) {
        return close(ref, "confirming", row, error.code, error.message);
      }
      if (first && error instanceof RelyonProblemError) {
        // The specific reason (a field error code such as wallet_payload_wrapped) when Relyon named one.
        const code = paymentErrorCode(error) ?? error.code;
        console.warn(`payment refused for ${ref}: ${code}`);
        return close(ref, "confirming", row, error.code, `The payment couldn't be made and nothing was charged (${code}). Reload checkout to try again.`, code);
      }
      // Anything else may have charged: keep the attempt and answer "pending".
      if (!(error instanceof PaymentOutcomeUnknownError)) {
        console.error(`payment outcome unknown for ${ref}:`, error instanceof Error ? error.message : String(error));
      }
      return checkoutView(ref, (await checkouts.get(ref)) ?? row);
    }
    if (result.payment.status !== "succeeded") {
      return close(ref, "confirming", row, "payment_failed", "The payment didn't go through and nothing was charged. Reload checkout to try again.", "processor_declined");
    }
    let orderId = result.order?.id ?? null;
    if (!result.orderError && !orderId && result.orderStatus === "already_created") {
      // An earlier call saved the order: find it by the payment.
      orderId = (await findOrder(result.payment.id))?.id ?? null;
    }
    if (result.orderError || !orderId) {
      // Paid, but the order isn't saved yet (createOrder failed, or another
      // request is still creating it). Keep the attempt: a replay charges
      // nothing new and retries the order.
      const saved = await checkouts.update(ref, "confirming", { ...row, paid: true, paymentId: result.payment.id });
      return checkoutView(ref, saved.row);
    }
    const { attempt: sent, ...rest } = row;
    const saved = await checkouts.update(ref, "confirming", {
      ...rest, state: "paid", paid: true, paymentId: result.payment.id, order: orderId,
    });
    return checkoutView(ref, saved.row);
  }

  /** The current state; replays the attempt when its outcome isn't final. Never a new charge. */
  async function confirm(ref) {
    const row = typeof ref === "string" ? await checkouts.get(ref) : null;
    if (row?.state !== "confirming") return checkoutView(ref, row);
    return send(ref, row, { first: false });
  }

  return {
    price,

    /**
     * Opens a checkout for the shopper's cart. `previous` is the shopper's
     * last order reference (cookie or local storage). When it is still
     * being confirmed (or is paid and `startNew` isn't set), its status is
     * returned instead of new card fields.
     */
    async open({ inputs, cart, previous, startNew = false, channel, agentCheckoutId }) {
      if (typeof previous === "string" && previous) {
        let prior = await checkouts.get(previous);
        if (prior?.state === "confirming") return { orderReference: previous, view: await confirm(previous) };
        if (prior?.state === "paid" && !startNew) return { orderReference: previous, view: checkoutView(previous, prior) };
        if (prior?.state === "open") {
          // Nothing was sent for it; retire it unless a payment claims it first.
          const { attempt, ...rest } = prior;
          const retired = await checkouts.update(previous, "open", { ...rest, state: "closed", error: "replaced", message: "A newer checkout replaced this one." });
          prior = retired.row;
          if (prior?.state === "confirming") return { orderReference: previous, view: await confirm(previous) };
        }
      }
      const priced = cart ?? await price(inputs); // throws StoreRefusal
      const orderReference = `order_${crypto.randomUUID()}`;
      // One payment session for exactly the store's total; throws PaymentUnavailableError.
      const fields = await kit.cardFields({ amount: priced.totals.total, currency: priced.currency, orderReference });
      await checkouts.insert(orderReference, {
        state: "open", inputs, total: priced.totals.total, currency: priced.currency,
        channel: channel ?? null, agentCheckoutId: agentCheckoutId ?? null,
      });
      return { orderReference, cart: priced, fields };
    },

    /** The browser's Pay: only an order reference and the tokenized payment method. */
    async pay({ orderReference, paymentMethod, request, info }) {
      const row = typeof orderReference === "string" ? await checkouts.get(orderReference) : null;
      if (!row) return checkoutView(orderReference, null);
      if (row.state !== "open") return confirm(orderReference);
      if (!paymentMethod || typeof paymentMethod !== "object") {
        return { httpStatus: 400, body: { ...checkoutView(orderReference, row).body, error: "payment_method_required" } };
      }
      // Re-price on the server. Never take a total from the browser.
      let cart;
      try {
        cart = await price(row.inputs);
      } catch (error) {
        if (!(error instanceof StoreRefusal)) throw error;
        return close(orderReference, "open", row, error.code, error.message);
      }
      if (cart.totals.total !== row.total || cart.currency !== row.currency) {
        return close(orderReference, "open", row, "cart_changed", "The total changed. Reload checkout to see it.");
      }
      // Record the attempt before sending it; this one conditional write
      // decides which request sends it.
      const attempt = { cart, paymentMethod, request: snapshot(request), info: info ?? null, at: Date.now() };
      const claim = await checkouts.update(orderReference, "open", { ...row, state: "confirming", attempt });
      if (!claim.updated) return confirm(orderReference);
      return send(orderReference, claim.row, { first: true });
    },

    confirm,

    /** Read-only: what the order status page shows. */
    async status(ref) {
      return checkoutView(ref, typeof ref === "string" ? await checkouts.get(ref) : null);
    },

    /** Run every minute or so: replays attempts whose outcome still isn't final. */
    async reconcile({ minAgeMs = 60_000 } = {}) {
      for (const ref of await checkouts.confirming()) {
        const row = await checkouts.get(ref);
        if (row?.state === "confirming" && Date.now() - (row.attempt?.at ?? 0) >= minAgeMs) await confirm(ref);
      }
    },
  };
}
```

- Keep the checkout record (and its attempt) until the state is final. Delete
  the stored payment method once a checkout is `paid` or `closed`; the flow
  already drops it from those records.
- Run `reconcile()` on a timer (or a scheduled job) so a shopper who closed
  the tab still gets their order saved.
- Order references are random and unguessable; the status answer shows only
  the state and the store's order ID.

---

<!-- Reference references/checkout-page.md -->

## Reference: Checkout page in the browser

The checkout page is the app's own page on the store's domain (the
`relyon-setup` skill's `references/express-server.md` renders one, with
`checkout-flow.js` from `references/checkout-flow.md` on the server). The server
puts `fields.html` from `kit.cardFields` into the page: the card fields
script tag and one `<relyon-card-fields>` element. That element is the only
Relyon code in the browser. The card number is typed into fields the
processor hosts, and the app only ever sees the tokenized payment method.

The card fields script loads `async`, and in Test the fields announce
`relyon-ready` as soon as the element upgrades. That can happen before the
page's own script has attached its listener (for example when the script
comes from the browser cache), so the page records readiness itself. Put
this ready latch in the page **before** `fields.html`; it runs before the
card fields script can, and marks the element once it is ready:

```html
<script>
  addEventListener("relyon-ready", (event) => { event.target.dataset.relyonReady = "true"; }, true);
  addEventListener("relyon-error", (event) => { delete event.target.dataset.relyonReady; }, true);
</script>
```

## Checkout page marker

Put `data-relyon-cart-items` on one element of the checkout page, set to the
number of items in the cart, including `0` for an empty cart:

```html
<main id="checkout" data-relyon-cart-items="2"> … </main>
```

Render it in both states: an empty checkout shows the page with
`data-relyon-cart-items="0"` (do not send the shopper on to the cart or the home
page). `npx @relyon/store-kit doctor` requires this marker, or the kit's
`<relyon-card-fields>` mount, on the checkout page; landing on the home page
or a 200 placeholder is NOT DONE. In Test, doctor also transfers a real item
through `POST /ucp/carts`, opens the `continue_url` and requires
`data-relyon-cart-items` with a non-empty cart (card fields alone don't show
that the item landed). The attribute is `CHECKOUT_CART_ITEMS_ATTRIBUTE` and
`cartItemCount(inputs)` counts the items. Do not reuse
`data-relyon-checkout`; the WebMCP script uses it.

## Transferred carts and hand-offs: `kit.landing()`

A Google cart transfer's `continue_url` (`?relyon_transfer=…`) and an agent
hand-off link (`?relyon_cart=…`) both land on the checkout page. Call
`kit.landing()` there and, when it returns `inputs`, show that cart: its
lines carry each product ID, quantity and, for a variant, its `options`.
`landing()` takes the page's `Request`, its URL (a `URL` or path string),
`URLSearchParams`, or a Next.js `searchParams` object, so a server component
can call it directly:

```ts
import { CHECKOUT_CART_ITEMS_ATTRIBUTE, cartItemCount, type StoreKit } from "@relyon/store-kit";
declare const kit: StoreKit; // the app's kit (relyon-setup), server only

type SearchParams = Promise<Record<string, string | string[] | undefined>>;

// app/checkout/page.tsx (a server component). Next.js 15 and 16 pass searchParams as a Promise.
// Render <main {...marker}> around the cart; with Express pass kit.landing(webRequest(req)).
export async function landedCheckout(searchParams: SearchParams) {
  const landing = await kit.landing(await searchParams);
  const items = cartItemCount(landing.inputs); // 0 when nothing landed: show the app's own cart
  return { landing, items, marker: { [CHECKOUT_CART_ITEMS_ATTRIBUTE]: String(items) } };
}
```

Links minted by store kit 0.1.10 carry no options; they still land, and a
variant feed ID in them is mapped to its product plus that variant's options.
A transfer landing is never attributed (no agent checkout): take the cart from
`landing.inputs` and charge it through the app's own checkout.

## Sending the shopper to checkout from the server

A "Buy now" or cart form that posts to the app answers with
`kit.redirect(request, path)`: a `303 See Other` to `path` (starting with a
single `/`) on this request's validated store address. Never build that
Location or a link from `request.url` (for example
`new URL("/checkout", request.url)`): a dev server bound to every interface
(`next dev --hostname 0.0.0.0`) hands the app a `request.url` on `0.0.0.0`,
which no browser can open, so the pay form never appears. In Test the kit
reads the browser's Host header instead, and only when it names loopback or one
of the store's hostnames; an unknown Host falls back to the primary hostname.
A full URL or `//host` as `path` throws.

```ts
import type { StoreKit } from "@relyon/store-kit";
declare const kit: StoreKit; // the app's kit (relyon-setup)

// A route that takes a Web Request, such as a Next.js route handler (app/cart/route.ts).
export async function POST(request: Request): Promise<Response> {
  const form = await request.formData();
  const product = String(form.get("product") ?? "");
  const quantity = Math.min(99, Math.max(1, Math.trunc(Number(form.get("quantity")) || 1)));
  const query = new URLSearchParams({ product, quantity: String(quantity) });
  return kit.redirect(request, `/checkout?${query}`);
}
```

With Express, pass `webRequest(req)` (see `express-server.md`) and send the
answer's status and `Location`.

The page's own script (served by the app as `/checkout.js`):

```js checkout.js
// Browser code. It never reads, stores or sends card numbers.
const form = document.getElementById("pay");
const page = form ?? document.getElementById("checkout-status");
const status = document.getElementById("status");
const button = form?.querySelector("button[type=submit]");
const fields = form?.querySelector("relyon-card-fields");
const reference = page.dataset.orderReference;
const statusUrl = `/checkout/status?order_reference=${encodeURIComponent(reference)}`;
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
const orderPending = "Your payment went through. Your order is still being placed";
// Payment success is evidence, not a polling status: once known, never forget it.
let paymentSucceeded = page.dataset.paymentSucceeded === "true";
let attemptSent = !form;
// Set once the server says this checkout definitely charged nothing.
let newCheckoutHref = null;
function remember(result) {
  if (result.payment_succeeded === true || result.state === "paid") paymentSucceeded = true;
}

/** One call to the store's server. No answer, a timeout or an unreadable one is "unknown". */
async function call(path, body) {
  try {
    const response = await fetch(path, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(body),
      signal: AbortSignal.timeout(30_000),
    });
    const result = await response.json();
    return typeof result?.state === "string" ? result : { state: "unknown" };
  } catch {
    return { state: "unknown" };
  }
}

function paid(result) {
  window.location.assign(`/orders/thanks?order=${encodeURIComponent(result.order ?? "")}`);
}

/**
 * A definite non-charge: `closed`, or `not_found` answering this page's own
 * Pay request (the server had no checkout, so it sent nothing). This checkout
 * is over, so Pay is never left stuck. It becomes "Try again", which opens a
 * new checkout (new order reference) instead of paying here.
 */
function offerNewCheckout(message) {
  status.textContent = message;
  newCheckoutHref = form?.dataset.newCheckout || "/checkout?new=1";
  if (button) {
    button.textContent = "Try again";
    button.disabled = false;
  }
}

/** Keep known success even when a later answer is lost or unreadable. */
function showPending(message) {
  if (button) button.disabled = true;
  const link = document.createElement("a");
  link.href = statusUrl;
  link.textContent = "Check your order status";
  status.replaceChildren(`${paymentSucceeded ? orderPending : message} `, link);
}

/**
 * After a payment was sent (or may have been): ask the server until the
 * outcome is final. The server only replays the attempt it already has, with
 * the same Idempotency-Key, so this never charges again.
 */
async function confirmOutcome() {
  for (let attempt = 0; attempt < 30; attempt += 1) {
    const result = await call("/checkout/confirm", { orderReference: reference });
    remember(result);
    if (result.state === "paid" && result.order) return paid(result);
    if (!paymentSucceeded && result.state === "open") {
      // The server never received the payment: nothing was sent, so Pay is safe again.
      status.textContent = result.message;
      attemptSent = false;
      if (button) button.disabled = false;
      return;
    }
    if (!paymentSucceeded && result.state === "closed") {
      return offerNewCheckout(result.message); // nothing was charged
    }
    if (result.state === "not_found") {
      // A payment may already have been sent: a missing record is not proof
      // that nothing was charged. Never offer a new checkout from here.
      return showPending("We can't find this payment to confirm it. Don't pay again: check your order status or contact the store.");
    }
    showPending(result.state === "pending" ? result.message : "We can't confirm your payment yet. Don't pay again.");
    await sleep(Math.min(30_000, 2_000 * 2 ** Math.min(attempt, 4)));
  }
  // Still not final: the server keeps checking. Pay stays disabled.
  showPending("We're still confirming your payment. Don't pay again.");
}

if (form) {
  fields.addEventListener("relyon-ready", () => { if (!attemptSent) button.disabled = false; });
  fields.addEventListener("relyon-error", (event) => {
    // detail.code is the stable code (fields_timeout, session_expired; see references/troubleshooting.md).
    if (event.detail.code) console.warn("card fields:", event.detail.code);
    if (!attemptSent) status.textContent = event.detail.message;
  });
  // The card fields script loads async, so the fields can be ready before
  // this script runs. The page's ready latch (above fields.html) recorded it.
  button.disabled = fields.dataset.relyonReady !== "true";

  /** Sends a tokenized method to the store's server and follows the outcome. */
  async function pay(paymentMethod) {
    status.textContent = "Paying…";
    // Only the order reference and the token. Never totals: the server re-prices.
    const result = await call("/checkout/pay", { orderReference: reference, paymentMethod });
    remember(result);
    if (result.state === "paid" && result.order) return paid(result);
    if (!paymentSucceeded && result.state === "open") {
      status.textContent = result.message; // the server sent nothing
      attemptSent = false;
      if (button) button.disabled = false;
      return;
    }
    if (!paymentSucceeded && (result.state === "closed" || result.state === "not_found")) {
      // result.code names the reason (processor_declined, wallet_payload_wrapped, …).
      if (result.code) console.warn("payment refused:", result.code);
      return offerNewCheckout(result.message); // declined or refused: nothing was charged
    }
    // "pending" or no usable answer: the payment may have gone through.
    showPending(result.state === "pending" ? result.message : "We can't confirm your payment yet. Don't pay again.");
    await confirmOutcome();
  }

  form.addEventListener("submit", async (event) => {
    event.preventDefault();
    if (newCheckoutHref) return window.location.assign(newCheckoutHref); // "Try again": a new checkout
    if (attemptSent) return; // late ready events or duplicate submissions cannot start a new attempt
    attemptSent = true;
    button.disabled = true;
    let paymentMethod;
    try {
      // Resolves to the payment_method object; the card data stays in the fields.
      paymentMethod = await fields.tokenize();
    } catch (error) {
      // error.code is the stable code (card_field_required, card_number_invalid,
      // expiry_invalid, session_expired, fields_timeout); error.details has
      // the processor's codes for logs. Never card data.
      if (error.code) console.warn("card fields:", error.code, error.details);
      status.textContent = error.message; // shown as it is; nothing was sent
      attemptSent = false;
      button.disabled = false;
      return;
    }
    await pay(paymentMethod);
  });

  /**
   * Google Pay (only rendered when the store enabled it): the wallet sheet's
   * answer arrives as a `relyon-payment` event. The same listener as
   * `attachRelyonWallet` in `@relyon/store-kit/browser`: it submits
   * `event.detail.paymentMethod` (never the whole event detail, which is
   * refused as `wallet_payload_wrapped`) at once and once per element. The
   * wallet data expires about 60 seconds after the sheet closes.
   */
  function attachRelyonWallet(element, submit) {
    let sent = false;
    const listener = (event) => {
      const detail = event.detail;
      const paymentMethod = detail && typeof detail === "object" ? detail.paymentMethod : undefined;
      if (sent || !paymentMethod || typeof paymentMethod !== "object") return;
      sent = true;
      void submit(paymentMethod);
    };
    element.addEventListener("relyon-payment", listener);
    return () => element.removeEventListener("relyon-payment", listener);
  }
  attachRelyonWallet(fields, async (paymentMethod) => {
    if (newCheckoutHref || attemptSent) return;
    attemptSent = true;
    if (button) button.disabled = true;
    await pay(paymentMethod);
  });
  // A cancelled sheet sent nothing: the shopper can pay by card instead.
  fields.addEventListener("relyon-payment-cancelled", () => {
    status.textContent = "Google Pay was cancelled. You can pay by card instead.";
  });
} else if (page.dataset.state === "pending") {
  // Render the saved evidence before the first poll, including after a reload.
  if (paymentSucceeded) showPending(orderPending);
  void confirmOutcome();
}
```

- `relyon-ready` fires when the fields can take a card; `relyon-error`
  carries a message to show the shopper and, for the card fields' own
  failures, a stable `code` (`fields_timeout`, `session_expired`).
- When the store enabled Google Pay, the fields render its button and a
  completed sheet fires `relyon-payment` with the tokenized method; the page
  submits it immediately because the wallet's `cardSecurity` expires about 60
  seconds after the sheet closes. Send `event.detail.paymentMethod`, never
  `event.detail` itself: the whole detail (`{ paymentMethod, wallet }`) is
  refused as `wallet_payload_wrapped` (the kit unwraps it, but Relyon's API
  refuses it). With a bundler, `attachRelyonWallet(fields, submit)` from
  `@relyon/store-kit/browser` is the same listener and returns a detach function.
  `relyon-payment-cancelled` means the shopper backed out and nothing was
  sent.
- Pay is enabled by whichever comes first: the `relyon-ready` listener, or
  the ready latch's `data-relyon-ready` mark when the fields were ready before
  `/checkout.js` ran. Without the latch, Pay can stay disabled forever.
- `tokenize()` rejects when the card can't be encrypted, with a message to
  show the shopper as it is (such as "Enter the card number." or "Payment
  session expired, refresh the page."). `err.code` is a stable code
  (`card_field_required`, `card_number_invalid`, `expiry_invalid`,
  `session_expired`, `fields_timeout`) and `err.details` lists the
  processor's error codes for the store's logs; neither holds card data.
  Nothing was sent and the fields stay usable, so the page lets the shopper
  fix the card and press Pay again. Each code has a section in
  `references/troubleshooting.md`.
- Once `/checkout/pay` was called, Pay is enabled again only when the server
  says the checkout is still `open` (nothing was sent). After a definite
  non-charge (`closed`: declined or refused; or `not_found` as the answer to
  the Pay request itself, so nothing was sent) the button is never left
  stuck: it becomes **Try again**, which opens a new checkout
  (`data-new-checkout` on the form, such as `/checkout?…&new=1`) with a new
  order reference. It never pays again under the closed reference, and it is
  never offered while a payment may have gone through. A lost connection, a
  timeout, a `5xx` or a `pending` answer means the payment may have gone
  through: the page says so, links to the order status page and keeps asking
  `/checkout/confirm`. It never says "didn't go through" unless the server
  answered `closed`. A `not_found` from `/checkout/confirm` (after a payment
  may have been sent, for example when the server lost its record) is not
  proof of a non-charge: Pay stays disabled with the status link and no
  **Try again**.
- The page never reloads itself. It polls `/checkout/confirm` with `fetch`
  and stops on a final answer; calling `location.reload()` from a status
  answer (or a status page that sends the browser back to itself) is how a page
  reload loop starts.
- A reload while a payment is being confirmed shows the order status page
  (the server remembers the shopper's order reference), not new card fields,
  so it can't start a second payment.
- For `payment_succeeded: true`, show exactly "Your payment went through. Your
  order is still being placed" immediately, while polling and after polling
  stops. Keep the status link and Pay disabled. The status page's
  `data-payment-succeeded` restores that evidence on reload. Lost or unreadable
  answers never erase it; genuinely unknown outcomes keep their cautious wording.
- Ignore late card-field events once an attempt starts, and only navigate to
  the thank-you page when the server returns a saved store order.
- The thank-you page is the app's own. Showing it is not proof of payment;
  the server's `createPayment` result and `createOrder` are.
- In Test without a processor sandbox account, the fields show a Test notice
  and `tokenize()` returns a mock payment method the Test processor accepts.
  Never type real card numbers in Test.

---

<!-- Reference references/troubleshooting.md -->

## Reference: Payment troubleshooting by error code

Every payment failure in the store's checkout carries one stable code. The same
code appears wherever the failure surfaces:

- the card fields: `err.code` when `tokenize()` rejects, and `event.detail.code`
  on a `relyon-error` event;
- the kit: `PaymentMethodShapeError.code`, the `code` in the kit routes' JSON
  answers (`order_refusal.code`, or `error.code` for the payments-only routes)
  and the kit's log lines;
- Relyon's API: the `code` of a field error in a `400 invalid_request` answer
  (`errors[].code`), while the top-level `code` stays `invalid_request`.

The kit exports the list as `PAYMENT_ERROR_CODES` (with a shopper message for
each in `PAYMENT_ERRORS`), and `paymentErrorCode(error)` reads the code from
any of the errors above. Look up the code below. Each section says what you
see, the cause, how to confirm it, the fix, and a prompt you can paste into
your coding agent.

Messages from the card fields are written for the shopper: show them as they
are. `err.details` lists the processor's own error codes for your logs and
never holds card data. Never log the payment method itself.

The store kit doctor's `checkout` item (`npx @relyon/store-kit doctor`) uses
the same reference. When it isn't PASS, its line ends with "Troubleshooting
code: CODE", and the Relyon dashboard shows the same code for the run the kit
reported. The doctor's own codes (`checkout_page_unavailable` through
`card_fields_session_failed`) follow the payment codes below; it also reports
`session_expired`, which has one section for both.

## card_field_required

**What you see:** `tokenize()` rejects with "Enter the card number." (or the
expiry date, the CVV, or several of them in one sentence), "The CVV isn't
valid. Check it and try again." or "Check the card details and try again.";
`err.code` is `card_field_required`.

**Cause:** a card field is empty or incomplete, the CVV was refused, or the
processor gave a reason the card fields don't classify. Nothing was sent.

**How to confirm:** log `err.code` and `err.details` in the Pay handler's
`catch`. `details` names the field (`fieldType`) and the processor's reason.

**Fix:** show `err.message` next to the fields and enable Pay again. The fields
stay usable; the shopper fixes the card and presses Pay again. Don't send
anything to the server for this attempt.

**Prompt for your coding agent:**

```text
In the checkout page script, the Pay handler calls fields.tokenize(). When it rejects with err.code "card_field_required", show err.message to the shopper, log err.code and err.details (never the card or payment method), re-enable the Pay button and don't call the server. Keep the card fields on the page so the shopper can fix the card and press Pay again.
```

## card_number_invalid

**What you see:** `tokenize()` rejects with "The card number isn't valid.
Check it and try again."; `err.code` is `card_number_invalid`.

**Cause:** the processor's card fields refused the number (wrong length, a
failed check digit or an unsupported format). Nothing was sent.

**How to confirm:** `err.details` has an entry whose `fieldType` is the card
number field.

**Fix:** show `err.message` and enable Pay again so the shopper can correct
the number. Never read or validate the number in your own code: it stays
inside the card fields.

**Prompt for your coding agent:**

```text
When fields.tokenize() rejects with err.code "card_number_invalid", show err.message under the card fields, re-enable Pay and send nothing to the server. Don't add any card-number validation of our own; the number never leaves the card fields.
```

## expiry_invalid

**What you see:** `tokenize()` rejects with "The expiry date isn't valid or
has passed. Check it and try again."; `err.code` is `expiry_invalid`.

**Cause:** the expiry date is malformed or in the past. Nothing was sent.

**How to confirm:** `err.details` has an entry whose `fieldType` is the
expiration date field.

**Fix:** show `err.message` and enable Pay again.

**Prompt for your coding agent:**

```text
When fields.tokenize() rejects with err.code "expiry_invalid", show err.message to the shopper, re-enable Pay and send nothing to the server, so the shopper can correct the expiry date and press Pay again.
```

## session_expired

**What you see:** "Payment session expired, refresh the page." from
`tokenize()`, or a `relyon-error` event whose `detail.code` is
`session_expired` (the element's `client-token` is missing or unreadable).
The doctor's `checkout` item reports it as FAIL when the served
`<relyon-card-fields>` has a `client-token` the card fields can't read, or its
no-charge self-test got back a session that isn't usable.

**Cause:** the payment session behind the card fields expired or was never
loaded: the page sat open too long, the `client-token` attribute is empty or
wrong, or the processor no longer accepts the session's key. Nothing was sent.

**How to confirm:** check that the page's `<relyon-card-fields>` has the
`client-token` from a fresh `kit.cardFields` (or `payments.cardFields`) call
for this checkout, and how long ago that call ran.

**Fix:** reload checkout so the server creates a new payment session and
renders fresh card fields. Never reuse an old `client-token`.

**Prompt for your coding agent:**

```text
Our checkout shows "Payment session expired, refresh the page." (code session_expired). Make sure every checkout page render creates a fresh payment session with kit.cardFields (or payments.cardFields) and puts its client-token on <relyon-card-fields>. When the code is session_expired, show the message and offer a reload of the checkout; never reuse a stored client-token.
```

## fields_timeout

**What you see:** "Card fields took too long, try again." from `tokenize()`,
or a `relyon-error` event whose `detail.code` is `fields_timeout` with "The
card fields could not be loaded." (or the script's own load message).

**Cause:** the processor's card fields didn't load or didn't answer in time:
a slow or blocked network, a content security policy that blocks the card
fields script or its frames, or an ad blocker. Nothing was sent.

**How to confirm:** open the browser console and network panel on the
checkout page. Look for blocked requests to the card fields script or the
processor's frames, and for a content security policy error.

**Fix:** allow the card fields script (`script_url` / `cardFieldsScriptUrl`)
and the processor's frames in the page's content security policy, then let
the shopper press Pay again.

**Prompt for your coding agent:**

```text
The checkout card fields fail with code fields_timeout. Check the checkout page's Content-Security-Policy and any script loading: the Relyon card fields script and the payment processor's iframes must be allowed (script-src and frame-src). Keep the "Card fields took too long, try again." message for the shopper and re-enable Pay after the error.
```

## wallet_payload_wrapped

**What you see:** a Google Pay payment refused before any charge. Relyon
answers `400 invalid_request` with a field error on `payment_method` whose
code is `wallet_payload_wrapped` and whose message is exactly
"payment_method must be event.detail.paymentMethod from the relyon-payment
event, not the whole event detail." A kit that unwraps the payload never
sends it; an older kit or the app's own API call does.

**Cause:** the page sent the whole `relyon-payment` event detail
(`{ paymentMethod, wallet: "google_pay" }`) as the payment method instead of
`event.detail.paymentMethod`.

**How to confirm:** in the page's `relyon-payment` listener, check what it
passes on. It must be `event.detail.paymentMethod`, an object with
`type: "wallet_token"`.

**Fix:** submit `event.detail.paymentMethod` straight away (the wallet data
expires about 60 seconds after the sheet closes). With a bundler, use the
kit's browser helper, imported from the package the store installed:

```text
import { attachRelyonWallet } from "@relyon/store-kit/browser";
attachRelyonWallet(fields, (paymentMethod) => pay(paymentMethod));
```

A store installed from `@relyon/store-kit` imports the same helper from
`@relyon/store-kit/browser` instead:

```text
import { attachRelyonWallet } from "@relyon/store-kit/browser";
```

Without a bundler, the `relyon-payment` listener in
`references/checkout-page.md` does the same.

**Prompt for your coding agent:**

```text
Google Pay payments fail with code wallet_payload_wrapped. In the checkout page script, the "relyon-payment" listener on <relyon-card-fields> must send event.detail.paymentMethod (an object with type "wallet_token") to our pay route, not event.detail. Submit it immediately, once per checkout, because the wallet data expires about 60 seconds after the Google Pay sheet closes. Use attachRelyonWallet from @relyon/store-kit/browser if the page is bundled.
```

## payment_method_missing_type

**What you see:** the kit throws `PaymentMethodShapeError` with code
`payment_method_missing_type` before sending anything, the kit route answers
with that code, or Relyon answers `400 invalid_request` with a field error on
`payment_method` with that code (beside `required_field_missing` on
`payment_method.type`).

**Cause:** the payment method sent to the server isn't what the card fields
produced: an empty object, a value rebuilt by the app, a JSON string that was
never parsed, or a field picked out of it.

**How to confirm:** log the keys (never the values) of the payment method the
server receives. It must have `type` (`hosted_card` from `tokenize()`, or
`wallet_token` from the `relyon-payment` event).

**Fix:** send exactly what `tokenize()` resolved to, unchanged, as JSON in the
Pay request body, and pass it to the kit as it arrived.

**Prompt for your coding agent:**

```text
Payments fail with code payment_method_missing_type. Trace the payment method from the checkout page to the server: the browser must send exactly what fields.tokenize() resolved to (or event.detail.paymentMethod for Google Pay) as a JSON object in the Pay request, and the server must pass that object unchanged to kit.createPayment / payments.charge. Don't rebuild, rename, stringify or pick fields out of it. Log only its keys, never its values.
```

## processor_declined

**What you see:** the payment was sent and the processor declined it. The
payment's `status` is `failed`; the kit route answers `402` with
`code: "processor_declined"` and Relyon's own `failure_code` (such as
`card_declined`) alongside.

**Cause:** the card issuer or the processor refused the charge (insufficient
funds, a suspected fraud check, a wrong CVV or postal code, and so on).
Nothing was charged for this attempt.

**How to confirm:** look up the payment in the Relyon dashboard or with
`GET /v1/payments/{id}`; its `failure_code` and `failure_message` say why.

**Fix:** tell the shopper the card was declined and offer another card. The
next attempt uses a new attempt number (or a new checkout), never a replay of
the declined one.

**Prompt for your coding agent:**

```text
When our pay route answers code "processor_declined", show the shopper that the card was declined and let them try another card as a new attempt (attempt + 1, or a new checkout), never a replay of the declined request. Log failure_code and the payment id for support; never log card data or the payment method.
```

## checkout_page_unavailable

**What you see:** the doctor's `checkout` item is UNVERIFIED with this code. The checkout page
item above it is not PASS.

**Cause:** the doctor couldn't read the store's checkout page as a checkout page (an
error status, a page on another origin, or a page that isn't HTML), so
it couldn't look for the card fields.

**How to confirm:** read the doctor's checkout page line; it names the path it fetched and what
came back. Open that path on the store's public URL.

**Fix:** fix what the checkout page line reports, then run the doctor again. This
item can't pass until the checkout page loads.

**Prompt for your coding agent:**

```text
The Relyon store-kit doctor reports checkout_page_unavailable. Read its checkout page line, make the store's checkout page load on the public URL as an HTML page with status 200 on the store's own origin, then run npx @relyon/store-kit doctor again.
```

## checkout_cart_empty

**What you see:** the doctor's `checkout` item is UNVERIFIED with this code: it only saw the
checkout page with an empty cart.

**Cause:** no Test cart transfer landed a filled cart on the checkout page (the doctor
ran without a Test key, or the transfer failed), and the plain checkout page
had nothing in the cart. Card fields are only expected once the cart has
items.

**How to confirm:** check the doctor's cart transfer line, and whether `RELYON_API_KEY` held a
Test key when the doctor ran.

**Fix:** run the doctor in Test with the store's Test key so it can transfer an item
into the cart, or fix what the cart transfer line reports.

**Prompt for your coding agent:**

```text
The Relyon store-kit doctor reports checkout_cart_empty for the checkout item. Make sure RELYON_API_KEY holds the store's Test key where the doctor runs, fix anything its cart transfer line reports, then run npx @relyon/store-kit doctor again so it checks the checkout page with an item in the cart.
```

## card_fields_missing

**What you see:** the doctor's `checkout` item is FAIL with this code: the checkout page has
items in the cart but no `<relyon-card-fields>` element.

**Cause:** the checkout page doesn't render the card fields from `kit.cardFields(...)`
(or `payments.cardFields`), so shoppers have nowhere to enter a card.

**How to confirm:** open the checkout page with an item in the cart and view the page source.
Search for `<relyon-card-fields`.

**Fix:** render `kit.cardFields(...).html` (or `payments.cardFields`) into the
checkout page on the server, exactly once, next to the Pay button.

**Prompt for your coding agent:**

```text
The Relyon store-kit doctor reports card_fields_missing: our checkout page has no <relyon-card-fields> element. On every checkout page render, call kit.cardFields (or payments.cardFields) on the server and put its html into the page exactly once, then run npx @relyon/store-kit doctor again.
```

## card_fields_mounted_more_than_once

**What you see:** the doctor's `checkout` item is FAIL with this code and says how many times
the page mounts `<relyon-card-fields>`.

**Cause:** the checkout page renders the card fields more than once (a layout and a
page component both render them, or a component renders once per cart line).
Each mount loads its own card fields, and the Pay button can only tokenize
one of them.

**How to confirm:** view the checkout page's source with an item in the cart and count the
`<relyon-card-fields` elements.

**Fix:** mount the card fields once per checkout page, from one `kit.cardFields` (or
`payments.cardFields`) call.

**Prompt for your coding agent:**

```text
The Relyon store-kit doctor reports card_fields_mounted_more_than_once. Find every place our checkout renders kit.cardFields (or payments.cardFields) html or a <relyon-card-fields> element, keep exactly one mount per checkout page, then run npx @relyon/store-kit doctor again.
```

## card_fields_unverified

**What you see:** the doctor's `checkout` item is UNVERIFIED with this code: the served page
has no `<relyon-card-fields>`, and its scripts either create one in the
browser or couldn't all be read.

**Cause:** the doctor doesn't run a browser. A page that mounts the card fields from
client-side code (or loads scripts the doctor can't read, such as another
origin's bundle) can't be counted from the served HTML.

**How to confirm:** open the checkout page with an item in the cart in a browser and check that
one `<relyon-card-fields>` element appears.

**Fix:** render the card fields' html on the server, so the served page carries the
element. If the page must mount them in the browser, check the mount by hand
and record this item as open.

**Prompt for your coding agent:**

```text
The Relyon store-kit doctor reports card_fields_unverified for the checkout item. Render the html from kit.cardFields (or payments.cardFields) into the checkout page on the server so the served HTML contains exactly one <relyon-card-fields> element, then run npx @relyon/store-kit doctor again.
```

## wallet_listener_missing

**What you see:** the doctor's `checkout` item is FAIL with this code: Google Pay is on for
the store, and none of the checkout page's scripts listens for `relyon-
payment` or calls `attachRelyonWallet`.

**Cause:** the card fields show the Google Pay button and dispatch a `relyon-payment`
event when the shopper completes the sheet, but nothing on the page handles
it, so the payment never reaches the store's pay route.

**How to confirm:** search the checkout page's scripts for `relyon-payment` and
`attachRelyonWallet`.

**Fix:** add a `relyon-payment` listener on the card fields element that sends
`event.detail.paymentMethod` to the store's pay route, or call the kit's
`attachRelyonWallet` helper on the page.

**Prompt for your coding agent:**

```text
The Relyon store-kit doctor reports wallet_listener_missing: Google Pay is on but our checkout page never handles the relyon-payment event. In the checkout page's script, listen for relyon-payment on the <relyon-card-fields> element (or call attachRelyonWallet) and send event.detail.paymentMethod unchanged to our pay route, then run npx @relyon/store-kit doctor again.
```

## wallet_listener_unverified

**What you see:** the doctor's `checkout` item is UNVERIFIED with this code: Google Pay is on,
and either some of the checkout page's scripts couldn't be read, or they mention
`relyon-payment` without a call the doctor recognizes as registering a listener.

**Cause:** the doctor reads the page's inline scripts and same-origin scripts (and the
same-origin modules they import or re-export) within a bounded count and size.
A script on another origin, a package import, one that is too large, or one
past the bound can't be read, so a missing listener can't be told apart from
one in that script. It counts only `addEventListener("relyon-payment", …)` or a
call to `attachRelyonWallet(…)`; the event name held in a constant, or the
helper defined but never called, isn't proof of a listener.

**How to confirm:** complete a Google Pay sheet in Test on the checkout page and check that the
store's pay route receives the payment method.

**Fix:** keep the `relyon-payment` listener (or the `attachRelyonWallet` call) in an
inline script or a small same-origin script, or check it by hand and record
this item as open.

**Prompt for your coding agent:**

```text
The Relyon store-kit doctor reports wallet_listener_unverified for the checkout item. Make sure our checkout page calls attachRelyonWallet(...) on its relyon-card-fields element, or calls addEventListener("relyon-payment", ...) with the event name written literally, in an inline script or a same-origin script file the page loads directly, then run npx @relyon/store-kit doctor again.
```

## google_pay_state_unknown

**What you see:** the doctor's `checkout` item is UNVERIFIED with this code: it found no
`relyon-payment` listener, and it couldn't tell whether Google Pay is on.

**Cause:** the served card fields have no readable `client-token`, and the no-charge
self-test didn't run, so the doctor can't tell whether a listener is needed.

**How to confirm:** check the doctor's line for why the self-test didn't run (no Test key, Live,
or Relyon couldn't be asked).

**Fix:** run the doctor in Test with the store's Test key. If the page only adds the
`client-token` in the browser, render it on the server.

**Prompt for your coding agent:**

```text
The Relyon store-kit doctor reports google_pay_state_unknown for the checkout item. Make sure RELYON_API_KEY holds the store's Test key where the doctor runs and that the checkout page renders the client-token from kit.cardFields on the server, then run npx @relyon/store-kit doctor again.
```

## card_fields_session_failed

**What you see:** the doctor's `checkout` item is FAIL with this code. The line names Relyon's
refusal (status and code).

**Cause:** the no-charge self-test asked Relyon for a card-fields session the way the
checkout page does, and Relyon refused, so the page's card fields can't load
either. Common causes are a processor that isn't set up for the store, or a
key without payment access. Nothing was tokenized or charged.

**How to confirm:** call `kit.cardFields` from the store's server with its key and read the
error it throws.

**Fix:** resolve the refusal the line names (set up the processor, or use a key with
payment access), then run the doctor again.

**Prompt for your coding agent:**

```text
The Relyon store-kit doctor reports card_fields_session_failed with Relyon's refusal code. Find out why Relyon refuses to open a card-fields session for our store with our RELYON_API_KEY (processor setup, key scopes), fix it, then run npx @relyon/store-kit doctor again.
```
