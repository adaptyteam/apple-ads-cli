---
title: Autopilot tuning
intent: user wants to change how the autopilot treats a keyword or a campaign, or to stop it
kind: procedural
risk: writes-money
requires: { cli: ">=0.34.0", subscription: true }
uses: [asa keyword-autopilot list, asa keyword-autopilot get, asa keyword-autopilot status, asa keyword-autopilot update, asa keyword-autopilot enroll, asa keyword-autopilot unenroll, asa keyword-autopilot bulk-enroll, asa keyword-autopilot bulk-status, asa budget-autopilot status, asa budget-autopilot fronts, asa budget-autopilot update, asa budget-autopilot exclude, asa budget-autopilot include, asa budget-autopilot set-target, asa budget-autopilot reset-target, asa keywords list, asa keywords update, asa campaigns list, asa budget-autopilot candidates]
time: ~15 min
---

# Autopilot tuning

Make one deliberate change to how Adapty's autopilot treats a keyword or a campaign, change the
budget target, or stop it. Every intervention here is small, but none can be undone: there is no
delete and no undo, and the way back restores less than the user may expect. For Apple Ads terms see
`../apple-ads-basics.md`.

## Apply when

- A review (`autopilot-review.md`) produced a finding and the user wants to act on it.
- The user wants a different target or cap on an enrolled keyword, a different budget target, a
  keyword or campaign taken off, or the budget part to stop writing or be turned off.

## Do not apply when

- First enrollment or first turn-on → `keyword-autopilot-launch.md`, `budget-autopilot-launch.md`.
- Spend must stop now → `runaway-spend.md`, then come back.
- The user only asks what happened → `autopilot-review.md`.
- The user wants a one-off bid change on a keyword that is not enrolled → `bid-optimization.md`.

## Required inputs

- the exact keyword or campaign, and what the user wants to be different;
- for a new target or cap: the user's own numbers and their currency (the account currency; nothing is
  converted). For the budget target, the options of "Choosing the target" in `autopilot-readiness.md`
  apply (`asa budget-autopilot candidates`, once), tied to the current cost per paying user; the user
  picks one or gives any number of their own, and their own number is always accepted. A ROAS the user
  names is turned into a cost per paying user and warned about as in that section. A keyword cap is
  only the user's number. Propose no margin, bid or budget;
- the user's explicit decision for any intervention that restarts the test.

## Decision table

Read the current state first (`keyword-autopilot list` or `get`, `budget-autopilot status` or
`fronts`). One row is one intervention; every write in it gets its own confirmation.

| Situation | Smallest correct intervention | Side effects | Way back |
|---|---|---|---|
| Wrong target for the keywords of an app and country | `set-target` with the user's number and `--currency` as `candidates` shows it: one target per app and country, for keywords and budgets | Every enrolled keyword of that app and country, in that currency, moves its target in effect toward it from its next check, by at most 15 % per check (a gap within 15 % is closed at once); its cap in effect scales by the same ratio. No re-enrollment, no test restart, also in Preview. Budgets take it from the next weekly review; a change of 15 % or more makes that pair skip one review | `set-target` again, or `reset-target` |
| Return to the estimated target | `reset-target` for the app and country | Drops the client's target: keywords walk back to the target each was enrolled with, from their next check, at most 15 % per check; budgets go to the estimated target from the next weekly review (the same 15 % rule if the two are that far apart) | `set-target` again |
| Wrong cap on an enrolled keyword, or a target for one keyword only, while the app and country has no client target | Unenroll, then enroll again with the user's numbers | Restarts the test: `ramp`, evidence and counters reset; a `working` keyword loses its confirmed state. The bid stays where it is. While a client target exists for the app and country, the enrollment target there is not used, so this changes only the cap | Enroll again; restarts again, earlier evidence is not reused |
| Keyword the autopilot paused, user wants it back | Three steps, each its own confirmation, in order: unenroll; resume in Apple Ads (an ordinary write); enroll again | Restarts the test; spend runs again from the Apple bid. Resuming while still enrolled leaves it `paused` and unmanaged; enrolling while still paused in Apple Ads leaves it `awaiting_activation` | Pause by hand; unenroll if enrolled |
| Keyword the user paused by hand (`external_pause`) | None if it should stay stopped. To manage it again: the same three steps | Resuming alone changes nothing in the autopilot | As above |
| Keyword frozen for review (`human_review`) | Check in Apple Ads that it exists, is active and has a valid bid; then unenroll, enroll | Restarts the test | Unenroll |
| Keyword should leave the autopilot | Unenroll | No Apple Ads call: bid and status stay; a paused keyword stays paused; history stays, row stays with `enabled: false`; repeating is harmless | Enroll again; restarts the test |
| Campaign should leave the budget autopilot | Exclude it | Budget stays; applied changes are not reverted; open unsent changes are cancelled; the spend guard skips it | Include it; the next weekly run decides |
| Campaign excluded after an outside change | Leave it excluded, or include it | Nothing was reverted. Including does not manage it at once | Exclude again |
| Budget autopilot should stop writing for one app, or for all | `update --mode dry_run` with `--adam-id`, or `--all-apps` only if the user asked for all apps | Stops further writes for those apps and releases their campaign locks; restores nothing. Other apps keep their mode | Live gate in `budget-autopilot-launch.md` |
| Budget autopilot should be off | Disable it; if any app was Live and should not return to Live, first set those apps to dry run | Same; restores nothing. Disabling keeps every app's mode: a later enable puts the apps stored as Live back to Live | Turn-on in `budget-autopilot-launch.md` |

