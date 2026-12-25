# Blueprint

## What is it?

Petti turns a box of old family papers into a bank claim that is ready to review. You photograph old
passbooks and deposit receipts. Petti lists the money that may be waiting, works out which bank holds
it today, and drafts the claim form with a list of missing papers.

## Why this idea?

₹98,073 crore of bank deposits lay unclaimed on 31 January 2026. Often the clue is already at home,
in an old passbook, but the bank has since merged, the name is spelled differently, or the family does
not know which papers to bring. Searching is already possible on official portals. Getting from an old
paper to a complete claim is still left to the family.

## Which track?

Save More Money. This is money the family already saved and lost track of.

## A rough sketch

![Rough sketch of Petti](sketch.svg)

## Claim rules covered first

From RBI's [2025 directions on claims for deceased customers][rbi], since consolidated into its
Responsible Business Conduct Directions, 2025:

| Situation | Route |
|---|---|
| Account has a nominee or survivor | Simple claim. The bank must not insist on a succession certificate |
| No nominee, up to the threshold | Simplified claim. No third-party surety |
| No nominee, above the threshold | More legal documents needed |

The threshold is ₹15 lakh, or ₹5 lakh for co-operative banks. A bank may set a higher limit.

## Scope

**In:** bank passbooks and fixed deposit receipts, in English, Tamil and Hindi.

**Out for now:** insurance, provident fund, shares, disputed claims, and automatic searching of
official portals.

## How it will be tested

About 40 made-up papers with known answers. We will publish how many fields were read correctly, how
many name matches were right, and how often Petti asked instead of guessing.

[rbi]: https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=12901
