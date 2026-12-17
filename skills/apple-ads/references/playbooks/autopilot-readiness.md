---
title: Autopilot readiness check
intent: user asks which keywords or campaigns to put on Adapty's autopilot, whether they can go there, what blocks them, what target to use, or what they must supply before connecting
kind: procedural
risk: read-only
requires: { cli: ">=0.34.0", subscription: true }
uses: [asa whoami, asa orgs list, asa campaigns list, asa campaigns get, asa ad-groups get, asa keywords list, asa keywords duplicates, asa keywords recommend, asa search-terms list, asa keyword-autopilot list, asa automations list, asa automations get, asa change-history list, asa metrics, asa budget-autopilot status, asa keyword-autopilot status, asa budget-autopilot fronts, asa budget-autopilot decisions, asa budget-autopilot candidates, asa keyword-autopilot eligibility]
time: ~15 min
---

# Autopilot readiness check

Sort the user's keywords or campaigns into what can go on the autopilot, what is blocked, and what
only an enrollment can answer. The check is read-only: it ends with a classification and a handover,
never with a write. Writes it names (a target, a campaign type, new campaigns) are handed over, each
with its own yes.

Apple Ads background (placements, bid strategies, campaign roles, mixed campaigns) is in
`../apple-ads-basics.md`. Read it before you explain why a campaign is refused.

## Apply when

- The user asks "can I put this keyword or campaign on autopilot", or what is stopping it.
- The user asks what target cost per paying user or bid cap to use.
- The user asks which keywords to put on the keyword part of the autopilot, or asks you to find some.
- The user has no campaigns that fit and asks what to do.
- Before any enrollment, even when the user says they are sure.

## Do not apply when

- The user decided and wants keywords enrolled → `keyword-autopilot-launch.md`.
- The user wants the budget part turned on or moved to Live → `budget-autopilot-launch.md`.
- The user asks how enrolled keywords or managed campaigns are doing → `autopilot-review.md`.
- The user wants to change or stop something already on autopilot → `autopilot-tuning.md`.

## Required inputs

- scope: the app, the campaigns or ad groups, and the keywords, by name from the user; when the user
  has no keywords yet, the next section applies;
- the country each keyword is for;
- the user's own target cost per paying user, if they have one, in the account currency.

With no target the check still runs and ends in `needs_user_input` until the user confirms a target:
their own, or one of the options in "Choosing the target". Never set a target the user did not give
or confirm.

## Where candidates come from

The keyword part of the autopilot manages bids of keywords that already exist in Apple Ads. It finds
no terms and adds no keywords; an enrollment takes the id of an existing keyword, not a text. So
"which keywords" means which existing ones to hand over, and where new ones come from. With no
campaigns in the account yet, "When no campaign fits" below applies.

- Existing keywords: the choice is the user's. You may show evidence on a metric and window the user
  agreed to: net ROAS by keyword (`cohort-roas.md`), or observed cost per paying user as in
  "Choosing the target" below. Never rank keywords by a score of your own. When the user does not
  know which ones, "When the user does not know which keywords" below applies.
