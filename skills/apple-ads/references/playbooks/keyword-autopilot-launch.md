---
title: Keyword autopilot launch
intent: user wants specific keywords put on Adapty's keyword autopilot
kind: procedural
risk: writes-money
requires: { cli: ">=0.51.0", subscription: true }
uses: [asa keywords list, asa keyword-autopilot status, asa keyword-autopilot update, asa keyword-autopilot list, asa keyword-autopilot get, asa keyword-autopilot enroll, asa keyword-autopilot bulk-enroll, asa keyword-autopilot bulk-status, asa metrics, asa keyword-autopilot decisions, asa orgs list, asa budget-autopilot candidates, asa keyword-autopilot eligibility]
time: ~25 min
---

# Keyword autopilot launch

Enroll the keywords the readiness pass cleared, each with the user's own target: a whole ad group or
campaign in one call, a list of keywords in one call, or a single keyword. Enrolling hands the bid of
a real keyword to the autopilot. In dry run it only logs decisions; in Live it can raise the bid step
by step toward the cap, lower it, and pause the keyword in Apple Ads. Nothing here is deleted or
undone, and a running enrollment operation cannot be cancelled.

For Apple Ads terms (ad groups, bids, bid strategy, ad placements) see `../apple-ads-basics.md`.

## Apply when

- `autopilot-readiness.md` is done and the user gave or confirmed a target for every keyword to enroll.
- The user names the keywords, the country of each, and who owns their bids from now on.
- The user wants the keywords of an app moved from dry run to Live (the mode gate).

## Do not apply when

- No readiness pass yet, or a keyword is `blocked` or `needs_user_input` → `autopilot-readiness.md`.
- The user wants to know what the autopilot did → `autopilot-review.md`.
- The user wants to change the target or cap, or take an enrolled keyword off → `autopilot-tuning.md`.
- Spend must stop now → `runaway-spend.md`.

## Required inputs

- the scope: the ad group or the campaign to connect (its UUID, as the campaign and ad group lists
  print it), or, for single keywords and for a list, each keyword's id from `asa keywords list` (the
  targeting keyword id, not an autopilot id), with text, campaign, country, current bid and status;
- the target cost per paying user for each keyword, in the currency of the Apple Ads account, and
  that currency named (read it from `asa orgs list`); the target is the user's own number, or the one
  offered from `asa budget-autopilot candidates` and confirmed by the user ("Choosing the target" in
  `autopilot-readiness.md`); never a number of yours;
- optionally a bid cap, also the user's number, in the same currency; a single `enroll` and each
  keyword of a list take one, the ad group and campaign call always uses the cap the autopilot
  computes, as does a listed keyword without a cap, but only for a keyword whose country has data of
  its own (see "Bid and cap"). A listed keyword may also carry a target of its own; one without it
  takes the target of the call;
- for a keyword on `economics_source` `app_average` (see "Bid and cap"): the user's cap is required;
  the share of installs that start a trial and the share of trials that become paid in that country
  are optional, only when the user wants their own numbers in place of the app average;
- for a keyword that `eligibility` refuses as `economics_unavailable`: both shares and the cap are
  required, all three the user's own numbers; without the shares it cannot be enrolled;
- the user's answer on who owns bids and statuses of these keywords, and on rule-based automations
  that touch the same ad groups;
- for a keyword that is not active in an enabled campaign: the user's explicit acceptance that it is
  enrolled and waits as `awaiting_activation`, or its activation first.

If the client already has a target for the app and country (`client_target_cpp` in `candidates`), the keyword follows it and the enrollment target is not used there; say so. Never enroll without a target the user gave or confirmed for that keyword. Never pass an aggressiveness value or a
cap the user did not give. Never enroll a keyword that a rule-based automation changes, or that the
user edits by hand, until that is settled. Enroll an inactive keyword only with the acceptance above.

## The mode gate

