---
title: Budget autopilot launch
intent: user wants the budget autopilot turned on, or moved from dry run to Live
kind: procedural
risk: writes-money
requires: { cli: ">=0.34.0", subscription: true }
uses: [asa budget-autopilot status, asa budget-autopilot enroll, asa budget-autopilot update, asa budget-autopilot fronts, asa budget-autopilot decisions, asa automations list, asa change-history list, asa budget-autopilot candidates, asa budget-autopilot set-target, asa budget-autopilot reset-target, asa campaigns update]
time: ~25 min
---

# Budget autopilot launch

Turn Adapty's budget autopilot on in two separate stages: dry run first, Live only after the user has
read what dry run planned. Each stage is its own write with its own confirmation. Live moves real
daily budgets and can pause real campaigns, and there is no undo.

## Apply when

- The user wants the budget autopilot on, moved to Live, or asks how a company gets connected.

## Do not apply when

- Spend is running away right now → `runaway-spend.md`.
- One campaign should leave, or an exclusion be lifted → `autopilot-tuning.md`.
- The user asks what the autopilot did or whether it works → `autopilot-review.md`.
- The question is whether campaigns qualify → `autopilot-readiness.md`.
- The user wants keywords on the keyword autopilot → `keyword-autopilot-launch.md`.

## Required inputs

- The company state from `asa budget-autopilot status`: `enrolled`, `enabled`, `apps` (`adam_id`,
  `mode`), `live_available`, the last weekly run, `next_run_at`, `next_guard_check_at`.
- The user's wish: dry run only, or Live as well, and for which apps. Live is never assumed.
  Every app starts in dry run and the user switches each to Live on their own, when ready.

- The campaigns of the company with their type and verdict, from `asa budget-autopilot candidates`. Read it
  once: it is slow and works before the company is connected. Do not poll.
- The client's target for each app and country, in the Apple Ads account currency (see "Set the
  client's target"). Never put a budget or a target of your own into a write.

For Apple Ads terms (campaign types, bid strategy, ad placements) see `../apple-ads-basics.md`.

## Before connecting

Connecting the budget part connects the whole company, not chosen campaigns. Say so first. Read
`candidates` and show, per campaign, its type, its verdict (`eligible`, `skip_kind`) and its currency.

- The budget part moves money between campaigns in pairs: one campaign alone has nowhere to give to
  and nothing to take from. It needs at least two eligible campaigns, counted per app and country as the
  `candidates` row gives it (`eligible_campaign_count`). With fewer, do not connect it. Name the campaigns that are missing and why. The keyword part can still run. If the client
  has no suitable campaigns, creating them by role comes first → `autopilot-readiness.md`; say plainly
  that budget decisions on new campaigns take longer.
- Brand, Discovery and Custom campaigns get no budget moves; their keywords can still be led. If the client
  asks for the budget of such a campaign to be led, say why not. If the campaign is really Generic or
  Competitor, the client changes its type. If the client insists after the warning, set the type and take
  the campaign.
- A campaign without a type is named one by one, with the proposal: the type you think it is and the
  reason (what its keywords and ad groups look like). Ask the client to confirm. Never set a type on your
  own: a wrong type makes the autopilot move money. Write the confirmed type with `asa campaigns update
  --campaign-type` after a yes. A soft mismatch between your proposal and the client's answer is a
  warning, not a refusal: the client's word stands. A campaign that clearly cannot be Generic or Competitor
  (Maximize Conversions, ads outside Search results) is refused whatever the answer.
- A campaign on Maximize Conversions, or shown outside Search results, is not managed by the budget part:
  it reads `skipped_unsupported_setup`, its budget stays as it is, and it cannot be excluded by hand.
  Name each one and say what to change in Apple Ads if the client wants it managed.
- `candidates` marks a campaign that mixes roles (`mixed_roles`, reasons `search_match` and
  `broad_keywords`). It is a warning, not a refusal: one target may not fit keywords with different roles.
  Say it at launch and check it again at each weekly review. The fix is a separate Discovery campaign,
  offered, never forced.
- Other campaigns are skipped for their own reasons (`skip_kind`): no daily budget, spend in several
  countries, no data for the country. Report each with its reason.

## Set the client's target

The target is the client's number: the cost they accept per paying user, per app and country. A company
without one works on the estimate (`target_cpp` in `candidates`: what a paying user brings in over 180
days, from the client's Adapty revenue data). Offer the estimate only as an option, with `cpp` (the cost
per paying user over the last 28 mature days) next to it.

1. Ask for the target. Name the currency: the account currency, as the row shows it (`null` means USD).
2. Offer the options, accept the client's own number, convert a ROAS the client names, warn about the
   gap to the current cost (1.15 times and 2 times) and offer steps of at most 15 %, all exactly as in
   "Choosing the target" of `autopilot-readiness.md`. That section holds the full rules; do not
   restate them differently. A change of 15 % or more makes that app and country skip one weekly review.