- New terms have three sources, and the pools of the first are built from US data (see "When the
  country is not the US"):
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
3. Propose the eligible ones as one group: the count, then each keyword with its match type,
   `default_cap` and `suggested_start_bid`. Both are in the account currency. The suggested start bid
   is 55 % of the cap and is only a hint: enrolling writes no bid. Each eligible keyword also carries
   `economics_source`, the data it would stand on: `country` (the country's own data) or
   `app_average` (the country has too little data of its own, so the numbers are the app's average
   over all countries, reduced by a safety factor). Name the `app_average` keywords as a separate
   group: their bid cap is the user's decision, and `default_cap` is only the recommended value
   (`keyword-autopilot-launch.md`).
4. List the keywords that are not eligible, each with its `reason`, in the words of "Campaign checks
   before enrollment".
5. Name the company limit before the user confirms: 50000 connected keywords by default, which
   Adapty can raise for a company. A `company_limit_reached` line carries `company_limit` and
   `company_connected`, so say how many places are free. When not everything fits, the places go to
   the keywords with the highest spend over the last 28 days; say so, and let the user choose a
   smaller group instead if they prefer.
6. The user confirms the group or edits it. With many keywords, give the count and let the user
   choose all or a part. Name no batch size of your own.

`eligible: true` is not a guarantee: enrollment also checks write access to the campaign's
organization, and the refusals below still apply. Never rank the keywords by a score of your own and
never add keywords the user did not choose.

## Campaign checks before enrollment

Check the campaign of every keyword and every campaign before anything is connected. Do not wait for
a refusal. `eligibility` and `candidates` return the reasons below; `asa campaigns get` shows the
campaign itself. Give every refusal in three parts: the reason, what the user can do, and what fits
instead.

| Reason | Where it shows | What you tell the user | What fits instead |
|---|---|---|---|
| `maximize_conversions` | keyword `eligibility`; budget `skipped_unsupported_setup` | In this campaign Apple sets the bids, so the autopilot has no bid to manage | Keywords of campaigns on Manage Bids; name them |
| `not_search_results` | keyword `eligibility`; budget `skipped_unsupported_setup` | This campaign is not shown in Search results, so it has no keywords to manage | Campaigns shown in Search results |
| `multi_country` | keyword `eligibility`, whatever country is passed; budget `skipped_multi_country` | A keyword has one bid for all countries, and the target is counted for one country | Split the countries into separate campaigns, or take a one-country campaign |
| no type | budget `skipped_unsupported_type`, empty `campaign_type` | The budget part does not know what role this campaign has, so it leaves its budget alone | Set the type, see "Campaign type" |
| Brand, Discovery, Custom | budget `skipped_unsupported_type` | The budget of these campaigns follows other rules, so it is not moved | Their keywords can still be managed |
| fewer than two eligible campaigns in the app and country | `eligible_campaign_count` in `candidates` | Budget moves from one campaign to another; one campaign has nowhere to give or take | Keywords can be managed now; budgets when a second campaign fits |

Never say a campaign "will be accepted"; say what you checked. A campaign that passes still meets the
data thresholds below.

Counting eligible campaigns: the budget part needs at least two eligible campaigns, counted per app
and country as the `candidates` row gives it (`eligible_campaign_count`, the campaigns with
`eligible: true`). Fewer than two: do not offer the budget part, and say why. Connecting the budget
part connects the whole company, not chosen campaigns; name the campaigns that will be managed and
the ones skipped, each with its reason, before the user decides.

Search Match and a CPA cap are warnings, not refusals. Tell the user before connecting:

- Search Match on in an ad group sends part of the spend to search terms that are not among the
  keywords, so the numbers behind a keyword's bid are partial.
- A CPA cap cuts impressions whatever the bid is, so a bid change may show no effect. Advise taking it
  off before the autopilot works on that ad group.
- No money is lost to the cap itself (Apple Ads charges per tap, not per bid); traffic is. The
  autopilot may read missing impressions as missing demand.

If the user keeps both, take the keywords and keep the warning in the output.

## Mixed roles

A campaign that mixes roles blurs the numbers the autopilot decides on; see `../apple-ads-basics.md`.
`candidates` marks such a campaign with `mixed_roles`; `mixed_roles_reasons` lists `search_match`
(an ad group with Search Match on) and `broad_keywords` (active broad match keywords). The mark
changes no eligibility: it is a warning.

- At launch, name every marked campaign and its reasons, and let the user decide: keep it, or move
  the broad keywords and Search Match into a separate Discovery campaign.
- When the user wants to add broad match keywords or switch on Search Match in a campaign that has
  its budget on the autopilot, warn that the campaign becomes mixed, propose a separate Discovery
  campaign, and add them to the campaign only on the user's word.
- Check again at each review (`autopilot-review.md`).

## Campaign type

The type label (Brand, Generic, Competitor, Discovery, Custom, Max Conversions) is Adapty's own and
is empty for most campaigns. The budget part manages only Generic and Competitor. Do not skip empty
ones silently:

1. Name every campaign without a type, one by one, with the reason: "12 campaigns not taken: type
   not set" is the minimum, with their names.
2. Settle what can be settled exactly: Maximize Conversions by the bid strategy; Discovery when the
   campaign has an ad group with Search Match and no keywords; Brand when the keywords match the
   app's own brand names.
3. For the rest, propose Generic or Competitor from the keywords (competitor names against feature
   and category words) and ask. Outside the US the pools are US-based: they can still help tell
   competitor brand names from feature and category words. Ask the user, and do not guess.
4. Never set a type on your own: a wrong type makes the autopilot move money. The user confirms;
   then the write is `asa campaigns update --campaign-type`, handed over with its own yes. It is not
   sent to Apple. The campaign counts from the next Monday review.
5. If the proposed type and the type the user confirms differ in a soft way (you proposed Generic,
   the user says Competitor), warn once and accept the user's word.
6. Brand, Discovery and Custom get no budget moves; say the reason. If the campaign is really
   Generic or Competitor, the user changes the type. If the user insists after the warning, change
   the type and take the campaign.

## When no campaign fits

When nothing passes (all on Maximize Conversions, several countries, no type the user wants to
confirm) or the account has no campaigns, the agent can create campaigns by role with
`asa campaigns bulk-create`. It is a write with its own plan and yes, outside this check. Say plainly
what it means before the user agrees:

- Budget decisions on new campaigns take longer: a new campaign enters the budget calculation no
  earlier than the first Monday review 10 days after it starts, and budget moves begin after it has
  6 paying users.
- The structure, one campaign per role and country, as the dashboard setup builds it: Generic,
  Competitor, Brand and Discovery. Propose all four by default and leave out only a role the country
  already has a running campaign for; name the one you leave out and why. Generic and Competitor
  always go in separate campaigns. In Competitor, one ad group per competitor. In
  Generic, split the keywords by meaning into three ad groups, all exact match: High Intent, Mid
  Intent and Category. No broad match outside Discovery: an active broad match keyword makes a
  Generic or Competitor campaign mixed (`mixed_roles` with `broad_keywords` in `candidates`). Set the
  type on each campaign in the same structure.
- Discovery has two ad groups: one with Search Match on and no keywords, and one with Search Match
  off and broad match keywords (the dashboard setup uses up to 15 high-intent generic terms; with no
  such terms, only the Search Match ad group is created). At campaign level it also gets every
  keyword of the Brand, Generic and Competitor campaigns of the same country as an exact match
  negative keyword: those in the structure being created and those the app already has there. This
  way Discovery does not compete with the campaigns that already bid on these terms and spends only
  on search terms nobody bids on yet. A term can be a broad match keyword and an exact match
  negative keyword in Discovery at once, and that is right: the exact query goes to the campaign
  that owns the keyword, Discovery keeps the variations. The negative keywords go in the same
  structure. They are a write to the account like the rest, so the plan shows their count and the
  campaigns they come from before the yes.
- Separate campaigns give the budget at least two to move between and keep the roles apart.
- Competitor keywords from the user's own list: from one name, at most three keywords (the name
  itself, joined or spelled apart, and with "app"), exact match, no typos and no translations.
  Show the list to the user before creating anything. When unsure about a name, ask for the app's
  App Store link.
- Check duplicates first: compare the list with the keywords the app already has in that country
  (`asa keywords duplicates`, `asa keywords list`; over MCP there is no duplicates tool, so compare
  against `asa_keywords_list` filtered by the app). For each match, name the campaign that holds it
  and offer: do not create it (the default), move it (create in the new campaign and pause the old
  one), or create it anyway.
- New keywords are not on the autopilot yet. They go to `keyword-autopilot-launch.md` after they
  sync.

### The structure to send

`asa campaigns bulk-create --file` and `asa_campaigns_bulk_create` (`structure`) take one JSON body.
The shape below creates a Generic and a Discovery campaign for one app and country; Competitor and
Brand follow the Generic pattern. Rules the server enforces:

- The organization goes once at the top: `campaign_group_internal_id` (the `internal_id` UUID from
  the organizations list) or `campaign_group_id` (Apple's numeric id).
- Every new ad group needs `start_time` (`YYYY-MM-DDTHH:MM:SS`); without it the call is refused
  with 422 and nothing is created.
- Amounts are objects: `{"amount": "1.20", "currency": "USD"}`, in the account currency.
- `campaign_type` goes in the campaign `payload`; it is an Adapty label, not sent to Apple.
- Create the campaign `PAUSED` unless the user asked to start spending at once.
- A keyword bid: the suggested start bid from the eligibility check when the app has Adapty data,
  otherwise the ad group default bid the user agreed to.

```json
{
  "campaign_group_internal_id": "<organization internal_id>",
  "campaigns": [
    {
      "payload": {
        "name": "<App>_US_Generic",
        "adam_id": 123456789,
        "countries_or_regions": ["US"],
        "daily_budget_amount": {"amount": "50", "currency": "USD"},
        "ad_channel_type": "SEARCH",
        "billing_event": "TAPS",
        "supply_sources": ["APPSTORE_SEARCH_RESULTS"],
        "bidding_strategy": "MANUAL_CPT",
        "status": "PAUSED",
        "campaign_type": "Generic"
      },
      "ad_groups": [
        {
          "payload": {"name": "High Intent", "start_time": "2026-12-04T00:00:00", "pricing_model": "CPC",
                      "default_bid_amount": {"amount": "1", "currency": "USD"},
                      "automated_keywords_opt_in": false, "status": "ENABLED"},
          "keywords": [{"text": "<term>", "match_type": "EXACT", "bid_amount": {"amount": "1", "currency": "USD"}}]
        },
        {"payload": {"name": "Mid Intent", "...": "same fields"}, "keywords": ["...EXACT only"]},
        {"payload": {"name": "Category", "...": "same fields"}, "keywords": ["...EXACT only"]}
      ]
    },
    {
      "payload": {"name": "<App>_US_Discovery", "...": "same fields as Generic", "campaign_type": "Discovery"},
      "negative_keywords": [{"text": "<every Brand, Generic and Competitor term of US>", "match_type": "EXACT"}],
      "ad_groups": [
        {"payload": {"name": "Search Match", "start_time": "2026-12-04T00:00:00", "pricing_model": "CPC",
                     "default_bid_amount": {"amount": "1", "currency": "USD"},
                     "automated_keywords_opt_in": true, "status": "ENABLED"}},
        {"payload": {"name": "Broad", "...": "same fields, automated_keywords_opt_in false"},
         "keywords": [{"text": "<up to 15 generic terms>", "match_type": "BROAD", "bid_amount": {"amount": "1", "currency": "USD"}}]}
      ]
    }
  ]
}
```

The `"..."` entries stand for the repeated fields; send them in full. After the call, read the
operation until `success`, `partial` or `failed` and report failures by object.

## When the country is not the US

The generic and competitor pools are built per app from US data, not per country. Asked for another
country, they answer with nothing, and that is not a finding. Read the US rows of the app instead
(`asa keywords recommend`, country set to US). One read serves every country of the app: do not
repeat it per country.

Offer these terms like any other suggestions and do not open with where they were collected. The
user picks what fits their market and leaves the rest. In a country whose storefront language is not
English, many of them may not fit; that is the user's call, not a reason to hold the list back. The
hint fields on these rows (`popularity`, `median_organic_rank`, `relevance_tier`, `score`) are US
values: outside the US do not quote them to the user as values for this country. They may order your
own shortlist. If the user asks where the terms or the numbers come from, say plainly that they were
collected for the US storefront.

The terms come together with:

- the user's own list of terms and competitor names;
- search terms of the user's campaigns in this country (`asa search-terms list`,
  `search-term-harvesting.md`);
- the app's own brand terms, which can be suggested for the campaign's own country.

The user picks from the whole list, and nothing is added before their yes. The autopilot itself works in any country that passes the data thresholds below.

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
4. Countries: the campaign must target one country; see "Campaign checks before enrollment". A
   campaign without a country needs one named, and a named country is not checked against the
   campaign. Verify it yourself.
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
- 422, country missing: a campaign without a country needs one named country.
- 422, app not linked: the app is not linked to Adapty data. Ask the user whether the app is
  connected in Adapty. Nothing bypasses this check.
- 422, not enough funnel data: see "Data thresholds". A target or cap does not help.
- 422, company limit: the company already has its limit of connected keywords.
- 422, disabled: the keyword part is switched off for the company. `asa keyword-autopilot status`
  shows it; switching it on is a separate write, with its own confirmation.

## Data thresholds

Say them in these words, not as field names:

- Keywords and budgets: the app must be linked to Adapty, and the country needs at least 50 installs
  of the app over the last 180 days, counted by Adapty from all sources, not only Apple Ads, with a
  funnel that is not empty (installs, trials, payments). Fewer than 50: the budget of that country is
  not managed. A keyword of such a country is still eligible when the app as a whole has enough data:
  it stands on `app_average` and needs the user's cap. Only when the app's average is not usable
  either is the keyword refused as `economics_unavailable`; then the user's own install-to-trial and
  trial-to-paid shares for the country, plus a cap, can still enroll it
  (`keyword-autopilot-launch.md`).
- Budgets only: at least 30 paying users in the country over the same 180 days.
- Budgets: the campaign needs a daily budget and spend in one country over the last 28 days.
- A row of `candidates` without an estimate says why in `target_cpp_reason`: `economics_unavailable`,
  `no_funnel`, `thin_cohort`, `c_revised`. Put it in plain words and name the countries where data
  exists.

## Keyword checks: what to ask the user or Adapty

- The mode of the keyword part: Preview and Live are per app and a company can mix both. Read
  `asa keyword-autopilot status` (`enabled`, `apps` with `adam_id` and `mode`, `live_available`) and
  tell the user in plain words the mode of the app in scope, not the company `dry_run` / `mode`, which
  read Live when any app is Live. An app reads `dry_run` while the part is off or `live_available` is
  false, whatever is stored. In Preview an enrollment changes nothing in Apple Ads. A new app starts
  in Preview and the user switches each app to Live later, themselves; see `keyword-autopilot-launch.md`.
- Who owns the bids of these keywords from now on; see `autopilot-tuning.md` for manual changes.

## Budget checks

1. `asa budget-autopilot status`: is the company connected (`enrolled`)? A company that is not
   connected shows `enrolled: false`. Connecting it (`asa budget-autopilot enroll`) is a write handed
   over to `budget-autopilot-launch.md`, after the user's confirmation: always dry run, every app in
   Preview. Say that this connects the whole company.
2. Read `enabled`, `apps` (`adam_id`, `mode`) and `live_available`. While the part is off or
   `live_available` is false every app reads `dry_run`, so conclude nothing about a stored Live from
   it, and read an app's mode from `apps`, not from the company `mode`. Live cannot be chosen while
   `live_available` is false.
3. Read `asa budget-autopilot fronts` and `asa budget-autopilot decisions` to say which campaigns are
   managed and which are skipped, and why. Rows of `fronts` with `status: null` carry one of these
   `skip_kind` values: `skipped_no_economics`, `skipped_c_revised`, `skipped_no_data`. These appear
   only as entries of the `decisions` feed, never as a row state: `skipped_multi_country`,
   `skipped_locked`, `skipped_ab_test`, `skipped_data_stale`, `skipped_invalid_state`,
   `skipped_budget_changed`. The decision text gives the reason; do not guess one.
4. The target is the client's to set: `asa budget-autopilot set-target` stores the client's own target
   for one app and country, and `asa budget-autopilot reset-target` returns it to the estimate. It is one
   target for both parts: enrolled keywords of that app and country move toward it from their next
   check, budgets from the next weekly review; neither writes a budget by itself. Pass `--currency` as
   `candidates` shows it on the row; any other currency is refused. The company must be connected
   first (otherwise 404, and `enroll` comes first). The writes belong to `budget-autopilot-launch.md`
   and `autopilot-tuning.md`, each with its own yes; here you only get the number agreed.

## Choosing the target

The target cost per paying user is in the currency of the Apple Ads account, as is every number
below. Ask the user for their own number first. Their own number is always accepted, whatever the
options say.

When the user has none, or wants to see options, run `asa budget-autopilot candidates` once. It is
slow (up to 45 seconds) and has its own request budget ("Request budgets" in the reference): do not
poll or repeat it. Take the row of the app and country. Two numbers come from it:

- current cost: `cpp`, what a paying user costs now, over the 28 mature days that end at
  `data_complete_through`;
- payback: `target_cpp`, the estimate. It is what a paying user brings in over 180 days, from the
  user's Adapty revenue data, and it is what the budget part uses when the client has set no
  target. `client_target_cpp` is the client's own target when one is set.

When `target_cpp` is `null`, say the reason from `target_cpp_reason` in plain words, show the
current cost as a reference, and ask for a number.

Offer the options in terms of the current cost, one line each, with the number, what is behind it,
what the autopilot does at that level, and the 180-day ROAS (payback ÷ target):

- as now: the current cost. Recommend it first.
- cautious: below the current cost, down to payback. Pays no more than a paying user returns.
- balanced: between the current cost and payback (the geometric mean of the two).
- growth: above the current cost, up to payback.

Three numbers exist (current cost, payback, the middle), so show three options plus the client's own.
A client who pays more than a paying user returns gets cautious and balanced, not growth. A client
who pays less gets balanced and growth, not cautious. Say in one sentence which option is missing
and why. If an option is above payback, mark it: payback takes longer than 180 days.

For every option, name its two thresholds: bids are cut when the current cost is above 1.15 times
the target, and most keywords go to pause above 2 times. Show the numbers.

When the user names a ROAS instead, convert it. Target = payback ÷ ROAS, with ROAS as a ratio
(150 % is 1.5). Name the result in the account currency and ask for a yes. A ROAS below 100 %
means a target above payback: say that payback takes longer than 180 days. Apple's own target CPA
is a cost per install, not per paying user; do not convert it.

Check any target the user names or confirms against the current cost, then warn, never refuse:

- gap up to 1.15 times (current cost ÷ target): no remark;
- from 1.15 to 2 times: warn that bids will be cut;
- above 2 times: warn that most keywords will go to pause and the budgets of the campaigns start to
  shrink.

If the user insists after the warning, take their number. The first decisions show in Preview before
anything reaches Apple Ads.

Move in steps. When the gap is large, offer to approach the target in steps of at most 15 %, one
step every two to four weeks. A target change of 15 % or more makes the campaigns of that app and
country skip one weekly review before the new target counts. A keyword's target at enrollment
is used only while the app and country has no client target; changing targets afterwards is
`autopilot-tuning.md`. Keywords already move at most 15 % per check on their own.

Never treat a target as set until the user has given or confirmed it. Show the current cost with its
dates and currency, labelled as an observed average. For `asa metrics`, pick a window that ended long
enough ago for payments to have arrived; a young window overstates it (the maturity gate in
`bid-optimization.md`).

The bid cap: `asa keyword-autopilot eligibility` with the target returns `default_cap` per keyword,
the cap the autopilot would compute. Show it in the proposal. A different cap is the user's own
number. For a keyword on `app_average` (see `economics_source`) the cap is always the user's
decision: show `default_cap` as the recommended cap, say why (the country has too little data of its
own), and take the user's number; never choose it for them. The cap limits the autopilot's raises while a keyword ramps up and is tested; a keyword
that proves itself may later be bid above it.

A bid above the cap: enrolling changes nothing. The autopilot cuts a bid only when the price actually
paid per tap in the current period is above the cap, and then sets it to 95 % of the cap (only if
that is lower than the current bid). Read the keyword's recent cost per tap (`avg_cpt` from
`asa metrics --entity keyword`, over a window the user agreed to) and compare it with the cap. Say in
advance which case applies, with the numbers: the cost per tap is above the cap, so the first move
lowers the bid to 95 % of the cap; or the bid is above the cap but the cost per tap is not, so the bid
stays until that changes. In the first case give the user two paths: a higher cap of their own, or
leave the first cut (`keyword-autopilot-launch.md`). Promise nothing about results.

