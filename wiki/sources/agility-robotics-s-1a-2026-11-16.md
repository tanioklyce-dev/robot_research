---
title: "Agility Robotics, Inc. — Form S-1/A, Amendment No. 1 (SEC, filed 2026-11-16)"
type: source
url: https://www.sec.gov/Archives/edgar/data/0002074973/000121390026120832/ea0312345-s1a1_agility.htm
filing_url: https://www.sec.gov/Archives/edgar/data/0002074973/000121390026120832/ea0312345-s1a1_agility.htm
drift_check: "not re-checkable: sec.gov blocks undeclared automated clients, and declaring one means personal contact details in the User-Agent; no local copy exists (2026-11-22)"
author: Agility Robotics, Inc. (formerly Churchill Capital Corp XI)
published: 2026-11-16
ingested: 2026-11-22
venue: "SEC EDGAR — Form S-1/A, Registration No. 333-299960, accession 0001213900-26-120832, CIK 0002074973"
format: "SEC registration statement (resale of holder shares and warrant shares). Read through a fetch tool in windows; partial read, no raw capture. See Provenance."
tags: [agility-robotics, digit, digit-5, sec-filing, s-1, financials, stock-based-compensation, robot-as-a-service, backlog, amazon, nvidia, foxconn, softbank, schaeffler, dcvc, gxo, mercado-libre, robofab, safety-standards, iso-25785, nrtl, primary-source, industry, capital]
---

# Agility Robotics Form S-1/A (filed 2026-11-16)

> [!warning] Provenance: a primary, partially read, with no local copy
> sec.gov refuses scripted downloads, so this filing was read through a fetch tool in roughly 40,000-character windows and **there is no file in `raw/` and no fingerprint**. Of about 427,000 characters:
> - **Read verbatim:** the cover and offering summary, Recent Developments, MD&A (nine-month results, liquidity), Business, the beneficial-ownership table, and the start of Selling Securityholders.
> - **Read only as a tool summary** (lower confidence, marked *summary only* below): most of Risk Factors.
> - **Not read:** the last ~27,000 characters, the pro forma section and any financial-statement pages. **Full-year 2025 and 2024 figures were not seen.**
>
> The **definitive proxy statement/prospectus** for the merger (Form 424B3, accession 0001213900-26-109058, filed 2026-10-13, about 19 MB) could not be opened at all: it exceeds the fetch tool's size limit. **Update, same day:** a hand-downloaded copy of that proxy has since been [ingested](agility-churchill-xi-proxy-prospectus-424b3.md); it supplies the unit economics, full-year results and the "one customer" risk factor verbatim. The original S-1 (filed 2026-11-10) registers the PIPE shares and was read only as far as its definitions.

## Summary

Twelve days after listing, [Agility Robotics](../entities/agility-robotics.md) filed to register shares held by pre-merger investors for resale. The filing is the first audited-company view of a humanoid maker's economics in this wiki. Three things in it change the picture drawn by the [listing release](agility-nasdaq-aglt-listing-press-release.md) and the [press coverage](motley-fool-agility-aglt-debut.md). The headline **$458.7M nine-month net loss is mostly non-cash stock compensation**; cash used in operations was **$131.6M**. The **$300M backlog is 1,000 [Digit 5](../entities/digit.md) robots under a three-year robot-as-a-service contract**, apparently with **one customer, who received warrants** that vest as robots are deployed. And the SPAC delivered far less than its trust held: **$164.1M from the trust and $201.0M from the PIPE**, for net proceeds of $334.1M.

## Key claims

**Results, nine months ended September 30** (MD&A, "Results of Operations"; $ thousands)

| | 2026 | 2025 |
|---|---|---|
| Total net sales | 361 | 1,739 |
| Cost of goods sold | 5,783 | 3,942 |
| SG&A | 194,728 | 34,274 |
| R&D | 244,746 | 62,472 |
| **Loss from operations** | **(444,896)** | **(98,949)** |
| Change in fair value of SAFEs | (15,118) | — |
| **Net loss** | **(458,702)** | **(97,661)** |
| Net cash used in operating activities | (131,640) | (70,358) |

