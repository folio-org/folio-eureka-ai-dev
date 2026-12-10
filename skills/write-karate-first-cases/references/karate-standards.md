# Karate standards for folio-integration-tests

Every rule has a **scope**: `U` applies to all teams (Karate Coding Standards, or a property of Karate and the shared runners); `T:<team>` comes from one team's rules files and applies only in that team's projects. A `T` rule is a good default elsewhere, never a reason to fail a feature of another team.

## Sources and precedence

| # | Source | Why this rank |
|---|---|---|
| 1 | The owning team's rules files: `<project>/ai/*.md` (today only `acquisitions/ai/`: `ACQ_ORDERS_SYSTEM_PROMPT.md`, `ACQ_CROSS_MODULES_SYSTEM_PROMPT.md`, `prompt/PROMPT_TEMPLATES.md`) | Written by the team for AI-generated tests, maintained in the repo next to the tests, most recent (last change Nov 2026) |
| 2 | FOLIJET wiki *Karate Coding Standards & Best Practices* (https://folio-org.atlassian.net/wiki/spaces/FOLIJET/pages/114098928) | The shared baseline all teams refer to; last updated June 2024, so specific points are superseded by rank 1 |
| 3 | What the repository does now: the 2 best exemplar features of the target folder (`karate-context.py exemplars`) and the registration style (`karate-context.py profile`) | Shows conventions nobody wrote down (login, headers, folder layout) |
| 4 | Reference refactorings: FAT-13426 (PRs #1359, #1482), FAT-20199 (PRs #2259, #2465), runner structure PR #2426 | Before/after examples of rank 2 applied at scale (acquisitions) |
| 5 | This file and `lessons.md` | Digest; when it disagrees with 1–3, they win and this file is corrected |

Known differences between rank 1 and rank 2:
- Step markers: the wiki asks for numbered `* print 'N. …'`; the acquisitions rules forbid them and use `# N. …` comments. Use the team's choice; for teams without rules files, `# N.` comments are the skill's default because they map 1:1 to TestRail steps.
- Runners: the wiki shows one `@Test` per feature; acquisitions moved to a `FEATURES` array (PR #2426). Follow the project's current style.

## Rules

| Area | Rule | Scope |
|---|---|---|
| Scenario design | One scenario = one complete workflow (prepare, trigger, verify). Never split dependent steps into separate scenarios; that pattern needs `@parallel=false` | U |
| Scenario design | A scenario passes alone, in any order, and twice in a row on the same tenant | U |
| Scenario design | Do not add `@parallel=false` to a new feature (wiki: avoid; acquisitions rules forbid it). If a team serialises on purpose because of tenant-wide state, the PR says why | U (error only where team rules forbid it) |
| Scenario design | Keep features focused; split by business rule instead of growing one file | U |
| Scenario design | Before creating a feature, look for one that already sets up the same workflow and add the scenario there (#2370 added C503053 next to C449361 and renamed the file to the shared workflow) | T:acquisitions |
| Test data | IDs with `call uuid` inside the scenario; no `callonce uuidN` or Background IDs for data scenarios change (#2465 turned 11 `callonce uuidN` and nine chained scenarios into one scenario). `callonce` only for read-only values every scenario shares (`login`, `variables`, `getCurrentYear`) | U |
| Test data | Codes and names that must be unique (fiscal year series, fund codes) built from `call random_string`, not literals (PR #2465) | U |
| Test data | Do not change shared global records (global fund, budget, tenant settings) in a parallel scenario; create own records | U |
| Test data | Large JSON bodies in `samples/` files loaded with `read()` | U |
| Test data | Global variables only in the project's variables/global features; prefer local `def` | U |
| Reusables | Use an existing reusable before writing a request; check `karate-context.py reusables`. Read a record one way: the project's getter where one exists (`getOrderLine` returns `poLine`), else an inline Given/When/Then GET | U |
| Reusables | Load them the way the project does: by `karate-config.js` key where it is there, else as neighbouring features do | U |
| Reusables | Do not `read()` a reusable that `karate-config.js` already loads (FAT-20199) | U |
| Reusables | Missing parameter: add it to the reusable as optional (`karate.get('x', default)`) and document it in `# parameters:`; never copy the request into the feature. If the shared reusable is read-only (private repository built on `folio-integration-tests`), write a local one and report the gap to its owners | U |
| Reusables | New reusable: `@ignore`; `Feature:` and `Scenario:` the same verb-noun name, like the existing reusables (`Create invoice line`); header `# parameters: a, b?` (`?` = optional), `# returns: x` when the caller reads a variable it defines (`get-order-line.feature`: `# returns: poLine`), at most one more comment line; body = sample JSON `read()`, `karate.get('x', default)` lines, `set` lines, one request; usually 10–50 lines (skeleton in `karate-feature-conventions.md`); registered next to related keys | U |
| Reusables | `* def v = call …` when the result is unused; a bare `call` shares scope: the callee's variables and `configure` settings overwrite the scenario's and reach later reusables' optional parameters; no prefix for `call login` / `callonce variables` whose output is used | U |
| Reusables | Quote embedded expressions in call arguments: `{ id: '#(fundId)' }` | U |
| Reusables | No argument checks in a reusable: a wrong argument fails on the HTTP status (`create-invoice-line.feature` takes 13 parameters and checks none). Only a guard that prevents a false pass is kept (`lessons.md` L12) | T:acquisitions |
| Reusables | A variant is a parameter of the original when only a value differs (`unopenOrderDeleteHoldings` became `unopenOrder { deleteHoldings: true }`, #2259), a new small reusable when the request differs (`create-order-from-json`, 12 lines, #2170); no reusable that branches into different requests | T:acquisitions |
| Reusables | A request used once stays inline as Given/When/Then, like opening an order that must fail: GET, `set order.workflowStatus = 'Open'`, PUT, `Then status 422` (#2370) | T:acquisitions |
| Reusables | JS only to generate data or for a real loop (#2170 builds 450 orders in a `function()` run with `* eval`); requests never in JS (`karate.http`): they live in reusable features | T:acquisitions |
| Reusables | A reusable that tolerates an error (a lost race, an existing record) accepts only that exact status and message and fails on any other | U |
| Data preparation | Several similar records: a Karate `table` or a JSON array passed to one reusable call (`* call createOrderLine polineRows1`, `* def v = call openOrder openOrderParameters`), not `Scenario Outline` or a `karate.forEach` loop. Repeated reads over several records work the same way: `* def before = call getOrderLine lines` (`lines` = `[{ poLineId: '#(id1)' }, …]`, results keep that order), the same call after the step, then one `match` of `after[*].poLine.<field>` against the values in `before` instead of a copied block per record | U |
| Waiting | `retry until` only after a request that triggers async processing; otherwise `match` (`lessons.md` L11). `call pause` only when there is no state to poll: `* call pause 1000` under a one-line `# N. Wait for a potential order status update`, as short as the processing allows (#2468 cut 65 s to 31 s) | U |
| Waiting | All conditions of a wait inside the `retry until` expression; assert other fields in a separate request block | T:acquisitions |
| Waiting | Absence of an async effect ("user X gets nothing") is asserted only after a witness proves the trigger was processed: preferably a positive effect of the same event written in the same transaction (e.g. another recipient's row); otherwise a later event on the same topic for the same entity (same Kafka key), which proves completion, not success, and only if the producer publishes in commit order (an outbox read without ORDER BY does not) — so also re-read the final state after a later wait. Effects on other topics and asynchronously consumed preconditions give no ordering. Then assert the full expected set once; an empty result right after the trigger proves nothing | U |
| Waiting | A wait for an effect that a regression would drop returns what it found after its limit, so the caller's `match` shows the gap: an exhausted `retry until` fails with "too many retry attempts" and no diff. Wrap it in a getter reusable whose condition counts attempts (`* def attempts = { made: 0 }`, `* def done = function(r) { attempts.made++; return r.totalRecords >= expected \|\| attempts.made >= 20 }`, `* configure retry = { count: 21, interval: 500 }`, `And retry until done(response)`) | U |
| Waiting | A reusable that waits longer than an access token lives (minutes) logs in itself before polling (`* def admin = call login testAdmin`): with the `Background` token the wait ends in 401 instead of the diff | U |
| Assertions | Where the module returns tenant-wide results (fan-out to all subscribers, reports, aggregates), filter every wait and assertion by the scenario's own record ids: parallel features share the tenant | U |
| Assertions | Assert business fields with exact or captured values, not only status codes | U |
| Assertions | An expected value read back from the system under test (the stored record's number at assert time) cannot catch a wrong stored value: both sides agree. After a step that changes an identifier or value, assert the new value built from the inputs (`match $.poLineNumber == poNumber + '-1'`) | U |
| Assertions | Read back after a save on the fields the request sent: map the stored objects to those fields, then `match`; server-generated ids and metadata differ (a PUT may recreate nested records) | U |
| Assertions | Let a failing `match` say who and what: map actual objects to the case's terms (record names, not ids) and put the subject on both sides (`match { user: 'User A', got: actual } == { user: 'User A', got: expected }`); Karate's diff then reads like the case, with no hand-written failure text | U |
| Assertions | Collections have no guaranteed order: `[*]` with `contains`, `contains any`, `contains only`. Pin each record or event by its id, not a union over all of them: a union passes when one item carries another's value | U |
| Assertions | Objects may gain fields: `match obj contains { … }` unless the exact shape is the contract | U |
| Assertions | Negative cases: exact status, error code and a follow-up GET proving nothing changed | U |
| Assertions | One plain `And match $.encumbered == 10.00` per field right after the request (`$`, not `response`); a JS check function only when the same check repeats in more than one place (#2443; it replaces the older "JavaScript functions for complex logic" lines still in the files). #2370 replaced three `validateBudget…(response)` functions with such lines | T:acquisitions |
| Assertions | No validators built on `karate.match()` and `karate.fail()`; assert with `match` steps (`lessons.md` L10) | U |
| Structure | `* print karate.info.scenarioName` first in `Background` | U |
| Structure | `# N.` comments mapped to TestRail steps; no `* print 'N. …'` | T:acquisitions (skill default elsewhere) |
| Structure | Header `# For <JIRA-KEY>, <TestRail case URLs>`; one `@C<id>` per scenario, then `@Positive` / `@Negative` | Skill (traceability) |
| Structure | Comments are one short line: the step's action or the non-obvious why (a calculation that explains a value: `remaining allowed encumbrance = (100+10)*1.1 - (10+15+20) = 76, so $75 fits`, #2370); no banners (#2259 removed `# ===== get order to open =====`), no paragraphs | T:acquisitions |
| Structure | A comment that explains why a check expects what it does stands before the check (its table or `match`), not after it | Skill |
| Users | `headersUser` for the module under test, `headersAdmin` for setup in other modules; never end a scenario with `configure headers` | T:acquisitions |
| Users | Users and headers exactly as the folder's features use them; no per-case users, except when behaviour is gated by capability sets (`lessons.md` L9) | U |
| Naming | kebab-case feature files, ≤ 80 characters with `.feature` (longer names break Karate reports) | T:acquisitions (warning elsewhere) |
| Naming | Feature and scenario names and `# N.` step markers in Title Case; every other comment is a normal sentence in sentence case. A `Feature:` name must end with a word, not a quote: GitHub's Gherkin grammar matches `Feature:(.*)`, so a trailing `"` opens a string that swallows the file and turns off its highlighting (`receive notifications in "My notifications" tab`, not `receive "My notifications"`) | T:acquisitions |
| Registration | Register the way the project does (see below); a feature runs from exactly one runner or root feature | U |

## Registration styles

`karate-context.py profile <project>` shows the style. Never introduce a second style in a project.

| Style | Example projects | How a feature is registered |
|---|---|---|
| `FEATURES` array (PR #2426) | acquisitions, data-import | Append the name to the array of one runner; no new `@Test` methods, enums or runner classes |
| One `@Test` per feature | mod-calendar, mod-users | Add a `@Test` method calling `runFeatureTest("<name>")`, shaped like its neighbours |
| Root feature | mod-circulation | Add `* call read('…/<name>.feature')` to the root feature (`root.feature`, `root-extended.feature`) the runner executes |
| `@Test` per feature with `feature("classpath:…").run()` | data-import (`DataImportExtendedApiTest`, `DataImportCriticalPathApiTest`) | Add a `@Test` method running the feature by path, like its neighbours |
| `enum Feature` + `@Test` per feature (before PR #2426) | older acquisitions runners | Add an enum entry and a `@Test` method; do not convert the class to the array style in a test PR |
| Array + root feature | acquisitions | Both: array entry and a `Scenario` calling the feature at the end of the module root feature |

Where the project has per-group runners (Critical Path, Extended), the TestRail Test Group decides the runner. Append only; never reorder.

## Is it already covered?

Tests are rewritten, merged and renamed over time (acquisitions: FAT-13426 / FAT-20199), so a rule can live in a feature whose name does not mention it. Search by behaviour:

1. `karate-context.py coverage <projects> --endpoint "<METHOD> <path>" --field <field> --code <error-code> --reusable <key>` over every project the story touches. Reusable calls are expanded, so a scenario that opens an order through `openOrder` counts as a PUT on `orders/composite-orders`.
2. Open each hit and compare precondition, trigger and asserted outcome. Same three: covered. Same workflow, missing assertion or variant: extend.
3. Check TestRail for cases with the same `refs` or outcome (write-testrail-cases, step 4b).
