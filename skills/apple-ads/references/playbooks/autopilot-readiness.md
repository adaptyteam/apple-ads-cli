---
title: Autopilot readiness check
intent: user asks which keywords to put on Adapty's autopilot, whether keywords or campaigns can go there, what blocks them, or what they must supply before enrolling
kind: procedural
risk: read-only
requires: { cli: ">=0.34.0", subscription: true }
uses: [asa whoami, asa orgs list, asa campaigns get, asa ad-groups get, asa keywords list, asa keywords duplicates, asa keywords recommend, asa keyword-autopilot list, asa automations list, asa automations get, asa change-history list, asa metrics, asa budget-autopilot status, asa keyword-autopilot status, asa budget-autopilot fronts, asa budget-autopilot decisions, asa budget-autopilot candidates, asa keyword-autopilot eligibility]
time: ~15 min
---

# Autopilot readiness check

Sort the user's keywords or campaigns into what can go on Adapty's autopilots, what is blocked, and
what only an enrollment can answer. The check is read-only: it ends with a classification and a
handover, never with a write.

## Apply when

- The user asks "can I put this keyword or campaign on autopilot", or what is stopping it.
- The user asks what target cost per paying user or bid cap to use.
- The user asks which keywords to put on the keyword autopilot, or asks you to find some.
- Before any enrollment, even when the user says they are sure.

## Do not apply when

- The user decided and wants keywords enrolled → `keyword-autopilot-launch.md`.
- The user wants the budget autopilot turned on or moved to Live → `budget-autopilot-launch.md`.
- The user asks how enrolled keywords or managed campaigns are doing → `autopilot-review.md`.
- The user wants to change or stop something already on autopilot → `autopilot-tuning.md`.

## Required inputs

- scope: the app, the campaigns or ad groups, and the keywords, by name from the user; when the user
  has no keywords yet, the next section applies;
- the country each keyword is for;
- the user's own target cost per paying user for each keyword, if they have one, with its currency.

With no target the check still runs and ends in `needs_user_input` until the user confirms a target:
their own, or the one offered in "Choosing the target". Do not fill the gap with a number of your own.

## Where candidates come from

The keyword autopilot manages bids of keywords that already exist in Apple Ads. It finds no terms and
adds no keywords; an enrollment takes the id of an existing keyword, not a text. So "which keywords"
means which existing ones to hand over, and where new ones come from. With no campaigns in the
account yet, the question belongs to the `apple-ads-strategy` skill, not here.

- Existing keywords: the choice is the user's. You may show evidence on a metric and window the user
  agreed to: net ROAS by keyword (`cohort-roas.md`), or observed cost per paying user as in
  "Choosing the target" below. Never rank keywords by a score of your own. When the user does not
  know which ones, "When the user does not know which keywords" below applies.
- New terms have three sources:
  - `asa keywords recommend`: ready-made pools for one app. Read each pool's `status` before its
    list; a cold `brand` or `generic` call can take tens of seconds (limits: "Request budgets" in
    the reference). `score`, `popularity` and `median_organic_rank` come from third-party organic
    search data. They can be empty, and `popularity` can be the pool's median instead of the term's
    own value, so treat them as hints, not as a ranking. `relevance_tier` exists only on generic
    rows: `top_organic` means the app's median organic rank is 10 or better, `other` also covers an
    unknown rank. No field is built from revenue, payments or cost: no pool says a term will bring
    paying users. The competitor pools hold brand terms of the competitors the user selected in the
    Adapty dashboard, and are empty until they select some; say that these are competitors' brand
    names before proposing any. Terms come without bids or match types.
  - Terms competitors appear on → `keyword-opportunity.md`.
  - Real search terms the account already matched → `search-term-harvesting.md`.

A term is not a candidate until it is a keyword:

