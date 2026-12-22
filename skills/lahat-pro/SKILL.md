---
name: lahat-pro
description: 'Use when anyone — with or without a Lahat Pro account — wants to design, price or share a Lahat Pro wardrobe/closet (no account: build, validate, an estimate and a link to send), or when a designer (or office staff) wants to design, price, revise or quote a Lahat Pro wardrobe/closet from the terminal — phrases like "design a wardrobe for my customer", "a 2.4 m wardrobe with drawers", "price this design", "make it 3 m wide", "send the customer a quote", "validate my wardrobe config" — OR to look up their own projects, customers, designs, orders and quotations and their PDFs, e.g. "find the customer with phone 05x", "who is on this project", "what is the status of this order", "download the order PDF". Office staff keys can also look up registered users and other designers'' projects (staff.md). Drives the `lahat-pro` CLI (HTTP client over the configurator API); a WardrobeConfig JSON file on disk is the unit of work for design verbs, and every lookup verb is read-only.'
license: MIT
---

# Lahat Pro CLI

Build, validate, price, save, and stage wardrobe designs from the terminal via the
`lahat-pro` CLI. A **`WardrobeConfig` JSON file on disk is the unit of work**. The
agent loop is: **init → edit → validate → price → plan → apply**.

## Without an account

Everything below the sign-in line needs `lahat-pro login`. These do not — they call
Lahat Pro's public API, with no key (a stored key is never sent there):

1. `lahat-pro catalog materials` / `handles` / `aluminum-fronts` — the ids a config may name.
   `lahat-pro catalog designs` lists ready designs; `lahat-pro catalog design <slug> > wardrobe.json` takes one as a start.
2. `lahat-pro init [--width <cm>] [--position <pos>] … > wardrobe.json` (or `init --from <slug>`).
3. Edit `wardrobe.json` (shape below).
4. `lahat-pro validate wardrobe.json` — `valid`, or the problems to fix (exit code 1).
5. `lahat-pro price wardrobe.json` — **an estimate**, VAT included, with assembly,
   transport and measurement beside it. Say so to the person in those words: it is
   Lahat Pro's estimated price, and the final price is set after a measurement visit.
   Print the sentence the command prints; don't round it into a quote.
6. `lahat-pro link wardrobe.json` — a short address (`…/d/<code>`) that opens the design
   read-only with its estimate. **Give the person that address**: it is how they see the
   design, and signing in there keeps it in their own account. It lives 30 days after it
   was last opened.

`describe wardrobe.json` works too. What needs sign-in: saving (`apply`, `designs …`),
`plan`, `prompt`, projects, customers, orders and quotations — any of them run without a
key exits with code **3** and `This needs sign-in. Run \`lahat-pro login\`.` A public limit
answers `limit reached (<code>), try again in N s`: wait that long, don't retry at once.

**With an account, start with `lahat-pro whoami --json`.** It tells you who you work for (`role`) and what
the key may do (`agent.scopes`). This file is everything a designer needs. If the scopes
include `staff:read` or `orders:transition`, the key belongs to office staff — also read
[staff.md](staff.md) for the extra verbs; otherwise don't reach for them.

## Never invent an id — read the catalog

A config names colours, a handle and (optionally) aluminium door fronts by **id**, and
those ids are data that changes. `validate` and every save through your key **reject an
id the catalog does not have** (`400 unknownCatalogIds`, naming the field) rather than
quietly substituting a default colour. Likewise every save and `quotations mint` through
your key **rejects a design the editor would block** (`design_invalid`, listing the rules —
the same report `validate` gives), so run `validate` and fix its errors before saving.
Before choosing an id, read the live list:

