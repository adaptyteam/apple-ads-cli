---
title: Weekly budget advisor pass
intent: user wants to go through the budget advisor's recommendations for a company, decide each one, and see how earlier decisions did
kind: procedural
risk: writes-money
requires: { cli: ">=0.47.0", subscription: true }
uses: [asa whoami, asa budget-advisor summary, asa budget-advisor list, asa budget-advisor get, asa budget-advisor apply, asa budget-advisor dismiss, asa budget-advisor journal]
time: ~20 min per company
---

# Weekly budget advisor pass

Go through one company's budget advisor recommendations once a week: read the screen, decide each
recommendation with the user, apply or dismiss it, and report how last week's decisions did. The advisor
judges the campaigns once a day and changes nothing on its own; every budget that moves here moves on one
apply the user confirmed. Command syntax: `../asa-management.md`, `## Budget advisor`.

## Apply when

- The user asks what the budget advisor recommends, which campaigns should get more or less budget, or to
  go through the recommendations.
- The user asks how an applied or dismissed recommendation did (day 3, day 7).
- An operator who runs several client accounts does the weekly round of those accounts.

## Do not apply when

- The user wants budgets moved every week without deciding each one → the budget autopilot,
  `autopilot-readiness.md` then `budget-autopilot-launch.md`. The autopilot moves budgets by itself; the
  advisor only advises. Never offer one as the other.
- The user names one campaign and the amount, and no recommendation exists for it → `SKILL.md`, the
  campaign update. Check the advisor first (see "Never").
- Spend is running away right now → `runaway-spend.md`.
- The question is how the account did overall → `weekly-review.md`.

## Required inputs

- The company: the name `asa whoami` shows, confirmed by the user before the first advisor read.
- The client's monthly budget headroom, if any. Raises add spend; without a stated limit, show the extra
  spend and let the user decide, never assume there is room.
- Whether the user wants insurance on raises by default. Ask once per company.

## One company at a time

Every `asa` command acts on the company of the account the CLI is logged in with. An operator with several
client accounts works one company per pass:

1. `asa whoami`: name the company and get the user's yes that it is the one to work on.
2. Do the whole pass for that company.
3. To switch, the user logs in with the other client's account; run `asa whoami` again and name the new
   company before reading anything.

Never carry a recommendation id, a decision or an amount from one company to another, and never compare
two companies' figures as if they were one account.

## Order of work

1. **Screen.** `summary`. Name the period (30 full days ending yesterday, UTC), the state and the expected
   revenue a month as a range, split into raises (with their extra spend), moves and campaigns to check.
   - `not_enough_data` or `no_adapty_revenue`: say why in plain words and stop; there is nothing to decide.
   - `no_recommendations`: say so, then go to "Last week's results".
2. **Recommendations.** `list`, unfiltered: it is the advisor's whole screen, not paginated. Filter by kind,
   confidence or app only when the user asks to narrow it.
3. **Each recommendation the user wants to act on.** `get`: its reasons, the campaign rows, what else
   manages the budget (`managed_by`), the last action, and the apply and dismiss commands built from that
   read.
4. **Decide** each one with the user (below), then apply or dismiss it right away. Advice lives one day: the
   next daily run issues it again or expires it, and one not issued again for 48 hours cannot be applied.
5. **Last week's results** (below).

## Deciding each recommendation

Show per recommendation: the campaign as Apple Ads names it, the budget now and after in the campaign's
currency, the expected revenue a month (USD, predicted 180-day revenue), the confidence of a raise and its
reasons. Never convert between the campaign's currency and USD.

| Kind | What it means | Options to offer |
|---|---|---|
| `add` | raise the daily budget: `step_20` (+20%) or `step_40` (+40%), one recommended | the recommended step; the other step; an own amount (above the current budget, at most double it); with insurance or without; dismiss |
| `move` | cut the weak campaign that gives to 80% of its 7-day average daily spend and give the freed spend to the receiver | apply the move; an own amount for the donor (below its budget, at least half of it); dismiss |
| `check` | the campaign is weak and there is nowhere to move its money | advice only: route to `bid-optimization.md` or `negative-keyword-hygiene.md`; nothing to apply |
| `early` | too young to judge | nothing to do; name it and move on |

- **Insurance** (raises only) sets the budget back on day 7 when the campaign's 7-day ROAS is below 0.6 of
  the average it was judged against, with at least $100 spent, and adds a daily ladder that raises the budget
  20% while it spends 90% of it three days running, up to 1.4 times the budget before. Offer it on every raise
  the user is unsure about. **Season return** sets the budget back at the end of a season window; offer it only
  when the advice was issued inside one. At most one of the two per apply; never on a move.