- The user picks the terms. Adding them is a write outside this read-only check, with its own
  confirmation: the user names the ad group, match type and bid. It goes through the playbook that
  found the term; for pool terms, through the `asa keywords add` row and "Writes and idempotency" of
  the reference, within the per-call cap in `## Never` of `SKILL.md`.
- Enroll a keyword by the id it has in `asa keywords list`. A keyword created directly in Apple Ads
  appears there only after it syncs; an id that is not stored answers 404.
- Then it goes through the checks below. Enrollment reads neither the keyword's match type nor its
  past results, and the test counts only from the enrollment. A `BROAD` keyword is ramped toward the
  cap like an `EXACT` one and matches wider traffic: show the match type next to each candidate. The
  funnel-data gate is about the app and country, and the target is still one the user gave or confirmed.

## When the user does not know which keywords

Offer the existing active keywords, checked, as one group. Add no new keywords.

1. Take the active keywords of the campaigns the user names, or of the app and country of the row
   chosen in "Choosing the target". Read them with `asa keywords list`, scoped.
2. Get the target first (see "Choosing the target"). Then run `asa keyword-autopilot eligibility` with
   it: up to 200 keywords of at most 5 apps per call, one `--targeting-keyword` per keyword. It reads
   only and enrolls nothing.
3. Propose the eligible ones as one group: the count, then each keyword with its match type and
   `default_cap`. The cap is in the currency of the Apple Ads account.
4. List the keywords that are not eligible, each with its `reason`.
5. The user confirms the group or edits it. With many keywords, give the count and let the user choose
   all or a part. Name no batch size of your own.

`eligible: true` is not a guarantee: enrollment also checks write access to the campaign's
organization, and the refusals below still apply. Never rank the keywords by a score of your own and
never add keywords the user did not choose.

## Keyword checks: what you can verify

Use existing reads. Each answer goes into the classification with the evidence behind it.

1. Access and connection: `asa whoami` tells whether Ads Manager access exists, how it was granted,
   and the Apple connection state. Without
   Ads Manager access the other commands used here answer 402; `whoami` itself still answers.
2. Keyword state: read the scoped keywords (the live-only filter of the list keeps active keywords in
   an enabled ad group and campaign, so to classify a keyword that is not active, read the scoped
   list without that filter). A keyword that is not active in an enabled campaign is
   `needs_user_input`: the user either activates it first, or explicitly accepts that it is enrolled
   and waits as `awaiting_activation` (`enabled: false`, nothing manages it until it is active in
   Apple Ads). The autopilot never activates anything.
3. Ad group state: enrollment does not check the ad group, and every enrolled keyword starts in
   `ramp`. While a keyword in a paused ad group has no impressions, an autopilot in Live keeps raising
   its bid toward the cap. Read the ad group and campaign state yourself (`asa ad-groups get`,
   `asa campaigns get`) and treat a paused ad group as something the user decides first.
4. Countries: the keyword rows carry `countries`. If the campaign targets several countries the
   enrollment needs one named country, and a named country is not checked against the campaign.
   Verify it yourself.
5. Current bid and its currency: the bid comes from the keyword row; the currency of the Apple Ads
   account comes from `asa orgs list`. The target and the cap are plain numbers in that currency and
   nothing is converted. If the user quotes a number in another currency, ask them to restate it;
   never pick a rate.
6. Already enrolled: `asa keyword-autopilot list`. A keyword that is still enrolled, even a paused
   one, cannot be enrolled again; only an unenrolled row can.
7. Rule-based automations: `asa automations list`, then `get`, for active rules whose scope covers
   the same ad groups or their parents and that change bids or statuses. Treat each one as a conflict
   the user must resolve (stop the rule or keep the keyword off autopilot) before enrollment. Do not
   tell the user the autopilot protects keywords from rules, or that rules leave it alone.
8. Recent manual changes: `asa change-history list` for the campaign group shows recent bid edits,
   so the user knows who changes these bids (`modified_by` is an Apple user id, not a name). A bid
   changed by hand after enrolling is adopted at the next daily run with an alert, so the user should
   not edit enrolled bids.