| Verb | Gives you |
|---|---|
| `lahat-pro catalog materials` | Current exterior + interior colours: `id`, surface, Hebrew name, supplier code. Use the `id` in `materialExternal` / `materialInternal` (and a table column's `table.material`) |
| `lahat-pro catalog handles` | Handle `sku` + Hebrew name (`(default)` marks the one used when `handleSku` is omitted) → `handleSku` |
| `lahat-pro catalog aluminum-fronts` | Every valid `profile` × `colorId` × `shadeId` triple for a column's `doorFront`, with names. Use the `colorId`/`shadeId` printed here — they are **not** the long database ids |
| `lahat-pro catalog material-limits` / `service-pricing` | Max part sizes per material / the public service rates |
| `lahat-pro catalog designs` / `catalog design <slug>` | The published ready designs / one of them as a bare config to start from |

Old ids you may remember (`white-melamine`, `oak-veneer`, `interior-eco-white`) are
retired — they are not in `catalog materials`, so don't use them.

**Ask for the exterior colour and the handle** before you save a design for a customer.
They are the two visible choices with no business default: left out, the design gets the
catalog's placeholder colour (turquoise) and whichever handle the catalog marks
`(default)`, which is rarely what anyone wanted.

## Prerequisites

- Install the CLI: `npm install -g @lahat-group/cli` (or run ad-hoc via `npx @lahat-group/cli <verb>`).
  The command is `lahat-pro`; the older name `wardrobe` still works and does the same.
  It ships as a self-contained binary — no build step, no extra dependencies. It holds
  no domain logic of its own; the rules live in the API.
- **Nothing works offline**: the CLI is a thin HTTP client, and every verb is served by
  the API. `catalog`, `init`, `validate`, `describe <file>`, `price` and `link` work
  without an account (above); everything else needs `lahat-pro login` first — exit code 3
  and `This needs sign-in. Run \`lahat-pro login\`.` means exactly that. With a key, the
  design verbs use the account's own API (a designer's `price` is the price, not an estimate).
- `lahat-pro login` runs the OAuth device flow — it prints a
  user code, opens `/activate` in the browser, and stores a scoped agent key at
  `~/.config/wardrobe/config.json` (chmod 600). Confirm with `lahat-pro whoami`.
- The CLI targets the **production** API by default. Set `WARDROBE_API_URL` to override
  (e.g. `http://localhost:3001/api` for a local dev server).
- Every verb accepts `--json` for machine-readable output. Read those; don't scrape prose.

## Where a design goes — customers, projects and your Play room

Every design is saved into a **project**, and every project belongs to a **customer**.
`lahat-pro projects list` shows yours with each one's customer; `--phone <number>` finds a
customer's project by their number.

- **The CLI cannot create a customer or a project.** For a new customer, ask the user to
  add the customer in the web app and open them (that gives the customer their project),
  then `lahat-pro projects list` to get its id.
- **Your Play room** is the project whose customer is you (your own name on both). It is a
  sandbox for trying things out — save experiments there, never a real customer's design,
  and archive what you no longer need.
- A customer invited into a project is a **member** (`lahat-pro projects members <id>`) and
  sees every design saved there. Don't save drafts or experiments into a customer's project.

## The loop

1. **init** — `lahat-pro init [--width <cm>] [--position <pos>] [--height <cm> | --ceiling <cm>] [--depth <cm>] > wardrobe.json`
   emits a fresh, valid `WardrobeConfig` on the Lahat Pro defaults below (full-width,
   split into columns). `--width` is the **gross** wall measurement; the server turns it
   into the net width for `--position`, and sets the height/ceiling pair.
2. **edit** — modify `wardrobe.json` directly (see shape below).
3. **validate** — `lahat-pro validate wardrobe.json` (or `-` for stdin). Runs the
   **live** constraint pipeline server-side — the same rules `lahat-pro price` enforces,
   so a config `validate` approves can never be one `price` rejects.
   Exit 0 = valid; exit 1 + structured errors otherwise. Do this after every edit.
4. **price** — `lahat-pro price wardrobe.json` → authoritative total in **NIS** from
   the API's unified area×rate engine — **before VAT** (see below).
5. **plan** — `lahat-pro plan wardrobe.json` → dry-run price **plus a BOM preview**.
   Mutates nothing. Use this to preview before applying.
6. **apply** — `lahat-pro apply wardrobe.json --project <id> [--name <name>]` → saves
   the config as a design in that project and prints its `{id}`. **`--project` is
   required.** `lahat-pro designs create <file> --project <id>` is the same verb under
   the `designs` group, if that reads more clearly in context.

### Prices are before VAT

Every number the CLI prints — `price`, `plan`, `designs get` (`nisTotal`, `serviceTotal`)
— is **before VAT**. The web app, the quotation PDF and the customer all see it **with
VAT, rounded to whole shekels**: `round(price × (1 + vatRate))`, where `vatRate` comes
from `lahat-pro catalog service-pricing` (0.18 today). A design that prices at 5,052.94
here shows as **5,962** on the website. When you tell the user a price, say which one it
is — and use the VAT-inclusive figure for anything the customer will see. Services
(`serviceTotal`) are separate and also before VAT; the project total the customer pays is
the designs plus the services they bought, with VAT.