The keywords move toward a new target by themselves, at most 15 % per check, so a large move is already gradual for them. The budget side is different: a change of 15 % or more makes the pair skip
one weekly review. When the user wants a much larger move, propose steps, each at most 15 % and two to
four weeks apart, and say the reason; if the user insists on one big move, make it and say that
the pair skips one review. Warn about the gap to the current cost per paying user as in "Choosing the
target".

Without a client target a keyword keeps its enrollment target. A cap-only change, or a different target
for one keyword only where the app and country has no client target, still means unenrolling and
enrolling again, because the CLI has no command to change them in place. Say plainly that this
restarts the test.

A keyword whose `economics_source` (in `get` and `list`) is `app_average` or `client` started from
numbers that are not its country's own, and its stored cap does not correct itself. When such a
keyword is reviewed, show the source and the cap, and offer the user a choice: keep it, or unenroll it
and enroll it again with a cap of their own (and, when they know them, the install-to-trial and
trial-to-paid shares for the country), which restarts the test. Ask for the numbers; never estimate
them. `null` means the keyword was enrolled before this field existed: nothing to offer on that
account.

## What each write does and when

- A keyword write acts on one keyword per call (`enroll`, `unenroll`), or on a whole ad group, a
  campaign or a list of keywords with `bulk-enroll` (read with `bulk-status`; it has no cancel). The
  keyword part acts at its next scheduled run (several times a day, plus one daily run). Enrolling
  makes no Apple Ads call and sets no starting bid; it continues from the Apple bid at that moment.
- The company limit is 50000 connected keywords by default. State the limit and the free places before
  `bulk-enroll`: when not everything fits, the places go to the keywords with the highest 28-day
  spend, and a keyword taken off still takes a place when enrolled again. Raising the limit is done on
  the Adapty side, per company, and there is no command for it; the client asks support for this and
  nothing else.
- `set-target` and `reset-target` are writes of one app and country each, for keywords and budgets alike:
  keywords move their target from their next check, budgets from the next weekly review, and nothing
  is written to Apple Ads at once.
- A bid above the cap is not cut at enrollment. It can be cut later while the keyword is tested, if
  taps cost more than the cap. The cap limits raises only while the keyword ramps and is tested; a
  `working` or `provisional` keyword may be bid above it.
- Read the mode of the keyword's app first (`apps` in `asa keyword-autopilot status`). In Preview an
  enroll moves no real bid and a pause is only logged; in Live it can. The mode is per app and
  separate from the budget one: `keyword-autopilot update --mode dry_run` or `live` takes `--adam-id`
  (one app) or `--all-apps` (only when the user asked for all apps); `--mode` alone is refused.
  `--enable` / `--disable` turn the company part on or off, keep every app's mode and cannot be
  combined with `--mode`. One write, its own confirmation, read `apps` back. `--mode dry_run` stops
  further writes and restores nothing; Live follows the gate in `keyword-autopilot-launch.md`.
- `include` answers success even when nothing was excluded: read `fronts` first.
- Budget `update` sets two things, on or off (company) and the mode (per app). `--mode` needs
  `--adam-id` or `--all-apps` and keeps on or off, so on a company that is off it changes only the
  stored mode of the app. An app's `mode` in `apps` is the effective one and reads `dry_run` for any
  company that is off or while `live_available` is false: a stored Live is not visible then. Read
  `status` back after every `update` and check `enabled` and the `apps` you changed.
- Turning the budget autopilot off, or an app to Preview: its open changes that are not yet being sent
  are not sent. Switching an app to Preview restores nothing; bids and budgets the autopilot changed
  stay. Exclusions stay stored. Turning budgets off does not stop the keyword autopilot, and the other
  way round.

## What is lost and what is never restored

- Test progress: enrolling again starts from `ramp`. A keyword that was `working` has to prove itself
  again, and its bid is not set to anything.
- Budgets the autopilot already changed stay where they are, in every way back above.
- Campaigns or keywords the autopilot paused stay paused. The autopilot never resumes anything, and
  turning it off does not either. Resuming is a separate manual action.
- Bids the autopilot changed stay where they are after an unenroll.

## Managed objects and ordinary commands

Before any ordinary write on an enrolled keyword or a managed campaign, read `keyword-autopilot list` or
`budget-autopilot fronts`. Effects:

- A manual bid change is noticed at the next daily run and adopted as the starting point. For
  `working` and `provisional` keywords the autopilot then waits before moving the bid again; a keyword
  in `ramp` or `learning` keeps raising from the new bid, so a manual cut there can be undone. It does
  not put the old bid back. Bid changes by hand alternating with its cuts make either unreadable.