3. After a yes, `asa budget-autopilot set-target` with `--currency` as `candidates` shows it; any other
   currency is refused. It changes no budget by itself and counts from the next weekly review. Keywords
   of that app and country on the keyword autopilot take it too, from each keyword's next check, by at
   most 15 % per check and without a restart of their test. The way back is `reset-target`: budgets
   return to the estimated target from the next weekly review, keywords to the target each was enrolled
   with.

## Not connected

If `status` returns `enrolled: false`, the company is not connected, and `update` stops with an error.
`set-target` and `reset-target` still work while the company has a keyword enrolled in the keyword
autopilot, and connect nothing; with neither they are refused with a 404. Connect it with `asa budget-autopilot enroll`, after the "Before
connecting" checks and the user's confirmation: one write, always dry
run, on. If the company is already connected it changes nothing, also when it is off or in Live, and
says so. Read `status` back; campaigns are picked at the next weekly run. Going Live stays a separate
write. Then stage 1 continues.

## Stage 1: dry run

1. Read `status`. Stage 1 is done only when `enabled` is true and every app in `apps` reads `dry_run`.
   A company just connected with `enroll` is already there.
2. Read `enabled` and `apps`; never rely on the company `mode` for this. Enabling keeps every app's
   mode, so an app stored as Live goes Live the moment the company is enabled, and a company that is
   off shows every app as `dry_run`, so a stored Live is invisible. First set
   `update --mode dry_run --all-apps` while it is off (its own confirmation; it is always sent), read
   `status` back and confirm every app reads `dry_run`, and only then enable. Never let one call do
   both.
   If `enabled` is true and an app reads `live`, it is already Live: tell the user and stop. If
   `enabled` is true and the apps read `dry_run` only because `live_available` is false, they will go
   Live when Live becomes available: set `--mode dry_run` for them (its own confirmation) and read
   `apps` back. Do not treat such a company as being in dry run.
3. Propose and, after a yes, enable. Read `status` back and compare.