### Lahat Pro defaults — apply them unless the user says otherwise

`init`, `lahat-pro prompt` and the web wizard all start from these; keep to them when you
edit a config by hand.

- **Width is gross.** Every width the user gives is what they measure on the wall (a niche:
  its opening). Pass it to `init --width` with the right `--position`. The config's own
  `width` is **net** — if you change it by hand, net = gross − 5 (corner), − 4
  (freestanding), − 6 (niche).
- **Position.** Not in a niche → against a side wall: **`right-corner`** unless the user
  says left. `freestanding` only when they say it stands free of side walls.
- **Height and ceiling stand 3 cm apart.** A ceiling → `--ceiling` (height = ceiling − 3,
  at most 278). A wardrobe height → `--height` (ceiling = height + 3). Neither → 277 under
  a 280 ceiling. Editing JSON, keep `ceilingHeight` = `height` + 3.
- **Depth 60 cm** (doors included) unless stated. **On the 8 cm sockel** (`"sockel": true`).
- **Interior colour:** warm oak mix (אלון חם מיקס, `interior-kh62-dt`) unless asked.
- **Columns:** equal widths (`"widthMode": "min-doors"`), as `init` and the wizard build them.
- **Drawers:** "one drawer" or "two drawers" → a pair of small (15 cm) drawers on the
  **second level from the bottom**; "three drawers" → one large (33.5 cm) with the two small
  above it, **from the floor**, in one column. A size the user names wins. `lahat-pro prompt`
  and the wizard place them; editing modules, leave one level free under a two-drawer stack.
- **No rail unless asked.** A column the user did not ask hanging for is all shelves. Asked
  for hanging (תלייה) → a standard rail, one level below the highest position (one shelf above
  it), back at the top only when it would not clear the drawers. Asked for סרוויטו → a
  pull-down rail (`railKind: "pull-down"`). Never swap one for the other. The one exception:
  the **corner of an L** (its covered column) always gets a rail with a shelf above it, unless
  the run is too shallow for a normal rail (then shelves).
- **Lighting only when asked**, per column by its doors: a column with doors →
  `"ledControl": "sensor"` (volumetric sensor), an open column → `"ledControl": "remote"`. A
  wardrobe with both gets both, each column by its own doors.
- **Glass / mirror doors** go on **every** door unless the user names columns (never on an
  open column). In an **L or U** every front is **Pharma** (Quadro is not allowed there; a stored Quadro front is
  read as Pharma, gold as black): glass with no details → a black Pharma frame with clear glass. On the L's / U's covered column
  the front frames the opening door only (the hidden part stays a board). Elsewhere glass with no details → a black Quadro frame with
  clear glass (`"doorFront": { "profile": "quadro", "colorId": "black-matte", "shadeId":
  "clear" }`); a mirror → a black Pharma frame with the regular mirror (`"profile": "pharma",
  "colorId": "black-matte", "shadeId": "mirror"`). A frame colour or glass type the user
  names wins — check it against `lahat-pro catalog aluminum-fronts`.

### Describing a wardrobe in words

If the user describes what they want instead of giving dimensions —
"a 2.4 m wardrobe, three drawers, glass doors" — use
`lahat-pro prompt <projectId> "<their words>" [--locale he|en] [--out draft.json]`. It
writes a draft config to a file (default `./prompt-<timestamp>.json`) and prints the
**assumptions** it made (e.g. "assumed a right corner", "column 2: shelves, since no hanging was
asked for", "glass doors: Quadro profile in black, clear glass" — one line for every default above
that fired), plus any adjustments and warnings.
Saves nothing. Then: **show the user the assumptions and ask them to confirm** → `validate`
→ `price` → `apply`. Treat the draft as a starting point, never as a finished design.

