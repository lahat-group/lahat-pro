# Lahat Pro CLI — staff keys (admin / support)

Read this only when `lahat-pro whoami --json` shows `staff:read` (or `orders:transition`)
under `agent.scopes`. A designer's or client's key has none of these, and every verb
below answers `403` for it — don't try them.

## What a staff key sees and may change

- A key approved by an **admin or support** user *and* carrying **`staff:read`** sees
  **every** project, customer, order and quotation in the system — and can use
  `lahat-pro users list` / `users by-phone` at all. That scope is granted only to
  staff, only for GETs, and is listed by name on the consent screen.
- The same approver also receives **`staff:write`**, which lets `designs create` /
  `designs update` land in a project the admin does not own.
- **No key bypasses a locked project.** A project with a live order answers
  `423 projectLocked` even to an admin's key with `staff:write` — the API holds agents
  to the rule the web app relaxes for office staff. Revising an ordered design goes
  through the web app.
- Old keys lack newer scopes: a key logged in before 2026-09-05 lacks `staff:read`,
  before 2026-09-12 `quotations:read`, before 2026-10-02 `quotations:write`. A
  `403 insufficient_scope` on those, or a `403 Forbidden` on a write to someone else's
  project, means `lahat-pro login` again.

## Staff-only verbs

| Verb | Shows / does |
|---|---|
| `lahat-pro projects list --designer <idOrName>` | Only projects owned by that designer |
| `lahat-pro designs list` / `orders list` / `quotations list` | With `staff:read`, the newest across the **whole tenant**, not just yours |
| `lahat-pro users list` | Registered accounts, **newest-registered first** |
| `lahat-pro users list --limit <n>` `--since <ISO>` | Same, paged (`--since` filters by `createdAt >=`) — `--limit 5` with no `--since` is "the latest registered users"; omit both, paging with `--since` off the last row's timestamp, for "every user in the system" |
| `lahat-pro users by-phone <number>` | The account(s) whose **own** phone is that number (`+972…`, `05…`, `052-…` all match) |
| `lahat-pro orders set-status <id> <status> [--dry-run] [--note <text>]` | **Office accounts only** (`orders:transition`, admin/support approvers). Moves the order one legal step: `paid`, `pending_measurement`, `sent_to_manufacturing`, `pending_assembly`, `provided` — never `cancelled`. Already there → "nothing changed"; an illegal step answers 409 with the reason (e.g. `pending_assembly` is only reachable from `in_manufacturing` when transport & installation was bought) — report that to a human, don't retry. `--dry-run` checks without changing; `--note` puts a receipt number on the order's history |
| `lahat-pro orders mfg-files <orderNumber> [--out <file>]` | **Office accounts only** (`orders:transition`). Downloads the factory zip of the order's latest revision by its **order number**: `interior-parts.csv`, `additional-parts.csv`, `exterior-parts.csv` and the price-free work order. The CSVs hold cost prices: send them only to the office or the factory. The filename names the revision, so check it. A warning that the designs changed after the order means: ask a person before sending anything to the factory. `409 order_cancelled` or `503 work_order_unavailable`: nothing was downloaded |
| `lahat-pro orders set-delivery-date <id> <YYYY-MM-DD> [--dry-run] [--note <text>]` | **Office accounts only** (`orders:transition`). Moves the customer's **requested** delivery date, e.g. when they say "not ready, call me in two weeks"; an `immediate` order becomes scheduled. The date must be a business day (Sun–Thu, no holiday) at least 36 business days from today — a 400 names the `earliest` allowed date, offer that. Only until the order goes to the factory (`pending_payment_1`, `paid_1`, `pending_measurement`, `measured`); later answers 409 `delivery_date_locked`, so report it to a human and don't retry. Same date → "nothing changed". `--note` (what the customer said) goes on the order's date history and into the office email. **The office is emailed; the customer is not** — you tell the customer yourself |
| `lahat-pro orders revise <id> [--dry-run] [--reason <text>] [--expected-revision <n>]` | **Office accounts only** (`orders:transition`). Pushes designs fixed after the measurement into the order — see *Fixing a wardrobe after measurement* below |

`projects list` returns each project's **customer and owning designer inline** — so "who
is the customer on each of this designer's projects" is one call with `--designer`, never
one call per project.

`users list` takes the same `--limit` (1–100, default 20) / `--since` paging as the other
cross-project lists; a malformed value is a `400`, not an ignored filter.

## `lahat-pro users` is a directory lookup, not a customer lookup

`users list` / `users by-phone` read the `User` **account** table — designers, admins,
support and self-serve clients who can sign in — not the per-project `Customer` contact
card `lahat-pro customers` reads. Each row carries the account's own `phone` (empty until
that user passes the onboarding phone step; staff never do). `users by-phone` matches
**only** that field: a customer's number never resolves to the designer who serves them,
so its answer is "who is this person", safe to act on as the caller's identity. Numbers
match as the national number, so `+972526665153` and `0526665153` are the same. More than
one row means the number is ambiguous (the field is self-declared, not unique) — say so
rather than picking one. Zero rows is normal and not an error; for the customer side of
the same number use `lahat-pro projects list --phone <number>`.

## Still not reachable, even for staff

Anything under `/admin` (catalog, rates, users' roles, commissions), invitations and the
manufacturing-files export stay in the web app — every agent key is barred from them
(`403 agent_not_permitted`), whatever its scopes.

## Fixing a wardrobe after measurement

Only between payment 1 and the factory (`paid_1`, `pending_measurement`, `measured`), and only the
wardrobe itself: you cannot add or remove a design or change services on an ordered project.
Editing another user's design needs `staff:write` (`lahat-pro whoami --json`; log in again if missing).

1. `lahat-pro orders get <orderId> --json` — note the design ids and `items[].config` (your undo copy).
2. `lahat-pro designs get <designId> --config > d.json`, change only what was measured.
3. `lahat-pro designs update <designId> --file d.json`
4. `lahat-pro orders revise <orderId> --dry-run` — if it lists a changed design you did not edit, **stop**
   and tell a human: someone else has a pending edit and revising would push it.
5. `lahat-pro orders revise <orderId> --reason "<what the measurement showed>"`

The order is updated at once. **If the answer says `CONTACT THE CUSTOMER` (or `OFFICE`, for a
white-label order), report it to a human with the amounts** — the customer is not emailed
automatically. A lost answer is safe to retry: it repeats the flag and creates no second revision.
`409 revision_locked`, `design_set_changed` or `conversion_needs_office` need a human; do not retry.
`409 stale_revision`: read the order again. `422 design_invalid`: fix the design it names.

**Undo:** write the old config back with `designs update`, then revise again. If that answer says the
price was held (`held`), the old price was **not** restored — tell a human.