Read `asa keyword-autopilot status` before the first enrollment. It shows `enabled`, `apps` (`adam_id`
and `mode` of each app) and `live_available`. The mode is per app: an app with no stored mode, or a new
one, is in Preview (`dry_run`), and a company can mix Live and Preview apps. Read the mode of the
keyword's app from `apps`, not from the company `dry_run` / `mode`, which read Live when any app is
Live. An app reads `dry_run` while the autopilot is off or `live_available` is false. Tell the user
the mode of that app in plain words and get an explicit yes before the first enrollment:

- in dry run an enrollment changes nothing in Apple Ads: decisions are only logged, marked "(dry run:
  not sent to Apple)". A pause decided there is not applied, the keyword stays under review, and the
  same decision can repeat. Stage, `tier` and the test window still advance, and the window counts
  from enrollment, so a long dry run uses test time without a bid placed;
- enrolling does not change the bid on the spot; the autopilot counts only from enrollment.

Moving keywords to Live is per app and its own write: pick the app or apps with the user, then run
`asa keyword-autopilot update --mode live --adam-id <id>` for each. `--all-apps` only when the user
asked for every app; `--mode` alone is refused. It has its own confirmation, only after the user has
read dry-run decisions for that app's keywords; read `apps` back and check the app reads `live`. State
what Live does: bids change from the next run (every keyword in `ramp` is raised step by step toward
the cap, also in a paused ad group), keywords can be paused, nothing is resumed, and nothing decided in
dry run is replayed. The way back: `--mode dry_run` for the app stops further writes and restores
nothing. An app writes to Apple Ads only when Live is open for the company, the autopilot is on and the
app is Live. `--enable` / `--disable` keep every app's mode and cannot be combined with `--mode`. If
`live_available` is false, Live cannot be chosen yet; the agent cannot change that, so do not retry.

## Company limit

A company can have 50000 keywords under the autopilot by default. The limit is for the whole company
(all its apps and ad groups together) and can be raised for a company on the Adapty side; the agent
cannot raise it. Unenrolled keywords do not count, but enrolling one again takes a place.

- Before connecting, state the limit and how many places are free. Take the connected count from
  `asa keyword-autopilot list` (a refused check also prints the limit and the connected count).
- If everything fits, say so. If not, say it before the yes: the keywords of the ad group or campaign
  with the highest spend over the last 28 days take the places, and the rest are skipped. Keywords with no
  spend data count as zero spend. Offer the choice: connect what fits, connect a smaller scope, or
  free places first with `unenroll` (→ `autopilot-tuning.md`).
- There is no cancel. Once the call is made, the places are taken in that order.

## Bid and cap

- Read the cap the autopilot would compute before enrolling: `asa keyword-autopilot eligibility` with
  the target returns `default_cap` per keyword. Show it in the proposal. A different cap is only the
  user's number. `eligible: true` is not a guarantee: enrollment also checks write access.
- `eligibility` also tells which data each keyword would stand on (`economics_source`). `country`: the
  country's own Adapty data, and the cap is computed when none is sent. `app_average`: the country has
  too little data of its own, so the numbers are the app's average over all countries, reduced by a
  safety factor, and the bid cap is the user's decision, because the computed cap is fixed at
  enrollment and does not correct itself. Show the keyword, say why, show `default_cap` as the
  recommended cap, get the user's number, and enroll with it (`--cap`). Without a cap the enrollment is
  refused (`enrollment_cap_required_error`) or the keyword is skipped (`cap_required`). Never choose the
  cap for the user.
- The user's own conversions: when the user knows the install-to-trial and trial-to-paid shares for the
  country from another source, or when `eligibility` still answers `economics_unavailable`, `enroll`
  (or `bulk-enroll` with a list) takes the pair `--cr2-prior` (installs that start a trial) and
  `--cr3-country` (trials that become paid), each above 0 and up to 1, plus `--cap`. The keyword then
  stands on `client` and Adapty's own numbers are not read. Ask the user for both shares and the cap;
  never estimate or invent them. In a list the pair applies to every keyword of the call; an ad group
  or a campaign call refuses it.