What a description can ask for (anything else is ignored, and the assumptions say so):
column hanging (tall / short / double, optionally a **pull-down rail**), drawers, LED, glass or
mirror aluminium doors, an **open column**, a **rotated end unit** (יחידה מסובבת — first/last
column, 30–60 cm, not against a wall), a **desk (table) column** with or without a drawer and
with 2, 3 or 4 shelves, a **floating table** (שולחן מרחף — a desk with no sides of its own, 60–200 cm,
3 shelves, no drawer; between two ordinary columns or at an end against a wall), a **niche frame** (מסגרת נישה), **no sockel** ("בלי סוקל" — the wardrobe
then stands on 1 cm feet) and an **air-condition top panel** (פאנל למזגן). The AC panel needs a
top panel taller than 25 cm, so it only appears when the stated height/ceiling leave that gap;
with the default 3 cm gap the draft reports `ac_panel_unavailable` instead — ask the user for
the ceiling or the wardrobe height rather than guessing. An **L-shaped corner** (two walls that
meet — "main wall 2.8 m, second wall 2 m") is describable too; the draft is then a corner config
(see *L-shaped corners* below). If only one wall is described, the second is assumed (wall B 180 cm,
depth 55 cm, both ends against a wall) and the assumptions say so — confirm it with the user.

It takes 10–30 s and each call spends a **daily per-key allowance** (`429` says when it is
used up) — don't loop it, and don't retry a `424` without rephrasing. Prompts are capped
at 1000 characters. A project that already has an order answers `423` before any model call.

### Services (assembly / transport / measurement)

Each service is bought **per design**, with a flag pair on `apply`, `designs create`,
`designs update` and `designs duplicate`: `--assembly` / `--no-assembly`,
`--transport` / `--no-transport`, `--measurement` / `--no-measurement`. Only the flags you
pass are sent. **A service you do not mention keeps its current value** — `designs update
--file cfg.json` with no service flag leaves the design's services untouched, and on a new
design an unmentioned service is off. The price you quote the user must include the
services they asked for, so pass the flags rather than assuming.

## Revising a saved design

`lahat-pro designs update <id> [--file <config>] [--name <name>] [service flags]` revises a
design in place — pass any of them. Prefer this over creating a second design when the user
is iterating; a project accumulating `CLI design`, `CLI design 2`, `CLI design 3` is
almost always a bug in how the agent worked, not what the user wanted.

**Always start from the stored config.** `designs update --file` replaces the **whole**
config, so a resize built from a description instead of the saved design wipes its interior
layout, materials and hardware. The safe loop for "make it 3 m wide" is:

```bash
lahat-pro designs get <id> --config > cfg.json   # the bare config, exactly what update reads back
# edit ONLY what was asked in cfg.json (a column is at most 120 cm: widen column widths)
lahat-pro validate cfg.json && lahat-pro price cfg.json
# show the user "from 2.77 m to 3.00 m, price X → Y" and wait for a yes
lahat-pro designs update <id> --file cfg.json
lahat-pro designs get <id> --json                # nisTotal = the new price
```

`designs get <id>` alone prints one line (name, size, price, version); `--json` prints
`{ id, projectId, name, version, nisTotal, serviceTotal, config }`.

Validate and price the new config **before** updating, same as for a create.

Two refusals to expect, neither of which is retryable:

- **`409 stale_version`** — someone edited that design (usually the human, in the web
  app) after you read it. The CLI sends the version it last saw precisely so this
  fails loudly instead of overwriting their edit. Re-read the design, re-apply the
  user's intent on top, and tell them it changed underneath you. **Never** loop.
- **`423 projectLocked`** — the project has a live (non-cancelled) order, which froze
  its designs. No design in it can be created, updated or deleted, and no new quotation
  revision minted, until a human cancels that order — whoever's key it is. Say so; don't
  try another design or another verb. (Check
  `lahat-pro orders list --project <id> --open` first to tell the user *why* before trying.)

Note that updating a config **clears the design's thumbnail** (the stored image was of
the old config); the web app re-captures it on next view, and `lahat-pro designs thumbnail
<id>` renders a fresh one on the server on demand. That is expected, not an error.

### Copying and removing a design

- `lahat-pro designs duplicate <id> [--project <id>] [--name <name>] [service flags]` copies
  a design — into the same project, named `<name> עותק`, unless told otherwise. **Services
  are not copied**; pass the flags to set them on the copy. Prints the new id.
- `lahat-pro designs move <id> --to <projectId>` **moves** a design (not a copy: same id,
  services and pictures) into another project **of the same owner** — typically from a
  designer's play room into a customer's project. Run it without `--to` first: it lists the
  projects the design can go to (`(has an order)` ones refuse, `423`). An admin's key moves a
  designer's design for them only with `staff:write`. Another owner's project answers
  `409 different_owner`: a move never hands a design to another designer.
- `lahat-pro designs delete <id> --yes` **archives** a design. There is no restore in the
  app, so it refuses without `--yes` — and you should only pass `--yes` when the user has
  clearly asked for this design to be deleted. A project with an order answers `423`.