- A manual pause takes the keyword out of the autopilot (`external_pause`); resuming later does nothing.
- A manual resume of a keyword the autopilot paused leaves it `paused` and unmanaged, so nobody watches
  its spend.
- A manual budget or status change of a managed campaign while Live excludes it
  (`excluded.reason: external_change`); nothing is reverted. In Preview changes are not tracked.
  The exception: resuming a campaign the spend guard paused does not exclude it, and the same pause
  can come back.

The rule: if the user wants manual control of an enrolled keyword or a managed campaign, do the
autopilot intervention first (unenroll or exclude) as its own confirmation, and only then the manual
change as a separate one. If the user wants to keep it managed, make no manual change.

## Proposal

One row per entity, one write per confirmation (a multi-step intervention is shown whole, each step
confirmed on its own):

- keyword text and id, or campaign name and id; the autopilot's `status`, `enabled`, `paused_code` or
  the front's state;
- current target, cap, Apple bid (as last synced) and `apple_status`, or current budget; each amount
  with its currency;
- the proposed state and the reason, with evidence from the review;
- the expected effect and the risk, including what restarts or stops;
- the way back and what it does not restore;
- `requires_confirmation: true`.

Never combine an autopilot change with a manual bid or budget change in one confirmation.

## Execute and verify

1. Get an explicit yes for exactly this entity and this change. `--yes` only on a command you run
   yourself; if the user runs it, leave `--yes` out so they read the printed request.
2. A fresh idempotency key for each distinct write, and one write per confirmation. Re-enrolling is
   unenroll then enroll, bringing back a paused keyword is unenroll, resume (`keywords update`), enroll:
   each step has its own confirmation and key, and the next starts only after the previous read back.
   After the resume, read `apple_status` in `keyword-autopilot list` (a synced copy, it can lag) and
   enroll only when it shows the keyword active; otherwise the new enrollment waits as
   `awaiting_activation`, and it can stay there.
3. Use the right id: `enroll` takes the targeting keyword id from `asa keywords list`; `get`, `unenroll`
   and the feeds take the autopilot keyword id from `keyword-autopilot list`; `exclude` and `include`
   take the campaign id from `asa campaigns list`.
4. Read back and compare. After `set-target` or `reset-target`: `client_target_cpp` in `candidates`
   (once; it is slow), in the account currency, or `null` after a reset; the budget stays as it is
   until the next weekly review. After `set-target`, `keyword-autopilot list` shows
   `final_target_cpp` and `target_source: client` for the keywords of that app and country; `target_cpp`
   in effect reaches it within a few checks. After `reset-target`, `target_source` is `enrollment`. After `bulk-enroll`: the counts and skip reasons of `bulk-status`.
   After unenroll: `enabled: false`, `disabled_reason: unenrolled`. After enroll:
   `ramp`, the target and cap in the account currency, and an unchanged Apple bid (or
   `awaiting_activation` if the keyword is not active in an enabled campaign). After exclude: the
   front's `excluded` field. After include the CLI returns only an acknowledgement, and absence from
   `fronts` is expected until the next weekly run. After `update`: `enabled` and the `apps` modes in `status`.
5. Report partial or failed writes by entity. Never rerun an ambiguous write with a new key.

## Output

The proposal before the write; after it, the read-back per entity: what changed, what did not, and
`next_run_at` for budgets. No performance promises.

## Example

```text
Keyword "scanner app" (KW-1), `paused` with `no_auction`, Apple bid as last synced 0.85 USD, cap 0.85
USD, target <your target> USD. Step 1 of 3, unenroll: no Apple Ads call, bid and pause stay. Steps 2
and 3, each confirmed separately: resume in Apple Ads, then enroll with cap <your number> USD. Without
step 2 the new enrollment waits as `awaiting_activation`. Effect: the test restarts from `ramp`; the
bid is not changed at enrollment. Risk: spend can rise toward the new cap. Way back: unenroll; nothing
restores the old test. requires_confirmation: true.
```

## Failure modes

- Unenrolling and enrolling repeatedly to "reset" a keyword.
- Enrolling while the keyword is still enrolled: the server answers 409; unenroll first.
- Resuming an autopilot-paused keyword and leaving it unenrolled, running unwatched.
- Including a campaign without saying that the next weekly run decides, from its current budget.
- Excluding to "undo" a budget change: exclude restores nothing.
- The wrong id type for `enroll` or `unenroll`; a number in another currency than the account's.
- A budget target moved by 15 % or more without saying the pair skips a review; promising a target
  change will move budgets at once; unenrolling and enrolling to change a keyword target where a client
  target exists, or `set-target` described as budget-only.
- `bulk-enroll` without naming the company limit and the free places.

## Related playbooks

- Find what to change → `autopilot-review.md`.
- First enrollment → `keyword-autopilot-launch.md`; first turn-on or Live → `budget-autopilot-launch.md`.
- Spend that must stop now → `runaway-spend.md`.
- A bid change on a keyword outside the autopilot → `bid-optimization.md`.