- A new keyword gets a suggested start bid from the same call: `suggested_start_bid`, 55 % of
  `default_cap`. It is a hint only: enrolling writes no bid and sends nothing to Apple Ads. If the client
  wants it, it is a separate bid change with its own yes, through a normal keyword update. A keyword
  that is not in Apple Ads yet is created with the ad group's bid first.
- A bid above the cap: the autopilot cuts a bid only when the price actually paid per tap in the current
  period is above the cap, and then sets it to 95 % of the cap (only if that is lower than the current bid).
  Before connecting, read the keyword's recent cost per tap (`avg_cpt` from `asa metrics --entity keyword`)
  and compare it with the cap. Say in advance which case applies, with the numbers: "you already pay
  more per tap than the cap, so the first move will lower the bid to 95 % of the cap", or "your bid is
  above the cap but you pay less per tap than the cap, so the bid stays until that changes". Enrolling
  itself changes nothing. In the first case offer: connect as it is, raise the target or set a cap of
  the client's own (a single `enroll`, or a list), or leave this keyword out. Promise nothing beyond
  this rule.
- A cap limits raises while the keyword ramps and is tested; a keyword that proves itself may be bid
  above it.

## Proposal

For an ad group, a campaign or a list, one block: its name (for a list, which keywords carry a cap or
a target of their own), country, how many keywords it holds, the target and the currency, the company
limit with free places, and which keywords will not fit. Then one row per keyword you can name (all
of them in a single-keyword launch, the ones with a bid above the cap in a large set):