`lahat-pro describe <idOrFile>` gives a human-readable summary of a local file/`-`
or a saved design id.

## Reading what exists

Every read the key can reach has a verb, and they are all reads — the CLI can read
customers, projects and orders but never create or change them (only office staff can
move an order along; see staff.md). Quotations are the one other thing you can write:
`quotations mint`.

| Verb | Shows |
|---|---|
| `lahat-pro projects list` | Projects you can access (needed for `--project`) |
| `lahat-pro projects list --phone <number>` | Only projects whose **customer** has that number |
| `lahat-pro projects get <id>` | One project: customer + owning designer |
| `lahat-pro projects members <id>` | Owner plus every invited member, with roles |
| `lahat-pro customers list` | Your customers |
| `lahat-pro customers get <id>` | One customer |
| `lahat-pro customers projects <id>` | That customer's projects |
| `lahat-pro designs list --project <id>` | Designs saved in a project |
| `lahat-pro designs list` | The newest designs across every project you can see |
| `lahat-pro designs list --limit <n>` `--since <ISO>` | Same, paged — `--limit` caps rows (default 20, max 100), `--since` filters by `updatedAt >=` |
| `lahat-pro designs get <id>` | One design: name, size, live price, version. `--json` adds `projectId`, `nisTotal`, `serviceTotal` and the full `config`; `--config` prints only the bare config (what `designs update --file` reads) |
| `lahat-pro designs thumbnail <id> --out f.jpg` | The design's rendered thumbnail. A design nobody has opened in a browser has none yet, so the server renders it first (~20 s); `--render` forces a fresh render. `503` means the renderer is down — retry in a minute |
| `lahat-pro orders list --project <id>` | Every order the project has had |
| `lahat-pro orders list --project <id> --open` | Only its active (non-cancelled) order |
| `lahat-pro orders list` | The newest-**updated** orders across every project you can see — "what moved", not "what's new": a status change or a revision surfaces an old order here too |
| `lahat-pro orders list --limit <n>` `--since <ISO>` | Same, paged (`--since` filters by `updatedAt >=`) |
| `lahat-pro orders get <id>` | One order, with its designs' frozen config embedded — no second call to `designs` needed. Prints the buyer's delivery choice (`delivery: immediate` or `delivery: scheduled <date>`) once they have verified their details |
| `lahat-pro orders pdf <id> --out f.pdf` | The order PDF |
| `lahat-pro quotations list --project <id>` | That project's quote number + full revision history |
| `lahat-pro quotations list` | Every quotation you can see, **newest-generated first** — this is "latest quotes generation" |
| `lahat-pro quotations list --limit <n>` `--since <ISO>` | Same, paged (`--since` filters by `updatedAt >=`, i.e. last generated at/after) |
| `lahat-pro quotations pdf <projectId> --out f.pdf` | The project's **current** quotation revision's PDF — fetches only, never mints one |
| `lahat-pro quotations pdf <projectId> --revision <n> --out f.pdf` | A specific historical revision's PDF instead |
| `lahat-pro quotations mint <projectId> --out f.pdf` | File the quotation at the project's **current** price and download it. **Unlike `pdf`, this can mint a new revision** (1, 2, 3…, history kept) when the price moved since the last one; at an unchanged price it re-serves the stored revision. Output says which (`--json`: `minted`). Needs `quotations:write`; refused with `423` once the project has an order. Use it after a `designs update`, never speculatively — a new revision changes the number on the quote the customer holds |
| `lahat-pro help-texts` | The help-text table |

`projects list` already returns each project's **customer inline** — so "who is the
customer on each of my projects" is one call, never one call per project. Prefer
`--phone` over fetching and grepping.

Every cross-project list (`designs`, `orders`, `quotations`) takes
`--limit` (1–100, default 20) and a `--since` cursor — pass the last row's timestamp
back as `--since` to page further instead of guessing an offset. A malformed `--since` or
an out-of-range `--limit` is a `400`, not a silently-ignored filter — read the error
rather than retrying blind.

### What you can see is not what exists

The list is bounded by the key, so an empty result is as often a **visibility** answer as
a data one. `lahat-pro whoami --json` reports the truth under `agent.scopes` and `role`:

- A designer sees **their own** projects, customers, designs, orders and quotations,
  plus projects they were invited to. A project belonging to someone else answers
  `403 Forbidden`, not `404`.