- The jump in operating expense is "approximately **$286.4 million** of incremental stock-based compensation expense," from revaluing liability-classified awards (about $139.2M in SG&A and $146.8M in R&D).
- 2025 revenue included "one-time sales of Digit robots to **one investor**." The investor is not named.
- "We have used **$393.6 million** in operating activities since inception."
- Cash and equivalents at 2026-09-30: **$64.9M**, plus $7.1M restricted.

**The transaction** (Recent Developments)
- "Approximately **$164.1 million from CCXI's trust account** and **$201.0 million from the PIPE** financing," about $365.1M gross. With **$100M of SAFEs sold in July 2026**, about $465.1M, the release's figure.
- "**Net proceeds** from the transaction totaled **$334.1 million**." Two passages differ on whether that includes the SAFE money.
- PIPE: 20,102,500 shares at $10.00. DCVC is the one PIPE buyer named in the text read (1,000,000 shares). **Foxconn appears as a strategic investor; "led by Foxconn" was not found** in the text read.
- **242,089,880 shares** outstanding after closing; about 79% held by pre-merger Agility holders. 4,212,500 warrants at $11.50.

**Holders** (beneficial ownership as of 2026-11-04)
- DCVC entities **13.34%**; Amazon.com NV Investment Holdings **8.55%** (including an "Amazon Warrant"); Churchill Sponsor XI **6.03%**; Jonathan Hurst **5.22%**.
- Named strategic investors: "NVIDIA, Amazon, SoftBank, Schaeffler, ABICO Group and Foxconn." NVIDIA is under 5%.

**Deployment and orders** (Business)
- "Digit v4 is deployed or committed for deployment across **nine customer facilities** and has accumulated more than 65,000 hours of operation."
- Named commercial customers: "Schaeffler, GXO, Toyota Motor Manufacturing Canada and Mercado Libre." AGCO was not found. **Amazon is named as an investor and AWS partner, not as a customer.**
- "$300 million of committed multi-year orders for … Digit 5, subject to the satisfaction of certain contractual milestones, product features and/or specifications."
- "These orders relate to **1,000 Digit 5 robots under a three-year term RaaS contract**, which includes **warrants issued to the purchaser that vest proportionately as robots are deployed**."
- The orders are from **one customer**: *summary only* here, but verbatim in the [proxy](agility-churchill-xi-proxy-prospectus-424b3.md), which also calls it "a customer, also a related party." Termination rights were not found.
- No count of robots built, shipped or operating appears in the text read.

**Pricing and unit economics** (Business)
- RaaS "is generally structured at a discount to a customer's fully burdened labor cost."
- Planning assumption: about **$500,000 cumulative revenue per robot over a five-year life** under RaaS, about **$400,000** under ownership.
- Digit v4 bill of materials: "approximately **$125,000** per robot."
- A customer-adoption program carries "a program fee of approximately $500,000."
- **No Digit 5 list price** in the text read.

**Digit 5** (Business)
- Unveiled 2026-09-15. "Weighs 284 lb. (129 kg), stands 5' 11" (1.81 m)," reaches 2.2 m.
- Lifts up to 50 lb, against 35 lb for v4.
- "A new **90-minute runtime** battery system charges in just 9 minutes, giving Digit 5 a **10:1 run-to-charge ratio** (up from Digit v4's 2:1)."
- "Early access to Digit 5 is expected to begin in the **first half of 2027**, with increasing availability over the following six to nine months."
- Compute: NVIDIA IGX Thor with Halos Core. Digit 5 is "the inaugural humanoid launch partner" for [NVIDIA Halos](../entities/nvidia-halos.md) for Robotics.
- AI stack: "Agility owns the physical AI layer." It "combines learning from demonstration — including teleoperation, motion capture and simulated examples — with reinforcement learning." Agility Arc supports "teleoperation when required." No autonomy share is given.

**Safety**
- "Digit v4 deployments have passed OSHA recognized Nationally Recognized Testing Laboratory (NRTL) field evaluations."
- Digit 5 has a "purpose-built cooperative safety architecture." **No Digit 5 certification is claimed.**
- Risk factors name "ANSI/A3 R15.08 and under development like ANSI/A3 TR R15.108 and ISO 25785-1 humanoid-specific standards."
- The FORT Robotics arrangement is a memorandum of understanding, "terminable by either party on short notice."