- keyword text and id, campaign, country;
- current bid and status, with the currency;
- the user's target (own or confirmed), and the cap: the user's if they gave one, otherwise
  `default_cap` from `eligibility`, with the currency (a keyword on `app_average` or `client` has no
  such default: it needs the user's cap, and the row says which data it stands on);
- what happens next: it starts at `ramp`, no Apple call is made at enrollment, the first decisions
  come at a later run (logged only in dry run, sent to Apple Ads in Live); if the keyword is not active in an enabled campaign it waits as
  `awaiting_activation` and nothing is managed until it is activated in Apple Ads;
- the risk: in Live, bid raises toward the cap and higher spend, later cuts, a pause; in dry run none
  reaches Apple Ads, but test time is used;
- the way back: `unenroll` makes no Apple call. The bid and status stay where the autopilot left them,
  a keyword it paused stays paused, and the original bid is not restored. Name the previous bid so
  the user can set it by hand later (`bid-optimization.md`). Enrolling again restarts the test;
- `requires_confirmation: true`.

State how many keywords the confirmation covers: for an ad group, a campaign or a list, the
whole scope. The agent does not name a batch size; the client chooses the scope. Start with one ad group,
read the result, and only then take the next or the whole campaign. A group of single keywords stays
small enough to read row by row. When the user has no keywords in mind, the group comes from
`eligibility` ("When the user does not know which keywords" in `autopilot-readiness.md`): give the
count and let the user choose all or a part.

## Execute and verify

1. Get an explicit yes for exactly this scope (or these keywords), the targets and the caps.
2. An ad group or a campaign goes in one call with `asa keyword-autopilot bulk-enroll`, never keyword
   by keyword. One keyword goes through the single `enroll`. When the user wants their own cap or
   target for particular keywords, send a list instead: `asa keyword-autopilot bulk-enroll
   --keywords-file <file> --target-cpp <n>` (`-` reads stdin), a JSON array of 1 to 200 items
   `{"targeting_keyword_internal_id": "<uuid>", "cap": "<amount>", "target_cpp": "<amount>"}` (`cap`
   and `target_cpp` optional, no keyword twice). Take the cap and target of each item by the rules
   above and in "Choosing the target" of `autopilot-readiness.md`. `--country` and `--aggressiveness`
   apply to the whole list. Without such a wish the ad group stays the way. An ad group or campaign
   call skips keywords of countries without data of their own as `cap_required`: enroll them
   afterwards with a list that carries a cap per keyword. In a list, a keyword without a cap is
   enrolled only when it stands on its own country data. Use a fresh idempotency key for every call. The writes share one budget (see "Request budgets" in the reference); if it
   runs out, wait for the reset and do not loop.
3. If the user runs the commands, omit `--yes`; the CLI prints the request and waits. Add `--yes`
   only on a command you run yourself after the explicit yes.
4. The call starts a background operation and normally waits for its end. If it stops waiting, the
   operation keeps running: read it with `asa keyword-autopilot bulk-status`. An operation not finished
   90 minutes after it was created reads as `failed`, so read `failed` again before calling it a failure.
   A repeat with the same key and the same request replays the first answer; a new key starts a second
   operation, so never retry with a new key before reading the first.
5. Read the result with `bulk-status` and tell the client by reason, in their words: how many keywords
   were connected, how many were skipped and why (the table below), the company limit and how many places
   are now taken. Say how many were left out for the limit. Then compare a few connected keywords with the
   proposal through `asa keyword-autopilot get` and `list`: `status` is `ramp`, the `target_cpp` and
   `currency` match, `cap` is as expected, `enabled` is true (or `awaiting_activation`), and the Apple
   bid is unchanged. For a single `enroll`, read it back before the next one.
6. A refusal is an answer, not an obstacle. Never work around one.

Reasons a keyword is refused or skipped (the exact strings of `eligibility` and of the `skipped` part
of `bulk-status`; a single `enroll` refuses with the same meaning). Give the client the reason, what
they can do, and what fits instead:

| Reason | What the client hears | What they can do |
|---|---|---|
| `maximize_conversions` | In this campaign Apple sets the bids, so the autopilot cannot manage them | Use campaigns with manual keyword bids; name them |
| `not_search_results` | This campaign is not shown in App Store search results, so its keywords do not fit | Use campaigns shown in Search results; name them |
| `multi_country` | A keyword has one bid for all countries of the campaign, and the autopilot works per country; naming a country does not help | Split the countries into separate campaigns, or take a campaign with one country |
| `company_limit_reached` | The company's places are full (the printed limit and connected count) | Free places by taking keywords off, or ask Adapty to raise the company limit; in a large set the keywords with the highest spend already took the places |
| `country_required` | The campaign has no country, so the country is unknown | Name the country; it applies to every keyword of the call |
| `app_not_linked` | The app is not linked to Adapty data | Check that the app is connected in Adapty; nothing bypasses this |
| `economics_unavailable` | Neither the country nor the app as a whole has enough data: fewer than 50 installs in the country over the last 180 days as counted by Adapty (all sources, not only Apple Ads), or no funnel data, and the app's average over all countries is not usable either | Take countries where data exists, or enroll with the user's own install-to-trial and trial-to-paid shares and a cap (see "Bid and cap") |
| `cap_required` (`bulk-enroll` only) | The keyword's country has too little data of its own (or the user's pair of shares is given) and the keyword has no cap of its own | Send a list with a cap per keyword, the user's numbers; a single `enroll` without a cap answers `enrollment_cap_required_error` |
| `autopilot_disabled` | The keyword part is switched off for the company | Switching on is a separate write with its own yes |
| `already_enrolled` | The keyword is already connected | Nothing; changes go through `autopilot-tuning.md` |
| `paused_in_apple` (`bulk-enroll` only) | The keyword is paused in Apple Ads, so it was left out | Activate it in Apple Ads if wanted, then connect it |
| `not_found` | The keyword is unknown, deleted, not theirs, or too new to have synced; a wrong id in a list is counted here, not refused | Check the id; if the keyword is new, retry later with a fresh key |

Other answers: 409 means already enrolled (do not enroll twice); 403 means no write access to the
campaign's organization; 429 means the request budget is out: wait for `Retry-After`, never loop.

A repeat of an ambiguous write uses the same key only to replay the same request. A different
target or cap is not a retry: it goes through `autopilot-tuning.md`.