9. A custom product page A/B test on the ad group: there is no direct read. The autopilot skips such
   an ad group silently, so a keyword that never moves may be frozen by it. Ask the user whether a
   test runs there; the keyword duplicates read shows the test id only for repeated keyword text.
10. Whether Adapty events reach the app: not readable. Non-zero `adapty_installs`, `trials_started`
    and `paid` for the campaign in `asa metrics` suggest that they do; it is a hint, not proof.

## Keyword checks: what only an enrollment reveals

Do not guess these; the answer to a real enrollment is the only source. Tell the user what each
refusal will mean, so none of them surprises them later.

- 404: the keyword is unknown, deleted, not theirs, or created so recently that it has not synced yet.
- 409: the keyword is already enrolled.
- 422, country missing: a multi-country campaign needs one named country.
- 422, app not linked: the app is not linked to Adapty data. Ask the user whether the app is
  connected in Adapty. Nothing bypasses this check.
- 422, not enough funnel data: the country has too little history of installs, trials and payments
  for the autopilot to work from. A target or cap does not help.
- 422, disabled: the keyword autopilot is switched off for the company. `asa keyword-autopilot status`
  shows it; switching it on is a separate write, with its own confirmation.

## Keyword checks: what to ask the user or Adapty

- The mode of the keyword autopilot: read `asa keyword-autopilot status` (`enabled`, `dry_run` as the
  stored choice, `mode` as the effective mode, `live_available`) and tell the user in plain words. In
  dry run an enrollment changes nothing in Apple Ads. Moving to Live is a later step with its own
  gate in `keyword-autopilot-launch.md`.
- Who owns the bids of these keywords from now on; see `autopilot-tuning.md` for manual changes.

## Budget checks

1. `asa budget-autopilot status`: is the company connected (`enrolled`)? A company that is not
   connected shows `enrolled: false`. The agent connects it with `asa budget-autopilot enroll` after the
   user's confirmation: one write, always dry run (`budget-autopilot-launch.md`).
2. Read `enabled`, `dry_run` and `live_available`. `dry_run` is the stored choice. `mode` is the
   effective mode and reads `dry_run` for any company that is off or while `live_available` is false,
   so conclude nothing about the stored mode from `mode`. Live cannot be chosen while
   `live_available` is false.
3. Read `asa budget-autopilot fronts` and `asa budget-autopilot decisions` to say which campaigns are
   managed and which are skipped, and why. Rows of `fronts` with `status: null` carry one of these
   `skip_kind` values: `skipped_no_economics`, `skipped_c_revised`, `skipped_no_data`. These appear
   only as entries of the `decisions` feed, never as a row state: `skipped_multi_country`,
   `skipped_locked`, `skipped_ab_test`, `skipped_data_stale`, `skipped_invalid_state`,
   `skipped_budget_changed`. The decision text gives the reason; do not guess one.
4. The budget autopilot's target is set by Adapty and cannot be set through the CLI. Do not ask the
   user for one; say so.

## Choosing the target

The target cost per paying user is in the currency of the Apple Ads account. Ask the user for it
first. The user's own number always wins.

When the user has none, run `asa budget-autopilot candidates` once. It is slow (up to 45 seconds) and
has its own request budget ("Request budgets" in the reference): do not poll or repeat it. Take the
row of the app and country. Then:

- `currency` is USD and `target_cpp` is set: offer `target_cpp` as the target. Say what it is: what a
  paying user brings in over 180 days, from the user's Adapty revenue data. It is the value the budget
  autopilot uses as its target. Show the observed cost per paying user (`cpp`) next to it, with its
  window: the 28 mature days that end at `data_complete_through`. The user confirms it or gives
  another number.
- `currency` is not USD: `target_cpp` is in USD and is not converted. Do not offer it as the target.
  Show it as a reference in USD, say that it is not in the account currency, and ask for a target in
  the account currency. Never convert, never pick a rate.