**Company**
- RoboFab has "designed production capacity of up to 10,000 robots annually" and "is operating today." No current rate.
- About **393 full-time employees** at 2026-06-30.
- Auditor's 2024 and 2025 reports carried a **going-concern** paragraph; management says the doubt "has been alleviated" by the merger.
- **Material weaknesses** in internal control in four areas, including technical accounting for share-based compensation.

## Reading the numbers

Derivations from the filing's figures; none is stated in it.

- **Cash burn is about $14.6M a month** ($131.6M over nine months), not the ~$51M a month the net loss suggests. With $64.9M of cash at quarter end and $334.1M net from the deal, that is roughly **two years of runway at the current rate**, and less once Digit 5 production ramps. The SAFE ambiguity above moves this by a few months either way.
- **The trust lost most of its money.** Churchill XI's IPO was 41.4M units, about $414M at $10. Only $164.1M arrived, which implies **around 60% of public holders redeemed** rather than own Agility. The filing does not state a redemption figure.
- **The backlog prices a robot at about $100,000 a year.** $300M ÷ 1,000 robots ÷ 3 years. That matches the planning assumption exactly ($500,000 over five years), so the "$300M" is the company's standard RaaS rate times one large order, not evidence of a price premium.
- **Hardware payback is slow.** Against a v4 bill of materials of about $125,000, a robot earning $100,000 a year in subscription takes more than a year to cover parts alone, before assembly, deployment, support and the cost of the customer's warrants.
- **Charging arithmetic, corrected.** A 90-minute run and a 9-minute charge make a 99-minute cycle, so about 14.5 cycles and 21.8 running hours in a day. That is consistent with the release's "more than 20 hours." (This replaces an earlier estimate on this wiki of ~45 minutes per charge, made before the runtime was known.)
- **Market value.** 242.09M shares at the $5.85 close of 2026-11-20 is **$1.42B**, matching the quote widget on the [Motley Fool page](motley-fool-agility-aglt-debut.md).

> [!note] One customer, paid partly in equity
> If the *summary-only* reading is right, the entire Digit 5 backlog is a single counterparty who can walk if milestones are missed and who earns Agility equity for each robot it accepts. That is a design partner with an option, which is a reasonable way to launch a product and a weak basis for the phrase "more than $300 million in committed orders." The customer is not named in the text read.

## Entities mentioned

- [Agility Robotics](../entities/agility-robotics.md), [Digit](../entities/digit.md)
- [NVIDIA](../entities/nvidia.md), [NVIDIA Halos](../entities/nvidia-halos.md)
- Amazon, SoftBank, Schaeffler, ABICO Group, Foxconn, DCVC, GXO, Toyota Motor Manufacturing Canada, Mercado Libre, FORT Robotics, Churchill Capital Corp XI — no entity pages

## Concepts touched

- [Robot safety standards](../concepts/robotics/robot-safety-standards.md)
- [Imitation learning](../concepts/learning/imitation-learning.md) (the stated policy recipe: demonstration plus RL)
- [The Robot AI industry map](../syntheses/society/robot-ai-industry-map.md)

## Open questions

- ~~The proxy's projections.~~ [Ingested](agility-churchill-xi-proxy-prospectus-424b3.md): $8,500 a month, a $150,000 launch bill of materials, ~7,000 robots deployed by 2030.
- ~~Full-year 2025 and 2024 results~~ are in the [proxy](agility-churchill-xi-proxy-prospectus-424b3.md). The pro forma balance sheet is still unread.
- **Who is the 1,000-robot customer, and what are the milestones and exit rights?** Confirm "one customer" from the verbatim risk factor.
- **How many Digits exist?** Nine facilities and 65,000 hours, but no unit count.
- **Did Foxconn lead the PIPE?** The release says so; the text read does not show it.
- **How much of deployed operation is teleoperated?** The filing says the capability exists and gives no share.
