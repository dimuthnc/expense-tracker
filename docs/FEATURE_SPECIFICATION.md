# Personal Expense Manager — Feature & Functionality Specification

> **What this is.** A platform-neutral description of everything the Personal Expense Manager does,
> written so that another client (a native mobile app, a desktop app, a rewrite) can reproduce the
> same behaviour and exchange data files with the web app without reading the React source.
>
> **What it is not.** It is not an implementation guide for the web app — that is
> [`AGENTS.md`](../AGENTS.md), which stays the source of truth for code structure. Where this document
> and the code disagree, the code wins and this document should be corrected.
>
> **Baseline.** Written against `main` at commit `77c735d` (December 2026). Requirement IDs
> (`F-xx`, `FR-xx`, `EX-xx`) are stable so other projects can reference them.

---

## Contents

1. [Product summary](#1-product-summary)
2. [Glossary](#2-glossary)
3. [Feature inventory](#3-feature-inventory)
4. [Data model](#4-data-model)
5. [Functional requirements](#5-functional-requirements)
6. [Exchange format (JSON) contract](#6-exchange-format-json-contract)
7. [Calculation reference and worked example](#7-calculation-reference-and-worked-example)
8. [Card statement CSV import — algorithm reference](#8-card-statement-csv-import--algorithm-reference)
9. [Behaviours to preserve, and quirks to know about](#9-behaviours-to-preserve-and-quirks-to-know-about)
10. [Known limitations](#10-known-limitations)
11. [Web-only concerns](#11-web-only-concerns)
12. [Visual language](#12-visual-language)
13. [Compatibility acceptance checklist](#13-compatibility-acceptance-checklist)

---

## 1. Product summary

A single-person budgeting tool organised around a **billing cycle** (by default the 15th of one month
to the 15th of the next, matching a credit-card statement and a salary). For one cycle the user records
spending in four **ledgers**, sets an **expected income** and a **savings target**, and the app derives,
live:

- how much budget is left after card spending, installments, fixed costs and savings,
- how much that leaves per remaining day of the cycle,
- totals by category and by card, two distribution charts, and the ten largest transactions.

One cycle's data is one **statement export** — a JSON file. The JSON file is the only way data is saved
and restored, and the only way the web app and any other client share data. The app has no server-side
storage; everything else is computed from the file's contents.

Supporting features: user-editable lists of categories and payment methods, a one-way import of a bank's
card-statement CSV with duplicate detection, and a read-only cycle report (HTML or PDF).

---

## 2. Glossary

| Term | Meaning |
|------|---------|
| **Cycle** | The budgeting period: `cycleStart` → `cycleEnd`, both `YYYY-MM-DD`, both days inclusive. Default 15th → 15th, so consecutive cycles share their boundary day. |
| **Ledger** | One of the four row tables: credit card expenses, installments & monthly bills, fixed costs, cash expenses. |
| **Configuration lists** | Three user-editable vocabularies: categories, card payment methods, cash payment methods. |
| **Legacy value** | A row value (category, card, method) that is no longer in its configuration list. Kept and shown, never rewritten. |
| **Validated** | A per-row tick meaning "I have checked this against the bank statement". Affects no total. |
| **Import key** | A fingerprint stored on card-expense rows created by the CSV import (`dbs1:` + 16 hex chars). Used to skip already-imported bank lines. |
| **Statement export** | The JSON file holding one cycle's full data (§6). Informally also called a "statement" or a saved "report". |
| **Cycle report** | A read-only HTML/PDF document generated from the current cycle (§5.7). Not a backup format — cannot be imported. |
| **Seeded blank row** | The single empty row each ledger shows when it has no data, so the UI is never an empty grid. Never exported. |

> Naming note for other clients: "report" already means the HTML/PDF **cycle report** here. If a client
> adds named saved snapshots of statement exports, calling them *statements* (or *saved cycles*) avoids
> the clash.

---

## 3. Feature inventory

| ID | Feature | Status | Summary |
|----|---------|--------|---------|
| F-01 | Billing cycle | ✅ | Auto-set to the cycle containing today; previous/next cycle; editable start/end dates; days left. |
| F-02 | Configuration lists | ✅ | Add/remove categories, card payment methods, cash payment methods. Removal preserves row values as legacy. |
| F-03 | Credit card expenses ledger | ✅ | Description, amount, category, card, validated. Add, duplicate-last, delete. |
| F-04 | Installments & monthly bills ledger | ✅ | Description, monthly amount, months left, card, validated; per-row total remaining. |
| F-05 | Fixed costs ledger | ✅ | Description, amount, validated. |
| F-06 | Cash expenses ledger | ✅ | Description, amount, cash payment method, category. No validated flag. |
| F-07 | Ledger footers | ✅ | Per-ledger totals; installments show monthly total and total remaining. |
| F-08 | Expected income & savings target | ✅ | Two user inputs that drive the remaining budget. |
| F-09 | Financial summary | ✅ | Remaining budget (with over-budget state), per-day figure, days remaining, four ledger totals, projected savings. |
| F-10 | Totals by category / by card | ✅ | Two tables over the configured lists. |
| F-11 | Distribution charts | ✅ | Two donut charts: card spend by category; card spend + installments by card. |
| F-12 | Top 10 transactions | ✅ | Largest card expenses and installments, ranked. |
| F-13 | JSON export | ✅ | Whole cycle → pretty-printed JSON file. |
| F-14 | JSON import | ✅ | JSON file → replaces the whole current cycle. |
| F-15 | Card statement CSV import | ✅ | DBS/POSB unbilled-transactions CSV → new card expense rows, with preview, duplicate detection and cycle validation. |
| F-16 | Cycle report | ✅ | Self-contained HTML download, or PDF via the print dialog, in the current theme. |
| F-17 | Theme | ✅ | Dark (default) and light; choice remembered. |
| F-18 | Keyboard shortcut | ✅ | Alt + A adds a card expense row (web). |
| F-19 | In-app documentation | ✅ | `/docs` page for end users (web). |
| F-20 | Sign-in gate | ✅ (web-only) | Google sign-in protects the deployed site. Does **not** scope or store data. |
| F-21 | Persistence between sessions | ❌ | Closing the tab loses everything not exported. |
| F-22 | Undo, sort, filter, search | ❌ | Not present. Deletes are immediate. |
| F-23 | Multi-currency | ❌ | One implicit currency, no symbol. |
| F-24 | General CSV export/import | ❌ (removed) | JSON is the only backup format. |

---

## 4. Data model

### 4.1 Cycle-level fields

| Field | Type | Default | Notes |
|-------|------|---------|-------|
| `cycleStart` | date `YYYY-MM-DD` | start of cycle containing today | Calendar date, local time, never a timestamp. |
| `cycleEnd` | date `YYYY-MM-DD` | end of cycle containing today | Inclusive. |
| `expectedIncome` | decimal ≥ 0 | empty (treated as 0) | User input. The UI allows the field to be empty; empty and 0 are equivalent. |
| `expectedSavings` | decimal ≥ 0 | empty (treated as 0) | User input, labelled "Savings target". |
| `categories` | ordered list of unique strings | `Grocery, Outside Food, Transport, Health, Household, Entertainment, Other` | Order is display order. |
| `cardPaymentMethods` | ordered list of unique strings | `HSBC, CITI, SC, Trust, DBS` | |
| `cashPaymentMethods` | ordered list of unique strings | `Cash, Paylah, Bank Transfer` | |

### 4.2 Ledger rows

Every row also has an internal **id** (per-ledger, monotonic, starting at 1). Ids are UI keys only:
they are never exported and are renumbered from 1 on every import.

| Ledger | Field | Type | Default for a new row |
|--------|-------|------|-----------------------|
| **Card expense** | `description` | string | `""` |
| | `amount` | decimal | `0` |
| | `category` | string | last row's category if still configured, else first category |
| | `payment` | string (card) | last row's card if still configured, else first card |
| | `validated` | boolean | `false` |
| | `importKey` | string, optional | absent (set only by the CSV import) |
| **Installment** | `description` | string | `""` |
| | `amount` | decimal — the **monthly** charge | `0` |
| | `remainingMonths` | integer ≥ 0 | `0` |
| | `card` | string | first card |
| | `validated` | boolean | `false` |
| **Fixed cost** | `description` | string | `""` |
| | `amount` | decimal | `0` |
| | `validated` | boolean | `false` |
| **Cash expense** | `description` | string | `""` |
| | `amount` | decimal | `0` |
| | `paymentMethod` | string | first cash payment method |
| | `category` | string | first category |

Derived per row (not stored): installment **total remaining** = `amount × remainingMonths`.

### 4.3 What is *not* in the model

No row dates (except inside the CSV import preview), no currency, no schema version, no export
timestamp inside the file (it is in the filename), no user identity.

---

## 5. Functional requirements

### 5.1 Billing cycle (F-01)

- **FR-01** On first start, the cycle is the one containing today: if today's day-of-month ≥ 15, the
  cycle is this month's 15th → next month's 15th; otherwise last month's 15th → this month's 15th.
  December → January and January ← December roll over the year.
- **FR-02** *Previous / next cycle* moves both dates by −1 / +1 month and re-anchors both to the 15th,
  even if the user had edited them to another day.
- **FR-03** Start and end dates are individually editable as dates. Changing the cycle changes **only**
  the dates — rows are not filtered, moved or cleared. (A cycle is a label on the current data set.)
- **FR-04** Days are counted on the calendar, both ends inclusive:
  - `totalDays = end − start + 1`
  - `daysElapsed` = 0 before the start; otherwise `min(totalDays, today − start + 1)` (today counts as elapsed)
  - `daysRemaining = max(0, totalDays − daysElapsed)` — labelled "Days remaining, excluding today"
  - invalid or reversed dates → all three are 0, never an error.
- **FR-05** The cycle range is shown in the page header and on the cycle panel together with days left.
- **FR-06** Cycle status (used by the report): *Cycle not set* (missing/reversed dates), *Cycle not
  started* (today < start), *Cycle in progress*, *Cycle closed* (today ≥ end).

### 5.2 Configuration lists (F-02)

- **FR-10** Each list supports add and remove. Adding trims whitespace; empty or duplicate (exact,
  case-sensitive) values are ignored. New values append to the end.
- **FR-11** Removing a value does **not** modify any row. A row whose value is no longer listed keeps it;
  the picker shows it as an extra, warning-coloured option `"<value> (legacy)"`, still selectable, until
  the user picks something else.
- **FR-12** Lists may become empty. New rows then get `""` for that field.
- **FR-13** Pickers for category, card and cash method always draw from the current list plus the row's
  own legacy value, if any.

### 5.3 Ledgers (F-03 – F-07)

- **FR-20** On start and after every JSON import, each ledger shows at least one row: a ledger with no
  data gets one seeded blank row.
- **FR-21** *Add* appends a blank row with the defaults in §4.2. For card expenses the new row inherits
  the previous row's category and card (if still configured).
- **FR-22** *Duplicate last* (card expenses only) appends a full copy of the last row — description and
  amount included — with `validated = false` and **without** `importKey` (the copy is hand-made, not a
  bank line). If the ledger is empty it behaves like *Add*.
- **FR-23** *Delete* removes a row immediately; there is no confirmation and no undo. Deleting the last
  row leaves the ledger genuinely empty (header, footer and *Add* button only) until the user adds a
  row or a JSON import re-seeds one.
- **FR-24** Every field is edited in place and all totals update on every change.
- **FR-25** Amount inputs accept decimals (2 dp step); *months left* accepts integers. Unparseable input
  is treated as 0. Partially typed numbers (e.g. `"1."`) must not be clobbered while typing.
- **FR-26** Each ledger shows its row count and a footer total. Installments show two footers: sum of
  monthly amounts and sum of total remaining. Installment rows show their own total remaining.
- **FR-27** The validated tick exists on card expenses, installments and fixed costs, not on cash
  expenses. It never affects a calculation.

### 5.4 Summary, totals, charts, top 10 (F-08 – F-12)

All figures are derived on every change; nothing computed is stored. Formulas are in §7.

- **FR-30** *Remaining budget* is the single headline figure. When negative it switches to the warning
  colour and an **Over budget** tag; otherwise an **On track** tag.
- **FR-31** *Per day* = remaining budget ÷ days remaining, shown only while the cycle is active
  (`daysElapsed > 0` and `daysRemaining > 0`); otherwise `n/a`. Negative per-day uses the warning colour.
- **FR-32** Supporting figures: days remaining; card bill; installments (monthly); fixed costs; cash;
  projected savings (= the savings target as entered).
- **FR-33** **Cash expenses are shown but are not subtracted from the remaining budget.** This is
  intentional — the budget models card and fixed obligations against income.
- **FR-34** *Totals by category* lists every configured category (zero included) with the sum of **card
  expenses** in it. Cash expenses carry a category but are not included.
- **FR-35** *Totals by payment method / card* lists every configured card with the sum of card expenses
  **plus** installment monthly amounts on it.
- **FR-36** Two donut charts show the same two distributions. Slices are sorted largest first, zero
  slices are dropped, and **legacy values are included** as slices (the tables in FR-34/35 show only
  configured values). A zero total shows a "No data" ring. Each chart has a text legend with amounts.
- **FR-37** *Top 10 transactions* merges card expenses and installments (fixed and cash excluded), drops
  blank rows, sorts by amount descending, and shows rank, source (Card / Installment), description,
  category (card expenses only), card, validated, amount. Installments with months left show
  `"<n> mo left"`. Ties keep ledger order, card expenses before installments.

### 5.5 JSON export and import (F-13, F-14)

- **FR-40** *Export* writes the current cycle as pretty-printed JSON (2-space indent) to a file named
  `expense_export_<YYYY-MM-DD-HHmm>.json` using the local time of export. Format: §6.
- **FR-41** Export omits blank rows (see EX-12), so seeded placeholders never round-trip.
- **FR-42** *Import* reads a `.json` file and **replaces the entire current cycle** — dates, inputs,
  lists and all four ledgers. It does not merge. (The web app does not ask for confirmation.)
- **FR-43** Import is tolerant: see the reader rules EX-20 – EX-29. A file that is not valid JSON shows
  "Invalid JSON file." and leaves the current data untouched.
- **FR-44** After import, ids restart at 1 and any empty ledger gets one blank row.

### 5.6 Card statement CSV import (F-15)

Imports the *unbilled transactions* CSV exported by DBS/POSB internet banking into the card expenses
ledger. Full algorithm in §8.

- **FR-50** The user picks a CSV file. The app parses it and shows the card label, the statement date
  ("as at"), the file name and the line count.
- **FR-51** The user chooses the **card** (from card payment methods; pre-selected by matching a
  configured name inside the card label, e.g. label "DBS/POSB …" → "DBS") and one **category** for all
  imported rows (pre-selected to "Other" if configured, else the first category).
- **FR-52** A preview lists every line with a status: *Will import*, *Already imported*, *Outside
  cycle*, *Refund / payment*, *Skipped* (unreadable), with counts per status and the total of what will
  be imported.
- **FR-53** Only *Will import* lines are added, appended to the card expenses ledger as
  `{ description, amount, category, payment: card, validated: false, importKey }`. Nothing is written
  until the user confirms.
- **FR-54** If the ledger holds only its seeded blank row, that row is removed first so imports don't
  sit under an empty row. Rows the user has started typing are never removed.
- **FR-55** Lines outside the current cycle are listed but not imported. The preview explains that the
  user can switch cycle and import the same file again.
- **FR-56** Credit lines (refunds, card payments) are reported and skipped — no total models a
  negative expense.
- **FR-57** Re-importing an overlapping or identical file adds only lines not already present (matched
  by import key). Two genuinely identical charges in one file import as two rows.
- **FR-58** A file without a `Transaction Date` header is rejected with an explanatory message. Other
  banks' formats are not supported.

### 5.7 Cycle report (F-16)

- **FR-60** The report contains: cycle status and dates, the summary figures (remaining budget, per day,
  days remaining, income, savings target, four ledger totals), both distributions (as donuts with
  legends), the top 10, then every non-blank row of all four ledgers with their totals.
- **FR-61** It is generated at any time; before the end date it is labelled as a snapshot.
- **FR-62** Formats: **HTML** — one self-contained file `expense_report_<cycleStart>_to_<cycleEnd>.html`
  (`expense_report_undated` if dates are missing); **PDF** — the same document sent to the system print
  dialog ("Save as PDF").
- **FR-63** The report follows the theme active at generation time (dark stays dark, including on paper).
- **FR-64** All user text in the report is escaped; the document contains no script.
- **FR-65** The report is read-only output. It cannot be imported.

### 5.8 Theme, accessibility, shortcuts (F-17, F-18)

- **FR-70** Two themes, dark (default) and light. The choice persists across sessions.
- **FR-71** Icon-only controls carry accessible labels; charts carry an accessible description plus a
  text legend; native form controls are used.
- **FR-72** (Web) Alt + A adds a card expense row when focus is not in a text field.

### 5.9 Status line

- **FR-80** A footer states that data is in memory only, shows the total row count across ledgers, and
  reminds the user to export.

---

## 6. Exchange format (JSON) contract

This is the interoperability contract between the web app and any other client. **A client that reads
and writes files according to this section is compatible.**

### 6.1 Shape

```jsonc
{
  "cycleStart": "2026-12-15",          // string, YYYY-MM-DD
  "cycleEnd": "2027-01-15",            // string, YYYY-MM-DD
  "expectedIncome": 6000,              // number (0 when not set)
  "expectedSavings": 1500,             // number (0 when not set)
  "categories": ["Grocery", "Outside Food", "Transport", "Health", "Household", "Entertainment", "Other"],
  "cardPaymentMethods": ["HSBC", "CITI", "SC", "Trust", "DBS"],
  "cashPaymentMethods": ["Cash", "Paylah", "Bank Transfer"],
  "expenses": [
    { "description": "Weekly groceries", "amount": 120.5, "category": "Grocery",
      "payment": "HSBC", "validated": true },
    { "description": "NTUC FAIRPRICE SINGAPORE", "amount": 45.3, "category": "Other",
      "payment": "DBS", "validated": false, "importKey": "dbs1:b41f884bffc700fd" }
  ],
  "installments": [
    { "description": "Laptop 0% plan", "amount": 250, "remainingMonths": 6, "card": "HSBC", "validated": false }
  ],
  "fixedCosts": [
    { "description": "Rent", "amount": 2000, "validated": true }
  ],
  "cashExpenses": [
    { "description": "Hawker lunch", "amount": 80, "paymentMethod": "Paylah", "category": "Outside Food" }
  ]
}
```

### 6.2 Writer rules

- **EX-01** Write exactly the keys above, with these names. Never rename or repurpose a key. Key order
  as shown (the web app writes in this order; readers must not depend on it).
- **EX-02** Dates are plain `YYYY-MM-DD` calendar dates, never timestamps or ISO datetimes.
- **EX-03** `expectedIncome` / `expectedSavings` are JSON numbers; an empty input is written as `0`.
- **EX-04** Amounts are JSON numbers in the implicit currency, written as entered (no rounding, no
  currency symbol, no thousands separators). `remainingMonths` is an integer.
- **EX-05** `validated` is a boolean on `expenses`, `installments`, `fixedCosts`; absent on
  `cashExpenses`.
- **EX-06** `importKey` is written **only** on expense rows that have one. Rows without a key omit the
  property entirely (no `null`, no `""`).
- **EX-07** Row ids are not written.
- **EX-08** Configuration lists are written in display order.
- **EX-09** Pretty-print with a 2-space indent, UTF-8.
- **EX-10** Default filename: `expense_export_YYYY-MM-DD-HHmm.json` (local time). Other clients should
  keep this pattern so the files sort together and the analysis tooling (`.claude/skills/expense-insights`)
  recognises them.
- **EX-11** Row order is ledger order.
- **EX-12** Blank rows are dropped on export:
  - expense / fixed cost / cash expense: dropped when `description` is empty **and** `amount` is 0
  - installment: dropped when `description` is empty **and** `amount` is 0 **and** `remainingMonths` is 0

### 6.3 Reader rules

- **EX-20** Only JSON parse failure is an error. Everything else is coerced.
- **EX-21** Missing or empty `categories` / `cardPaymentMethods` / `cashPaymentMethods` → keep the
  lists the client currently has (on a fresh client, the defaults in §4.1).
- **EX-22** Missing `cycleStart` / `cycleEnd` → keep the current dates.
- **EX-23** `expectedIncome` / `expectedSavings`: missing, `null` or `0` → empty input.
- **EX-24** Missing ledger arrays → empty ledger.
- **EX-25** Per row: missing `amount` → 0; missing `remainingMonths` → 0; missing `validated` → false
  (any value is coerced to boolean); empty `category` / `payment` / `card` / `paymentMethod` → the first
  entry of the relevant (post-import) list; `importKey` kept only if non-empty.
- **EX-26** Row values not present in the lists are kept as legacy values (FR-11). They must never be
  rewritten or dropped on import.
- **EX-27** Unknown top-level or row keys are ignored. (Do not fail on them — a future version may add
  optional fields.)
- **EX-28** After reading, each empty ledger is seeded with one blank row (FR-44).
- **EX-29** **Recommended hardening for new clients** (the web app does not do these today, so files
  written by it never trigger them): treat a missing `description` as `""`; coerce numeric strings
  (`"12.50"`) to numbers and anything else non-numeric to 0; reject a file whose top level is not an
  object; treat a non-array ledger as empty. Never fail a whole import because of one bad row.

### 6.4 Value ranges a reader must accept

- Negative `amount` on card expenses (users type them for refunds and credits; the CSV import never
  produces them). They reduce the totals they belong to.
- `remainingMonths = 0` on an installment means open-ended / not tracked, **not** finished.
- An installment `amount` of 0 can mean the line was paused that cycle.
- Cycle dates that are not on the 15th, or of unusual length.
- Lists containing values with spaces, punctuation or non-ASCII characters.

### 6.5 Versioning

There is no `schemaVersion`. Rules for any future change, for every client:

1. New fields are optional, with a default applied on read.
2. Never rename or repurpose an existing key.
3. If an incompatible change is ever unavoidable, add `schemaVersion` and branch on it when reading,
   rather than silently reinterpreting older files.

---

## 7. Calculation reference and worked example

### 7.1 Formulas

```
cardTotal            = Σ expenses.amount
monthlyInstallments  = Σ installments.amount
installmentsLeft     = Σ (installments.amount × installments.remainingMonths)
fixedCosts           = Σ fixedCosts.amount
cashExpenses         = Σ cashExpenses.amount

remainingBudget      = expectedIncome − cardTotal − monthlyInstallments − fixedCosts − expectedSavings
remainingPerDay      = remainingBudget ÷ daysRemaining     (only if daysElapsed > 0 and daysRemaining > 0, else n/a)
projectedSavings     = expectedSavings

byCategory[c]        = Σ expenses.amount where category = c          (card expenses only)
byCard[k]            = Σ expenses.amount where payment = k
                     + Σ installments.amount where card = k
```

Money is displayed with exactly two decimals and locale grouping (e.g. `1,784.50`), no currency symbol.
Non-finite values display as `0.00`.

### 7.2 Worked example (use as a test fixture)

Inputs — cycle `2026-12-15` → `2027-01-15`, evaluated on `2026-12-18`; income `6000`; savings target
`1500`.

| Ledger | Rows |
|--------|------|
| Card expenses | Weekly groceries 120.50 · Grocery · HSBC — Dinner 45.00 · Outside Food · CITI — Vacuum 300.00 · Household · HSBC |
| Installments | Laptop 0% plan 250.00 × 6 months · HSBC |
| Fixed costs | Rent 2000.00 |
| Cash expenses | Hawker lunch 80.00 · Paylah · Outside Food |

Expected results:

| Figure | Value |
|--------|-------|
| totalDays / daysElapsed / daysRemaining | 32 / 4 / 28 |
| cardTotal | 465.50 |
| monthlyInstallments / installmentsLeft | 250.00 / 1,500.00 |
| fixedCosts | 2,000.00 |
| cashExpenses (not in remaining) | 80.00 |
| **remainingBudget** | **1,784.50** (On track) |
| remainingPerDay | 63.73 |
| byCategory | Grocery 120.50 · Outside Food 45.00 · Household 300.00 · others 0.00 |
| byCard | HSBC 670.50 · CITI 45.00 · SC / Trust / DBS 0.00 |
| Top 10 | 1. Vacuum 300.00 · 2. Laptop 0% plan 250.00 (6 mo left) · 3. Weekly groceries 120.50 · 4. Dinner 45.00 |

---

## 8. Card statement CSV import — algorithm reference

Reproduce this exactly, or files imported in one client will re-import as duplicates in another
(the `importKey` travels inside the JSON).

### 8.1 Parsing

1. Tokenise as RFC 4180 CSV: quoted cells, `""` as an escaped quote, CR/LF allowed inside quotes; a bare
   `\r` is ignored. Drop rows whose cells are all blank.
2. Find the header row: the first row whose first cell (trimmed, case-insensitive) is
   `transaction date`. If none → error (FR-58).
3. Columns are located by header name (trimmed, lower-case), falling back to fixed positions:
   `transaction date` (0), `transaction description` (2), `transaction status` (5), `debit amount` (6),
   `credit amount` (7).
4. From the preamble: **card label** = second cell of the first row whose first cell starts with
   `Card Transaction Details For`; **statement date** = second cell of the row starting with
   `Transactions as at`. Both may be empty.
5. For each row after the header:
   - description = cell trimmed, runs of whitespace collapsed to one space
   - debit / credit = cell with commas and spaces removed, parsed as a number, absolute value, 0 if
     empty or unparseable
   - skip the row entirely if date, description, debit and credit are all empty/zero (footers)
   - date: `"<d> <Mon> <yyyy>"` (month: first three letters, case-insensitive) → `yyyy-mm-dd`, built
     from the parts (never via timezone-aware date parsing). Day must be 1–31. Anything else → `""`.

### 8.2 Classification (in file order)

| Condition (checked in this order) | Status |
|-----------------------------------|--------|
| date is `""` | `invalid` — "Unreadable transaction date" |
| debit ≤ 0 and credit > 0 | `credit` — refund or card payment |
| debit ≤ 0 and credit = 0 | `invalid` — no debit amount |
| import key already on an existing expense row | `duplicate` |
| date < cycleStart or date > cycleEnd (string compare of `YYYY-MM-DD`) | `outside-cycle` |
| otherwise | `new` |

The occurrence number (below) is assigned to every charge line (debit > 0, valid date) **before** the
duplicate and cycle checks, so a line's key does not depend on the cycle or on where the export was cut.

### 8.3 Import key

```
cardId     = lower(trim(cardLabel if non-empty else chosenCardName))
base       = cardId | date | lower(trim(description)) | debit formatted with exactly 2 decimals
occurrence = 1 + number of earlier charge lines in this file with the same base
input      = base + "|#" + occurrence                       (fields joined with "|")
importKey  = "dbs1:" + fnv1a32(input, 0x811c9dc5) + fnv1a32(input, 0x7fffffff)
```

`fnv1a32(s, offset)`: `h = offset`; for each **UTF-16 code unit** `u` of `s`: `h = h XOR u`, then
`h = (h × 0x01000193) mod 2³²`. Output as 8 lower-case hex digits, zero-padded. (Iterate UTF-16 code
units, not bytes or Unicode scalars, to match the JavaScript implementation for non-ASCII text.)

Deliberately excluded: posting date and transaction status (a charge moving Pending → Settled keeps
its key). Consequence: a charge whose amount changes on settlement imports again as a new row.

### 8.4 Test vectors

Produced by the repository's own `parseCardCsv` + `buildImportPlan`, cycle `2026-12-15` → `2027-01-15`,
chosen card `DBS`, no existing keys:

```csv
Card Transaction Details For:,Example Card 0000-XXXX-XXXX-0000
Transactions as at:,18 Dec 2026

Transaction Date,Posting Date,Transaction Description,Foreign Currency Type,Transaction Amount(Foreign),Transaction Status,Debit Amount,Credit Amount
16 Dec 2026,,NTUC FAIRPRICE   SINGAPORE,,,Pending,45.30,
16 Dec 2026,,NTUC FAIRPRICE SINGAPORE,,,Settled,45.30,
17 Dec 2026,,REFUND SHOPEE,,,Settled,,12.00
10 Dec 2026,,GRAB RIDES,,,Settled,18.20,
```

| Line | Status | importKey |
|------|--------|-----------|
| 2026-12-16 NTUC FAIRPRICE SINGAPORE 45.30 | new | `dbs1:b41f884bffc700fd` (occurrence 1) |
| 2026-12-16 NTUC FAIRPRICE SINGAPORE 45.30 | new | `dbs1:b51f89defcc6fc44` (occurrence 2) |
| 2026-12-17 REFUND SHOPEE (credit 12.00) | credit | — |
| 2026-12-10 GRAB RIDES 18.20 | outside-cycle | `dbs1:7b3a8c7a5d77ce48` |

Counts: new 2, duplicate 0, outside-cycle 1, credit 1, invalid 0. Total to import: 90.60.
Re-running with the two `new` keys as existing keys must turn both into `duplicate`.

---

## 9. Behaviours to preserve, and quirks to know about

**Preserve (these are deliberate):**

1. Cash expenses are excluded from the remaining budget (FR-33).
2. Removing a configuration value never rewrites rows (FR-11).
3. JSON import replaces, CSV import appends (FR-42, FR-53).
4. `importKey` survives export → import, and is dropped on duplicate-last (FR-22).
5. The `dbs1:` key recipe is frozen. Changing any input to the hash makes every previously imported
   row unrecognisable; a change requires a new prefix (`dbs2:`) and an explicit migration decision.
6. Dates are calendar dates, never shifted by timezone.

**Quirks in the current web app (match, fix or document — decide per client):**

- **Day-boundary drift in day counting.** The web app parses `cycleStart`/`cycleEnd` for day counting
  as UTC midnight, so in UTC+8 (Singapore) a "day" rolls over at 08:00 local time rather than midnight
  (e.g. at 07:00 on the start date, days elapsed is still 0). FR-04 describes the intended calendar
  behaviour; a new client should implement FR-04 and accept that it can disagree with the web app by
  one day before 08:00.
- **Numeric strings.** The web app does not coerce `"12.50"` strings in imported JSON to numbers. Its
  own exports never contain them; a hardened reader should coerce (EX-29).
- **Amount inputs** are marked minimum 0 in the web UI, but negative values can still be typed and do
  appear in real files (§6.4).
- **Legacy values in charts but not tables** (FR-34 – FR-36): totals tables show only configured values;
  charts include legacy ones.

---

## 10. Known limitations

From [`AGENTS.md` §14](../AGENTS.md), restated in product terms:

- No persistence between sessions — export to keep work.
- No undo; delete is immediate.
- No sorting, filtering or search in ledgers.
- No row dates, so no per-day analysis inside a cycle.
- One implicit currency.
- Installments do not auto-decrement `remainingMonths` when the cycle moves.
- CSV import understands the DBS/POSB unbilled export only.
- A charge whose amount changes between Pending and Settled imports twice.
- Deleting an imported row and re-importing the same statement brings it back.
- PDF depends on the system print dialog.

---

## 11. Web-only concerns

These exist to serve the hosted website and carry no product behaviour another client needs to copy:

- Google sign-in via Auth0 and the edge cookie check (F-20) — a gate on the site, not a data layer.
- Routes `/login`, `/callback`, `/docs`; SPA fallback; canonical-link headers; SEO metadata.
- Keyboard shortcut Alt + A and "↓ bottom" anchor links on long tables.

---

## 12. Visual language

The web app uses the **factory-ui** system (`theme/`). A client that wants to feel like the same
product should keep the accent *meanings*, even if it uses native components:

| Accent | Dark | Light | Means | Used for |
|--------|------|-------|-------|----------|
| Amber (*human*) | `#fbbf24` | `#a16207` | Something the user decides | Income, savings target, cycle dates, config lists, validated tick |
| Teal (*machine*) | `#2dd4bf` | `#0d7d70` | Something the app derives | Every total, remaining budget, charts, primary buttons |
| Blue (*thought*) | `#7ba7f5` | `#3560c0` | An aside | Notes, installment tags, refund lines in import preview |
| Coral (*signal*) | `#ef6f52` | `#c2411f` | A marker or warning | Section markers, over budget, legacy values, delete hover |

Other rules: dark-first navy background (`#070d18`), one "loud" figure per screen (the remaining
budget), a 3 px accent bar on the left edge of panels as the main structural device, small radii
(3–6 px), monospace upper-case labels with wide tracking, and figures in tabular numerals. Typefaces:
Sora (display), Inter (body), JetBrains Mono (labels), Instrument Serif (one emphasised phrase).

---

## 13. Compatibility acceptance checklist

A client is compatible with the web app when all of these pass:

- [ ] A file exported by the web app imports with every row, value, list and date intact, including
      legacy values and `importKey`s.
- [ ] A file exported by the client imports into the web app with every row, value, list and date
      intact.
- [ ] Round trip web → client → web produces a JSON document equal to the original (ignoring key order
      and number formatting such as `250` vs `250.0`).
- [ ] Blank rows are not exported (EX-12); seeded blank rows appear after import (EX-28).
- [ ] The worked example in §7.2 produces the listed figures.
- [ ] The CSV test vectors in §8.4 produce the listed statuses and keys.
- [ ] A CSV imported in the client and then re-imported in the web app (via a JSON round trip) adds
      nothing, and vice versa.
- [ ] Files with missing keys, empty lists, unknown keys, negative amounts and non-15th dates import
      without error (§6.3, §6.4).
- [ ] An invalid JSON file is rejected without losing the current data.