- `target_cpp` is `null`: say the reason from `target_cpp_reason` in plain words and ask the user for
  a target. Show the observed cost per paying user as a reference, as below.

A reference is shown next to a target, never instead of one:

- observed cost per paying user (`cpp` of the row, or `cost_per_paid` in `asa metrics`) for a window
  stated with its dates, entity and currency, and labelled as an observed average. For `asa metrics`,
  pick a window that ended long enough ago for payments to have arrived; a young window overstates it,
  because payments have not arrived yet (see the maturity gate in `bid-optimization.md`).

You must not propose a number of your own, add a margin, or name a strategy. Never treat a target as
set until the user has given or confirmed it.

The bid cap: `asa keyword-autopilot eligibility` with the target returns `default_cap` per keyword,
the cap the autopilot would compute. Show it in the proposal. A different cap is still only the
user's number. The cap limits the autopilot's raises while a keyword ramps up and is tested; a keyword
that proves itself may later be bid above it. A keyword whose current bid is above the cap is not cut
when enrolled, but it may get a lower bid later during its test if taps cost more than the cap. Say
that plainly and promise neither outcome.

## Classify

| Category | Meaning |
|---|---|
| `ready` | Every check you can run passed and the user gave or confirmed the target, and supplied country and bid owner |
| `blocked` | A named reason stops it: already enrolled, conflicting automation, no Adapty access |
| `needs_user_input` | A target the user has not yet given or confirmed, country, currency, answer on A/B tests or bid ownership, or a decision on an inactive keyword or paused ad group is missing |
| `unknown_until_enrollment` | The remaining gates (data link, funnel data, disabled engine) show only in the answer |

`ready` means "nothing I can read stands in the way", never "will be accepted".

## Output

Return the four categories as separate lists, one line per keyword or campaign with its reason, then
the open inputs, then one handover line naming the launch playbook. State the currency next to
every number. Propose no write. You may offer the target as described in "Choosing the target", never
a number of your own. Terms that are not keywords yet go in a separate list,
each with the playbook that adds it; they get no category.

## Example

```text
blocked — KW-17 "photo editor": an active rule changes bids on the same ad group. The user stops
the rule or keeps the keyword off autopilot.
needs_user_input — KW-18 "pdf editor": ad group paused in Apple Ads; the user decides first.
needs_user_input — KW-22 "scan pdf": campaign targets two countries; which country? You have no
target. The row for this app and country (USD account): target_cpp 21.40 USD, what a paying user
brings in over 180 days from your Adapty revenue data, the value the budget autopilot uses. Observed
cost per paying user, 28 mature days ending 2025-10-15: 17.80 USD. Use 21.40 USD as the target, or
give another number?
needs_user_input — KW-30 "photo scan": the account currency is EUR. target_cpp for this row is
23.00 USD; it is in USD, not converted and not in the account currency, so it is only a reference.
What target in EUR? Observed cost per paying user over the same 28 days: 16.10 EUR.
unknown_until_enrollment — KW-25: app link and funnel data show only in the enrollment answer.
```

## Failure modes

- Telling the user a keyword "will be accepted": three gates are visible only in the answer.
- Calling a rule-based automation harmless, or the autopilot a protection against it.
- Presenting a recommended term as one that will pay back, or treating a term that is not yet a
  keyword as enrollable.

## Related playbooks

- Enroll the ready keywords → `keyword-autopilot-launch.md`.
- Turn on the budget autopilot → `budget-autopilot-launch.md`.
- Check what the autopilots did → `autopilot-review.md`.
- Change or stop an enrolled keyword or campaign → `autopilot-tuning.md`.
- Which existing keywords already bring paying users → `cohort-roas.md`.
- Terms competitors appear on → `keyword-opportunity.md`.
- Real search terms the account already matched → `search-term-harvesting.md`.
