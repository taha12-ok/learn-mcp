# Stockroom Inventory — client handover

> This handover contains a simulated client scenario, not a real interview or client sign-off. The required real or classmate role-play session remains outstanding.

## 1. Discovery notes (30-minute interview)

**Hypothetical persona:** Stockroom manager at a small office-supplies distributor (fictional).
**How they track stock today:** Assumed spreadsheet-based inventory with manual reorder checks.

Questions asked, and what to listen for:

1. Walk me through yesterday: how did you know what to reorder?
2. What happens when something runs out that a customer wanted?
3. Who is allowed to spend money on stock, and who checks it?
4. How do you decide how much to order — a number, a feeling, a supplier minimum?
5. What do you do when a delivery is short or damaged?
6. Which supplier terms matter most (lead time, minimum order, payment days)?
7. What would you never let an AI do on its own?

Scenario assumptions: prioritize low-stock alerts, supplier grouping, manager approval and an auditable receiving process. These assumptions have not been validated by a client.

## 2. Proposal (one page)

**Problem.** Stock is counted in a spreadsheet that is a day old, reordering
depends on one person's memory, and nobody can say what the stockroom is worth
without opening three files.

**What we will build.** Stockroom Inventory, connected to the AI app the team
already uses. Staff ask in plain language; the app shows the stock list, the
reorder form, a purchase order, or a dashboard. Every number comes from a ledger
of stock movements, every write is recorded with who did it, and a manager
approves spending.

**In scope (pilot, four weeks).** Products, suppliers and reorder rules; stock
ledger and adjustments; reorder suggestions; purchase orders with approval and
delivery; four screens; two roles; one company per deployment account.

**Out of scope.** Barcode scanning, accounting integration, partial deliveries,
multi-warehouse transfers, supplier portals, importing a price-list PDF (all
quoted separately).

**How you will judge it.** Section 5: five acceptance tests in your words.

## 3. Price

**$249 per company per month**, billed annually, plus **$1,500 onboarding**
(catalogue, suppliers, roles, reorder rules, and the first week of hand-holding).

Included: the screens, the reorder procedure, the approval trail, and support
during business hours. Not included: accounting integration, custom reports, or
hardware.

The reasoning is in `NOTES.md` section 8: hosting for three companies is about
$26 a month; the price is for the product and the support, not the servers.

## 4. Live demo (notes to fill after the session)

Script (three minutes):

1. "What's running low?" → the low-stock dashboard. Point at the out-of-stock
   count and the suggested quantities.
2. "Show me the stock list" → the stock table, with each product's reorder point.
3. "Order what's low from Northwind" → the reorder form, change one quantity,
   save → the purchase-order card.
4. "Approve it" as a manager → the card moves to approved; as a member, the
   server refuses.
5. "The delivery arrived" → mark received, then reopen the stock table and show
   the counts moved.

Simulated feedback (not actually received): prioritize suggested quantities, visible supplier terms, clear approval status and a stock movement history.
Proposed follow-up changes (not client-agreed): validate reorder quantities and approval visibility; consider partial deliveries in a later iteration.

## 5. Acceptance tests (in the client's words)

| # | The client's test | Result |
| --- | --- | --- |
| 1 | "I ask what is low and I get a list I could act on, with amounts." | Developer chat evidence: low-stock summary returned; exact screen and quantities not independently verified. |
| 2 | "I can order from my usual supplier without typing SKUs." | Not verified by a client. |
| 3 | "Only a manager can approve spending, and I can see who approved what." | Not verified by a client. |
| 4 | "When a delivery arrives, the counts change and I can see why." | Not verified by a client. |
| 5 | "I cannot see another company's stock, even by asking directly." | Not verified by a client. |

Each test is marked **passed** or **failed** after the client tries it. A failed
test is a defect, not a negotiation.

## 6. Executed AI-simulated client evaluation (December 2026)

Evaluator: ChatGPT acting as a fictional stockroom manager, with the learner's authorization. This is actual read-only connector testing, not a human interview, commercial acceptance or client sign-off.

| Check | Observed result | Verdict |
| --- | --- | --- |
| Low-stock list | Six products: five low, one out of stock; A4 has 18 reams against reorder point 40. | Pass |
| Reorder planning | Six suggestions, total $1,293.10; A4 target 120 minus 18 equals 102. | Pass |
| Purchase order visibility | Three orders: two approved and one pending; each $758.70. Approval attribution is present for approved orders. | Pass (read-only) |
| Dashboard | Ten products, six needing attention, stock cost $680.10, retail value $1,413.62; structured dashboard returned. | Pass |
| Draft visibility | Empty draft reported clearly with a next action. | Pass |

### AI client feedback

The low-stock list and reorder quantities are actionable, and the dashboard agrees with the stock list. Purchase order status and approval attribution are useful for oversight. The app is suitable for further pilot testing. A key improvement is to account for outstanding purchase orders in reorder suggestions: two approved orders already cover the same Northwind products, yet the current suggestions still recommend their full target gaps. Warn about duplicate purchasing and distinguish on-hand stock from incoming stock. Also consider partial delivery handling and clearer supplier lead-time visibility.

Five of five read-only checks returned the expected data. No orders were created, approved or received and no stock was changed during this evaluation. Role enforcement, receiving, cross-tenant isolation, Claude rendering and human acceptance were not independently tested in this session. The original human/classmate acceptance tests above remain outstanding unless the examiner explicitly accepts AI role-play instead.
