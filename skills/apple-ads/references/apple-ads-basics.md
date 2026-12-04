---
title: Apple Ads basics for the autopilot
intent: agent needs Apple Ads background before it explains the autopilot, checks a campaign, or tells the user why a campaign is not taken
kind: reference
risk: read-only
requires: { cli: ">=0.34.0", subscription: false }
uses: []
time: ~3 min
---

# Apple Ads basics for the autopilot

Background only. It holds no command syntax and no decisions; the playbooks decide, the synced
command reference gives the syntax. Read it before you explain the autopilot or refuse a campaign.

## Account hierarchy

An organization holds campaigns. A campaign sets the app, the countries or regions, the ad
placement, the daily budget and the bid strategy. A campaign holds ad groups. An ad group holds
keywords (and negative keywords), a default max CPT bid, Search Match and audience settings, and the
ads. A keyword has its own max CPT bid; without one the ad group's default bid applies. The
daily budget belongs to the campaign, so every ad group and keyword in it shares one budget.

Advertisers pay per tap (cost per tap, CPT). The max CPT bid is a ceiling; the real price of a tap
can be lower.

## Ad placements

A campaign is shown in one or more places: Search results, Search tab, Today tab, Product pages.
Keywords and keyword bids exist only in Search results. In the other places the ad group has only a
bid and audience settings. The autopilot moves keyword bids and campaign budgets, so it works only
with campaigns shown in Search results. A campaign that is not shown there has no keywords to
manage; say so plainly.

## Bid strategies

- Manage Bids: manual bids. Every keyword has its own max CPT bid, or inherits the ad group's.
  The keyword part of the autopilot changes these bids.
- Maximize Conversions: Apple sets the bid for every search term itself. The campaign gets an
  automated ad group with Search Match that cannot be switched off. Keywords can exist only in an
  extra ad group and carry no bid of their own.

A campaign on Maximize Conversions is not managed: its keywords have no bid to move, and Apple, not
the autopilot, decides what is bid. Its budget is left alone too. Tell the user this is a limit of
the strategy, not a fault of the campaign, and point to campaigns on Manage Bids.

## Campaign roles

Apple advises keeping each role in its own campaign. Adapty uses these roles as the campaign type
label (see the last section).

| Role | What it is for | What the autopilot does |
|---|---|---|
| Brand | The app's and company's own names, exact match | Moves keyword bids. Does not move the budget: it is limited by demand for the brand, not by bids |
| Generic | The app's category and features, exact match (Apple calls it Category) | Moves keyword bids and the budget |
| Competitor | Names of similar apps, exact match | Moves keyword bids and the budget |
| Discovery | Finds new search terms: an ad group of broad match keywords and one empty ad group with Search Match; the keywords of the country's other campaigns are exact match negative keywords at campaign level | Moves keyword bids. Does not move the budget: it is a fixed share set apart for research |
| Custom | A campaign that fits none of the roles, often a mix | Moves keyword bids. Does not move the budget by default; if the campaign is really Generic or Competitor, the user changes its type |

Budget moves go between pairs of campaigns, so the budget part needs at least two eligible campaigns, counted per app and country as the
`candidates` row gives it. Connecting the budget part connects the whole company.
The usual cycle: a good search term found in Discovery is added as an exact match keyword to
Brand, Generic or Competitor, and as an exact match negative keyword in Discovery.

## Clean and mixed campaigns

A clean campaign holds one role, one country, exact match keywords, Search Match off. One budget
and one target then describe keywords of one kind.

A mixed campaign breaks that. Typical signs:

- Search Match on next to exact match keywords: part of the spend goes to search terms that are
  not among the keywords.
- Broad match keywords in a campaign built on exact match.
- Ad groups of different roles in one campaign: they share one budget, so a budget move shifts all
  roles together.
- Several countries in one campaign: one bid and one budget for markets with different costs.
- A CPA cap in an ad group: it cuts impressions whatever the bid is, so the effect of a bid is not
  visible.

Why it matters: the autopilot decides on spend, installs and paying users it can attribute to a
keyword or a campaign. In a mixed campaign those numbers blend different intents, so a bid or a
budget move can answer the wrong question. Mixing is a warning, not a refusal, except where a
backend check refuses (Maximize Conversions, outside Search results, several countries for
keywords).

## Match types and Search Match

Exact match shows the ad for the keyword itself. Broad match also shows it for related searches,
so it brings wider and less predictable traffic. A new keyword in Apple Ads
defaults to broad match. Search Match is an ad group setting: Apple matches the ad to searches that
are not among the keywords at all. Main traffic should come from exact match; broad match and
Search Match belong in a Discovery campaign with a moderate bid.

## The campaign type label of Adapty

The campaign type (Brand, Generic, Competitor, Discovery, Custom, Max Conversions) is a label that
Adapty keeps. Apple does not have it, and it is empty for most campaigns until someone sets it. It
is set with `asa campaigns update --campaign-type` (or at creation) and is never sent to Apple.
It is not the Apple ad channel type (`--ad-channel-type`), which is a different field.

The budget part reads the label: only Generic and Competitor campaigns are managed; an empty label
is skipped until it is set. Nothing checks the label against what the campaign holds afterwards, so
the agent checks it and proposes a type, and the user confirms.