- `403 insufficient_scope` means the key lacks that permission — either the verb is for
  office staff (staff.md), or the key is older than the feature: `lahat-pro login` again.

Never tell a user something does not exist when you only know your key cannot see it.
Say which it is: `403 Forbidden` means the row is someone else's, `404` means it is gone.

### Not available here

Don't reach for these; they are not CLI verbs and not agent-reachable:

- **Anything under `/admin`**, plus commissions and invitations — barred to every agent
  key at the mount (`403 agent_not_permitted`). No scope unlocks them.
- **Manufacturing-files export.** Staff-only, through the web app.

## WardrobeConfig shape (top-level)

```jsonc
{
  "roomPosition": "right-corner",     // placement
  "width": 115, "height": 277, "ceilingHeight": 280, "depth": 60,   // cm; width is NET
  "sockel": true,
  "material": "<externalMaterialId>",
  "materialInternal": "<internalMaterialId>",
  "materialExternal": "<externalMaterialId>",
  "columns": [                        // one or more columns, widths sum to `width`
    { "id": "<nanoid>", "width": 115, "modules": [ /* rails, shelves, drawers */ ] }
  ],
  "ruleVersion": "<current rule version>"
}
```

Optional features, each **absent when off — never write `false`**:

- `"sockel": true` — the 8 cm sockel; omit it to stand on 1 cm feet.
- `"acPanel": true` — vent slot in the top panel; only valid while the top panel
  (`min(ceilingHeight − height, topFillerHeight ≤ 40)`) is taller than 25 cm, else `validate` fails.
- `"nicheFrame": true` (with `roomPosition: "niche"`) — doored frame, no back, no interior.
- Per column: `"open": true` (no doors), `"rotated": true` (rotated end unit; shelves only — see
  the eligibility rules in `validate`), `"table": { "drawer": bool, "shelves": 2|3|4, "material"?: id }`
  (desk column, never `{}`), `"led": true`, `"doorFront"` (aluminium glass/mirror), `"widthLocked": true`.
- Floating table: `"table": { "drawer": false, "shelves": 2|3|4, "floating": true }` on an open column
  (`"open": true`, no doors) — the plate and shelves are fixed to the wall or to the neighbours, with no
  sides, top or back of its own. It is the one column allowed **60–200 cm** wide (every other column is
  20–120). It must be a middle column with an ordinary column on each side, or the first/last column at an
  end that stands **against a wall** (a free end, a niche frame, a table or rotated neighbour all fail
  `validate` with a `floating-table-*` error). No drawer. Give it `"widthLocked": true`, as the web wizard
  does, so a later width change never shrinks the plate. Not supported in an L-shaped corner. A `floating`
  flag on a column that cannot float prices as an ordinary table — always `validate` first.
- Rotated table: `"table": { "drawer": false, "shelves": 2|3|4, "rotated": true, "lengthCm": 75..200 }` on an
  open column (`"open": true`, no doors) — a desk standing **out from the wall** at a wall end, its long side
  along the side wall (שולחן מסובב; not the rotated *unit*, `"rotated": true` on the column). `lengthCm`
  defaults to 120 and is kept only while `rotated` is set. It must be the first/last column at an end that
  stands **against a wall**, **45–65 cm** wide, with an ordinary column beside it, and the neighbour's depth
  + 4 cm at most as its length floor (`rotated-table-*` errors from `validate`). No drawer; no niche frame,
  L, U or stack. It wins over `floating`. A `rotated` flag on a column that cannot be one prices as an
  ordinary table — always `validate` first. Design-by-prompt writes it as `"table": "rotated"`.

Prefer generating the skeleton with `lahat-pro init` rather than hand-writing it —
`init` fills materials, `ruleVersion`, and a valid column layout for you. Column
`id`s are `nanoid()` and are not stable across rebuilds.

## Wardrobe on wardrobe (stacked)

Two wardrobes stacked: **one design, one price**, `config.kind === 'stacked'`. `init` and `prompt` do not make one; edit a
file you already have (`designs get <id> --config`). Shape: `{ "kind": "stacked", "shared": { … }, "runs": [ lower, upper ] }`.