## After the launch

- The decision feed shows only actions and alerts, so a healthy keyword has an empty feed. An empty
  feed is also what a company with the autopilot switched off, or an ad group under a custom product
  page A/B test, looks like. Read `list` and `get`, not the feed alone. If a keyword stays in `ramp`
  and `last_tick_at` in `list` does not move, ask the user to check with Adapty.
- `apple_bid` and `apple_status` are as last synced, not a live Apple read. If the user doubts them,
  ask them to look in Apple Ads.
- `status` alone does not prove what happened in Apple Ads: in dry run stage and `tier` also move,
  while a pause is only logged. Read the app's mode from `apps` in `keyword-autopilot status`. `operation_id` is not in the table output of `decisions`; it is in the
  `--json` answer. With `--json`, an `operation_id` means a change was sent to Apple Ads; its absence,
  or a text ending "not sent to Apple" (a dry run or a dropped change), means it was not. A change
  Apple refused shows later as an alert that applying failed, and the keyword goes to `human_review`.
- First day: `ramp`, `enabled: true`, no `paused_code`, bid unchanged or changed by the autopilot only.
  First week: the first bid changes follow the first runs; a test verdict does not come in the first
  days, and a keyword can be paused on thin data. Do not judge by volume alone, and do not judge on
  immature payments.
- Tell the user early, not at the weekly review: an alert that a change failed, a keyword in
  `human_review`, a first bid change that never shows as applied, a `paused` keyword in the first
  days, or `external_pause` they did not expect.

## Output

The proposal (with the company limit and free places), the mode of the app from `apps` in `status` and the user's yes, the
operation result by reason (connected, skipped and why, places taken), one line per single enrollment
with the readback result, and the keywords not enrolled with the reason. State the currency next to
every number.

## Example

```text
Ad group "Generic US", campaign C-4, 120 keywords. Target 19.00 <currency> per paying user (the user's
number, or the offered one they confirmed). Company limit 50000, 49940 connected, 60 places free: the 60
keywords with the highest 28-day spend go in, 60 are skipped for the limit. Caps are computed per keyword
(`default_cap`; a keyword on `app_average` needs the user's cap); start bid hint 55 % of the cap. Keyword "scan pdf": bid 1.90, cap 1.40, recent cost per tap 1.60: you already pay more per tap than
the cap, so the first move will lower the bid to 1.33 (95 % of the cap). Next: ramp, no Apple call now, first changes at a later run.
Mode: dry run, nothing reaches Apple Ads. In Live: bid changes toward the cap, later cuts, a pause.
No cancel once the call is made. Way back: unenroll leaves the bid where the autopilot put it; restore
by hand from the previous bid.
```

## Failure modes

- Enrolling without a user target, or with a target in an unstated currency.
- Connecting without stating the company limit and the free places, or not saying which keywords the
  limit leaves out.
- Not saying in advance that the first move cuts the bid to 95 % of the cap when the recent cost per
  tap is above the cap, or saying it when only the bid, not the cost per tap, is above the cap.
- Enrolling an ad group or campaign keyword by keyword, or retrying a bulk call with a new key before
  reading the first operation.
- Reporting "done" without the result by reason from `bulk-status`.
- Treating the empty feed or `status` as proof that Apple Ads changed or did not.
- Enrolling a keyword that a rule or a person also edits; the two work against each other.
- Unenrolling and enrolling in a loop to "reset" a keyword; each cycle loses the test.
- Passing a targeting keyword id where an autopilot id is expected, or the reverse.
- Reading an app's mode from the company `dry_run` / `mode`, or using `--all-apps` when the user named
  one app.

## Related playbooks

- Cleared keywords first → `autopilot-readiness.md`.
- Check what it did → `autopilot-review.md`.
- Change target, cap, or take a keyword off → `autopilot-tuning.md`.
- Hand bid changes on keywords not enrolled → `bid-optimization.md`.
- Spend incident → `runaway-spend.md`.
