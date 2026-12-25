# Petti

**Old family papers in. A claim you can file out.**

*Petti* (பெட்டி) is Tamil for "box": the steel box at home where the old passbooks and deposit
receipts are kept. Petti reads those papers, shows which money may still be waiting, and prepares
the claim for the family to review and sign.

Built for the Sarvam Year-End Hackathon 2026. Track: **Save More Money**.

> **Status: day 1, blueprint.** The design is ready and the build has started. Nothing below is
> finished until it is ticked in the build plan.

![Rough sketch of Petti](docs/sketch.svg)

## The problem

On 31 January 2026, ₹98,073 crore of unclaimed bank deposits was sitting in RBI's Depositor Education
and Awareness Fund ([Rajya Sabha reply, 11 August 2026][rs]). The money still belongs to the
depositors and their families.

The same reply lists RBI's possible reasons. Two of them are what Petti works on: families who do not
know the account exists, and families who cannot provide the papers the bank asks for.

## How it will work

1. **Photograph the papers.** Passbooks and fixed deposit receipts, in English, Tamil or Hindi.
2. **See the money map.** Bank, holder, amount and date for each paper, linked to the place on the
   page it was read from.
3. **Solve the puzzles.** Which bank holds the account after a merger? Are "S. Raman" and
   "Raman Subramanian" the same person? When Petti is unsure, it asks.
4. **Prepare the claim.** The right route under RBI's rules, the papers still missing, and a draft
   claim form to check and sign.

## Sarvam products

| Product | Job in Petti |
|---|---|
| Document AI | Reads the papers into fields, with a confidence score and page position |
| Sarvam Prism | Answers "same person?" with a probability, so unsure cases go to the user |
| Sarvam 105B | Explains the next step in simple language and drafts the letter |

Amounts, dates, bank mergers and RBI rules are handled by plain Python, not by a language model.

## What makes it different

Official portals such as [UDGAM](https://udgam.rbi.org.in/) already search for unclaimed deposits.
Petti does not replace them. It covers the steps around the search: working out what to search for
from old papers, and preparing the claim afterwards.

## Build plan

- [x] 25 Dec: blueprint and sketch
- [ ] 26 Dec: read passbooks and deposit receipts, money map
- [ ] 27 Dec: bank mergers, name matching, RBI claim rules
- [ ] 28 Dec: claim form, web page, accuracy test on sample papers
- [ ] 29 Dec: live link, demo video, results
- [ ] 30 Dec: submit

## Safety

- Sample papers are made up. Do not upload real documents to this prototype.
- Petti never asks for an OTP, PIN or password, and never files a claim by itself.
- It gives general guidance, not legal advice. The bank makes the final decision.

See [docs/blueprint.md](docs/blueprint.md) for the full blueprint.

[rs]: https://sansad.in/getFile/annex/271/AU2628_2792uG.pdf?source=pqars