Dry run plans the weekly run and records decisions marked `execution_status: dry_run` ("not sent to
Apple"). It writes nothing to Apple Ads and locks no campaign. The spend guard records what it would do
and pauses nothing. Changes made by hand in Apple Ads are not tracked.

The weekly run happens on Monday; the date is `next_run_at`. Managed campaigns and
decisions appear only after a weekly run, so right after enabling, `fronts` and `decisions` are empty.
That is normal; wait for the run.

## Reading dry run

After a weekly run, read `fronts` and `decisions` (fix the end of the window when paging).

- `fronts`: one row per campaign managed or excluded, with budgets and `currency`. `cpp`, `payers`,
  `spend` and `target_cpp` are as of the last weekly run, not live. Name the currency next to every
  amount you show.
- To see what was skipped, read both `fronts` and `decisions`. A `fronts` row with `status: null`
  carries one `skip_kind`: `skipped_no_economics` (too little data or too few paying users for the
  country), `skipped_c_revised` or `skipped_no_data`. These appear only as entries of `decisions`,
  never as a row state: `skipped_multi_country` (several countries), `skipped_locked`, `skipped_ab_test`
  (custom product page A/B test), `skipped_data_stale`, `skipped_invalid_state`,
  `skipped_budget_changed`. For `skipped_c_revised` and `skipped_invalid_state` the decision text
  explains the reason. Report each with its reason; do not work around a skip.
- Campaigns the autopilot does not manage (a type other than Generic or Competitor, no type,
  `skipped_unsupported_setup`, no daily budget) do not appear in `fronts`. `candidates` shows each of
  them with its `campaign_type` and `skip_kind`. If an expected campaign is absent, say so and give the
  reason from there.
- Read `decisions` critically: transfers, reductions, reduction dialogs (`needs_attention`) and would-be
  spend guard pauses. A decision you cannot explain is a finding for the user.

## Stage 2: the Live gate

Live is per app: pick the app or apps with the user and run `update --mode live --adam-id <id>` for
each. `--all-apps` (every app the autopilot drives; an app set up later starts in Preview anyway) only
when the user asked for all apps; `--mode` alone is refused. Move to Live only when all of these hold:

1. The user has seen at least one weekly run of dry-run decisions and has read them with you.
2. `live_available` is true. If false, Live is not available yet and is refused with nothing sent; do
   not retry.
3. The user says yes to exactly this change, in a message after the proposal below, not in the message
   that enabled dry run.
4. Rule-based automations are settled. Run `asa automations list` and look for an active rule that
   changes budgets or statuses of a managed campaign, directly or through its app or campaign group.
   Do not claim the autopilot protects against it. It is a conflict the user must resolve (stop or
   rescope the rule) before Live.
5. The target is set (or the user has chosen the estimate on purpose) and every amount you show names
   the account currency.

Dry run shows what the autopilot would do on current data; the first Live run plans again and may
differ, and nothing planned in dry run is replayed. Weekly dry-run plans pause nothing; only spend
guard triggers are recorded. Ask the user to add up the monthly budget of the campaigns dry run planned
to reduce, and to look at the campaigns it flagged with a spend guard trigger. Do not estimate it for
them.

What Live does:

- Budget moves only between campaigns of apps in the same mode, so Live apps trade with each other and
  a Live app with a single campaign gets no transfer. Campaigns of a Live app are locked against
  automation rules, those of a Preview app are released. Read `apps` back after the write.
- The weekly run changes campaign daily budgets; the spend guard, checked every 6 hours, can pause a
  campaign that spends with no trials or no payments. It never resumes a campaign and never changes
  bids, keywords or lifetime budgets, and it creates no campaigns.
- Switching to Live changes no budget at once. The first budget change comes with the next weekly run;
  the spend guard can pause a campaign at its next check, within 6 hours.
- Before the confirmation `update` prints, to stderr, up to 20 campaigns with their monthly budgets. It
  covers every campaign under the autopilot that is not excluded, including ones the last run skipped.
  Show it, but do not present it as "campaigns whose budgets will change".

## Proposal

Each write (connect, set or reset a target, set a type, dry run, Live) is shown on its own and gets its
own yes. Show:

- the company, current `enabled` and the mode of each app in `apps`, the proposed state and which apps;
- for connecting: that it connects the whole company, the eligible campaigns with their types, and the
  campaigns that are not taken, each with its reason;
- for a target: app, country, the number and the currency, the current cost next to it, the warnings
  from the gap, and that it counts for budgets from the next weekly review and for keywords of that
  app and country from their next check;
- for Live: the campaigns under the autopilot with budgets and currency, the planned reductions you
  read, the automations check, `live_available`;
- reason and risk: stage 1 writes nothing to Apple Ads; Live changes budgets at the next weekly run
  and may pause a campaign within 6 hours;
- way back: `dry_run` (per app) or off stops further writes and releases the locks. It restores no budget and does
  not resume a campaign the guard paused. A budget decision shows monthly amounts, while Apple Ads
  takes a daily budget; do not convert one into the other. To restore a budget by hand, read the
  campaign's change history (the organization comes from the campaign row). If it shows the previous
  daily budget, use it; if it does not, ask the user for the amount. Never derive a daily budget from
  the monthly figure. Confirm the amount with the user before any write;
- `requires_confirmation: true`.

## Execute and verify

1. One confirmation covers one write; enabling dry run and switching to Live are never one.
2. Use a fresh idempotency key for each write. If the user runs the command, omit `--yes`.
3. Read `status` back and compare `enabled` and the `apps` modes with the proposal. "Nothing to change" means
   the state was already set; report it, do not repeat the write.
4. After Live, give the dates to watch: `next_run_at` and `next_guard_check_at`.

First week of Live:

- After the first weekly run, read `decisions` for `applied`, `failed` and `retry_wait` changes. A
  `failed` change has a `last_error_code` in the `--json` answer, not in the human output. It is
  Apple's code or an internal one; report it as printed, do not interpret it, do not retry by hand.
- A `critical` decision is a spend guard pause: tell the user which campaign and why. Do not resume it
  until the cause (keywords, product page, paywall, trial offer) is fixed.
- A budget or status change of a managed campaign made in Apple Ads, by the user or by you, excludes it
  (`excluded.reason: external_change`). Nothing is reverted. The exception: resuming a campaign the
  spend guard paused does not exclude it, and the same pause can come back. `include` lifts an exclusion and the next
  weekly run decides whether the campaign is managed again → `autopilot-tuning.md`.
- Do not judge results from one run; numbers lag the changes by weeks.

## Output

Per the skill's analysis contract: stage reached, evidence shown, the write and its read-back, dates to
watch, open items for the user (automations, campaigns without a type, mixed roles).

## Example

```text
Status: enrolled, enabled, app <adam_id> reads dry_run, live_available true. After one weekly run, `fronts` has
<n> rows: <a> managed, <b> with status null (skipped_no_economics); one multi-country campaign appears
only as a skipped_multi_country decision. Proposed: switch app <adam_id> to Live (`--adam-id`, not `--all-apps`). Under the autopilot (monthly, <currency>):
"<campaign A>" <amount>, "<campaign B>" <amount>; this list includes the skipped ones. No automation
changes these budgets. Effect: no budget change at the switch; the first change comes with the next
weekly run (`next_run_at`). Way back: dry run; budgets already moved stay moved. Confirm this switch only?
```

## Failure modes

- `enrolled: false`: connect with `enroll` after confirmation. `live_available: false`: stop, Live is
  not available yet; do not retry.
- Enabling a company with an app stored as Live skips the Live gate. Read `apps`, not the company `mode`.
- Using `--all-apps` when the user named one app, or without the user asking for all apps.
- Never change budgets or statuses of managed campaigns with ordinary commands while Live; exclude the
  campaign first → `autopilot-tuning.md`.
- Setting a target the client did not confirm, or in a currency other than the row's. Proposing a
  budget of your own.
- Connecting with fewer than two eligible campaigns in the app and country, or presenting the connection as "these campaigns"
  when it is the whole company.
- Setting a campaign type the client did not confirm.

## Related playbooks

- Qualification, creating campaigns by role → `autopilot-readiness.md`. What it did → `autopilot-review.md`.
- Exclude, include, stop writing → `autopilot-tuning.md`. Incident → `runaway-spend.md`.