## Classify

| Category | Meaning |
|---|---|
| `ready` | Every check you can run passed and the user gave or confirmed the target, and supplied country and bid owner |
| `blocked` | A named reason stops it: already enrolled, conflicting automation, Maximize Conversions, outside Search results, several countries, no Adapty access |
| `needs_user_input` | A target the user has not yet given or confirmed, country, currency, a campaign type, an answer on A/B tests or bid ownership, or a decision on an inactive keyword or paused ad group is missing |
| `unknown_until_enrollment` | The remaining gates (data link, funnel data, disabled engine, company limit) show only in the answer |

`ready` means "nothing I can read stands in the way", never "will be accepted". Warnings (Search
Match, CPA cap, mixed roles) do not change the category; list them next to the line.

## Output

Return the four categories as separate lists, one line per keyword or campaign with its reason, then
the warnings, then the open inputs, then one handover line naming the launch playbook. State the
currency next to every number. Propose no write without naming its yes. Terms that are not keywords
yet go in a separate list, each with the playbook that adds it; they get no category.

## Example

```text
blocked: KW-17 "photo editor": an active rule changes bids on the same ad group. The user stops
the rule or keeps the keyword off autopilot.
blocked: KW-19 "scan app": campaign runs on Maximize Conversions, so Apple sets the bids. Keywords of
campaigns on Manage Bids fit instead: "PDF Generic US", "PDF Competitor US".
needs_user_input: KW-18 "pdf editor": ad group paused in Apple Ads; the user decides first.
needs_user_input: campaign "Main" has no type. It looks like Generic (category words). Is that right?
needs_user_input: KW-22 "scan pdf": no target yet. For this app and country (EUR account): current
cost 17.80 EUR per paying user, 28 mature days ending 2025-10-15; payback 21.40 EUR over 180 days.
Options: as now 17.80 EUR (ROAS 120 %), balanced 19.50 EUR, growth 21.40 EUR; cautious does not
apply because you pay less than a paying user returns. Or give your own number.
warning: ad group "Broad" has Search Match on; campaign "Main" is marked mixed (search_match).
unknown_until_enrollment: KW-25: app link and funnel data show only in the enrollment answer.
```

## Failure modes

- Telling the user a keyword "will be accepted": three gates are visible only in the answer.
- Calling a rule-based automation harmless, or the autopilot a protection against it.
- Presenting a recommended term as one that will pay back, or treating a term that is not yet a
  keyword as enrollable.
- Setting a campaign type, a target or a structure without the user's yes.
- Filtering the suggester by a country it has no pools for and reading the empty answer as "no
  suggestions"; quoting US popularity or rank numbers as numbers of another country; offering a
  target without its source.
- Naming a result of a target: a target is a rule for decisions, not a forecast.

## Related playbooks

- Enroll the ready keywords → `keyword-autopilot-launch.md`.
- Turn on the budget part, set its target → `budget-autopilot-launch.md`.
- Check what the autopilot did → `autopilot-review.md`.
- Change or stop an enrolled keyword or campaign, change a target → `autopilot-tuning.md`.
- Which existing keywords already bring paying users → `cohort-roas.md`.
- Terms competitors appear on → `keyword-opportunity.md`.
- Real search terms the account already matched → `search-term-harvesting.md`.
- Apple Ads background → `../apple-ads-basics.md`.