- **Heights are per unit** (`runs[0].height` + `runs[1].height` ≤ ceiling − 3, so 397 under a 400 cm ceiling). The lower unit is at most 278 cm and the **upper unit at most 120 cm** (a taller one is clamped: the upper is held to 120 and the lower takes the difference, so the total height stays). The upper may be as short as 50 cm; its shelves are set by its height (none under 60 cm, one to 99, two from 100), so any you send are replaced, and **a hanging rail (standard or pull-down) is allowed only from 110 cm** — in a shorter upper it is replaced by the shelves.
- **Edit the layout on the lower unit only.** The upper's column count and widths are overwritten to mirror it; the upper
  chooses only doors / open and its interior per column.
- **The upper holds no drawers, table, sockel, rotated column or floating table** (a rail only from 110 cm, as above), and a stack cannot use a
  niche frame — `validate` / the server strip them. The sockel belongs to the lower unit.
- `validate` paths read `runs[0]…` / `runs[1]…`; M-BOM lines carry `run: "L" | "U"` (for a stack's upper unit — not a U wardrobe's walls, which are `A` / `B` / `C`).

## Split column (one column of two boxes)

A single column of an ordinary wardrobe can be two boxes stacked — a lower cabinet with a short box above it. The design stays a
plain config; only that column changes. **Absent when off — never write `{}` or `false`.**

```json
{ "id": "…", "width": 80, "modules": [ /* the LOWER box */ ], "doors": { "count": 2 },
  "split": { "upperHeightCm": 60, "upper": { "modules": [ /* shelves; a rail only in a box of 110 cm or more */ ], "doors": { "count": 2 } } } }
```

- Only the upper box's height is stored; the lower box is `height − upperHeightCm`, so they always add up to the design
  height. Upper 50 to 120 cm, lower ≥ 70 cm (`validate`: `split-column-height`; a stored upper over 120 is priced as 120).
- The upper box holds **shelves and a rail (standard or pull-down) only** (no drawers, LED, table or rotation) — the server
  answers `400` for a drawer. It has its own `doors` / `"open": true` / `doorFront`.
- Not on a table, rotated, covered or niche-frame column, nor in a corner or a stack (`split-column-eligibility`).
- Changing the design's height moves the **lower** box; keep `upperHeightCm` between 50 and 120 and re-`validate`.
- M-BOM lines of the upper box carry `box: "upper"`; the CSV `Column` cell reads `3↑`; transport counts it as two columns.
  `init` and `prompt` do not make one.

## L-shaped corners

A corner is **one design with one price**: two ordinary wardrobes, run A on wall A and run B on wall B,
meeting at a corner of the room. It is a different top-level shape (`init` does not make one — describe it
with `lahat-pro prompt`, or edit a corner file you already have):

```jsonc
{
  "kind": "corner",
  "side": "right",                    // right corner: run A is the right-hand run, its LEFT end is the corner
  "inputs": { "wallA": 240, "wallB": 180, "depthA": 60, "depthB": 55,   // GROSS wall lengths, cm
              "farEndA": "wall", "farEndB": "wall" },                    // away from the corner: "wall" | "free"
  "shared": { "height": 277, "ceilingHeight": 280, "sockel": true, "materialExternal": "<id>", "materialInternal": "<id>",
              "heightB": 260 },       // heightB optional: wall B's own height (absent = same as wall A)
  "runs": [ /* run A: a WardrobeConfig */, /* run B: a WardrobeConfig */ ]
}
```

- **Edit only the inputs.** Everything derived is recomputed by the server on every save and price —
  each run's `width`, `depth`, `roomPosition`, side fillers, and the covered column's `width` / `blindLeaf`.
  A value you write there is overwritten, so change `inputs.wallA` / `wallB` / `depthA` / `depthB` and the
  column modules / doors / LED / materials, never the derived fields. To resize, `designs get <id> --config`,
  change `inputs`, `validate`, `price`, then `designs update`.