- **Extra spend.** Add up the extra spend of the raises the user picks and compare it with the stated
  headroom before the first apply.
- **Something else manages the budget** (`managed_by` is not empty: the budget autopilot, a CPP A/B test,
  another automation or a budget rule): the apply is refused. Either that manager keeps the campaign
  (dismiss with `handled_elsewhere`), or the user takes it off that manager first as its own yes
  (`autopilot-tuning.md` for the autopilot), then reads `get` again.
- **A move between two currencies** cannot be applied (`cross_currency`): offer both budgets as two separate
  campaign updates the user confirms, or a dismissal.
- **A half-done move** (`partial`): the donor changed and the receiver did not, or Apple's answer was lost.
  Finishing it is an apply with `--resume`; dismissing it ends it for good and keeps the budgets as they are.
  Say both before asking.

## Apply and dismiss

1. Read `get` right before the card. Name each campaign, its budget now and after, the rule set, and that
   nothing else changes. Ask once.
2. After the yes, run the `apply` command `get` printed, with the chosen rule flag and `--yes`. It carries
   `--refreshed-at` (and `--resume` when it finishes an unfinished apply), so a card that changed since is
   refused, not applied. For another step or an own amount, run the command with that change and without
   `--yes`: the CLI prints the preview and the exact command that confirms it. Show it, ask again, run that.
3. A dismissal follows the same steps with the reason in the user's words mapped to `disagree`, `no_budget`,
   `handled_elsewhere` or `other`, and a comment when it helps the next pass. It changes no budget and hides
   the advice for 14 days.
4. Any refusal of the CLI sends nothing: read the message, show the new card it carries, ask again.
5. A lost answer (exit 5, a timeout) is not a no. Run the repeat command the CLI printed before the request,
   within ten minutes, never a new apply. Later than that, read `get` and the journal first.

## Last week's results

`journal --followups` over the last 14 days (or since the previous pass), then `get` for any row the user
asks about. For every raise or move closed as applied, dismissed or expired, the advisor writes what the
campaigns did 3 and 7 days after the apply day (or the issue day, when not applied), about two days after each
window ends.

- Per campaign compare spend a day, installs, paying users and revenue of the 7 days before with the days
  after, and the days that spent 90% of the budget.
- Day 3 is early: report it as a first signal, never as a verdict. Judge on day 7.
- Not applied recommendations get the same results; put them next to the applied ones, so the user sees what
  following the advice changed.
- A row not written yet is "not written yet", not a failure.

## Never

- **Never change a budget by hand on a campaign with a live recommendation** (a cross-currency move is the one
  exception). The recommendation goes stale: its apply is refused and it closes as `budget_changed`. Use apply,
  with an own amount if needed.
- **Never change a budget by hand after an apply that created rules** without saying it takes the campaign
  over: the advisor switches its rules off (`human_takeover` in the journal).
- **Never retry a `404` "Budget advisor is not enabled for this company".** The company is not in the advisor
  beta; the Adapty team switches it on per company. Say so, and offer the weekly check-in
  (`weekly-review.md`) instead. Never fall back to manual budget changes unasked.
- **Never apply without the user's yes to that exact change,** and never build `--refreshed-at`, `--resume`
  or `--abandon` yourself: they come from the read the user saw.

## Output

1. **Company and screen** — company, period, state, the expected revenue a month by raises, moves and checks.
2. **Decisions** — one row per recommendation acted on: campaign, advice, decision (applied with the step and
   rule set, dismissed with the reason, waiting), outcome.
3. **Last week's results** — one row per earlier decision with its day 3 or day 7 comparison.
4. **Left for later** — `check` campaigns routed to another playbook, `early` campaigns, recommendations the
   user wanted to think about.
5. **Unknowns** — no headroom given, results not written yet, a lost answer still to settle.

## Failure modes

- A `404` with `budget_advisor_screen_not_found_error`: the advisor has not run for the company yet. Try after
  the next daily run (09:20 UTC).
- `summary` read in the morning before 09:20 UTC shows yesterday's screen; `refreshed_at` moves after the daily
  run, so a command built before it is refused. Read `get` again and ask again.
- A decision made from last week's list: the advice may be gone or changed. Always decide from today's `get`.
- Two people working the same company at once: the second apply or dismissal of the same advice is refused.

## Related playbooks

- Weak campaigns to fix → `bid-optimization.md`, `negative-keyword-hygiene.md`.
- Budgets moved automatically → `autopilot-readiness.md`, `budget-autopilot-launch.md`.
- A managed campaign to release → `autopilot-tuning.md`.
- How the account did overall → `weekly-review.md`.