- **The covered column** (run A's corner-end column, the one with `blindLeaf`) is partly hidden behind wall B:
  two doors (the hidden one always a board), **shelves and a rail only** — no drawers, open, table, floating table or rotated; LED and a Pharma glass/mirror front on the opening door are allowed (none once its door is removed by `blindLeaf.openBay`; LED there takes `"remote"`). Run B's
  corner-end column is never table/rotated (it may be open; its filler stays). Depth B is 37–62 cm.
- `validate` reports a corner's problems with paths like `runs[0].columns[1]…`; `describe` and `price` take
  the whole corner; `apply` / `designs create|update|duplicate` save it. Colour and handle ids are checked in
  `shared` and in both runs, like for a wardrobe.
- The air-condition panel, sockel and per-wall height are per wall / shared as above; the top panel can
  differ per wall when the heights differ.

## U-shaped wardrobes (three walls)

A U is **one design with one price**: three ordinary wardrobes — the left wall (`runs[0]`, tag `A`), the back wall
(`runs[1]`, `B`) and the right wall (`runs[2]`, `C`) — joined by two corners. `init` does not make one; edit one you already
have (`designs get <id> --config`). Its top-level shape:

```jsonc
{
  "kind": "u",
  "covered": { "left": "side", "right": "side" },   // at each corner, which wall goes INTO it: "side" | "back"
  "inputs": { "wallLeft": 200, "wallBack": 300, "wallRight": 180, "depthLeft": 60, "depthBack": 60, "depthRight": 55,
              "farEndLeft": "free", "farEndRight": "free" },   // GROSS cm; far end: "wall" | "free"
  "shared": { "height": 250, "heightBack": 250, "heightRight": 250, "materialExternal": "<id>", "materialInternal": "<id>" },
  "runs": [ /* left */, /* back */, /* right */ ]
}
```

- **Edit only `inputs`, `covered` and the column contents.** Every derived value (run widths, depths, fillers, `blindLeaf`) is
  recomputed by the server on every save and price; a value you write there is overwritten. `heightBack` / `heightRight` are
  optional (absent = the left wall's height) and at most `ceiling − 3`.
- **Four layouts** (`covered.left` / `covered.right`): `side` = that side wall goes into the corner and has the covered
  column, `back` = the back wall does (a back wall can have two covered columns). A covered column holds shelves and a rail
  only (two doors, no drawers / open / table / rotated; LED and a Pharma front on the opening door are allowed); the wall in front keeps its corner-end column doored or open, never a desk or rotated.
- **Rules:** the floor between the side walls (`wallBack − depthLeft − depthRight`) must be ≥ 110 cm (`u-clear-floor`: saved but
  not orderable); a covering wall's depth is 37–62 cm (`u-covered-range`); a wall too short for its run is refused (`400`,
  schema). No split column and no floating table in a U; it cannot be stacked. `validate` paths: `inputs.*` for those rules,
  `runs[0..2]…` for the rest; M-BOM lines carry `run: "A" | "B" | "C"` (a tag names a wall by position, not whether it is covered).
- `describe`, `validate`, `price`, `apply` and `designs create|update|duplicate` take a U like a regular design; catalog ids
  are checked in `shared` and in all three runs. **A server may have U writes switched off:** the answer is
  `409 u_wardrobe_disabled` — tell the user, do not retry.

## Guardrails — committing to an order requires a human

- **The CLI can read orders but never place one.** Its key carries `profile:read`,
  `projects:read`, `customers:read`, `designs:read`, `designs:write`, `orders:read`,
  `price:read`, `quotations:read`, `quotations:write` — **every write beyond designs and
  quotations is absent**, and so is every admin scope. `lahat-pro orders list`,
  `orders pdf`, `quotations list`, `quotations pdf` and `quotations mint` work; creating or
  changing an order or a customer answers `403 insufficient_scope`. A
  project that has never been quoted on the web app has no revision to fetch —
  `quotations pdf`/`quotations list --project` answer `404 quotation_not_found`, not an
  empty document — `quotations mint` is how a first revision is filed. Don't attempt
  admin/catalog operations.
- To turn a saved design into an order, direct the **human** to the web app: they
  open the project, review the design, and complete the **verify-details** flow —
  which computes the final price, freezes the PDF, and advances the order. Only a
  human does this. Your job ends at `apply` (a saved design) plus a clear summary.
- This is now a **scope** boundary rather than a property of the API surface: other
  registered clients may hold `orders:write` and *draft* an order (status `created` —
  no frozen PDF, no confirmation email). But `orders:commit`, which gates
  `verify-details`, is held by no client at all, so the commitment step stays human
  for every agent. See `docs/bot-api.md`.

## Do not send order-status updates

The customer is emailed automatically at every stage of their order (confirmed,
measurement, production, installation…). `lahat-pro orders get` tells you where an order
stands when someone **asks**, but don't proactively message customers about status changes
— the emails own that, and a second message from you contradicts or duplicates them.

## Error handling

Zod validation errors from the API return `{ error, issues, fix_hint }`. Read
`fix_hint` — it names the offending field/path and how to correct it. Re-run
`validate` locally before retrying a networked verb.
