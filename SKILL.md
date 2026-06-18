---
name: "fastmoss-1688-playwright-sourcing"
description: "Fixed Google Chrome Playwright workflow for cross-border product research: inspect FastMoss demand first, then source and compare 1688 suppliers with human-like browsing. Use when the user provides a target country plus category, wants TikTok-friendly winning products, wants FastMoss product search and ranking analysis, wants 1688 sourcing and supplier comparison, or wants a repeatable shortlist that avoids overly heavy, fragile, seasonal, or risky products."
---

# FastMoss 1688 Playwright Sourcing

## Overview

Run a fixed two-stage workflow for cross-border ecommerce:

1. Validate product demand in FastMoss.
2. Source and compare suppliers on 1688.

Use desktop Google Chrome with Playwright in headed mode. Keep browsing human-like, especially on 1688.

## Start Condition

Start when the user gives a prompt in the form:

- `目标国 + 品类`

Examples:

- `美国 + 厨房收纳`
- `美国 + 宠物清洁`
- `英国 + 车载用品`

If the user omits either country or category, ask for the missing part before starting.

## Workflow

### 1. Launch Rules

- Use Playwright, headed mode, with desktop Google Chrome.
- Prefer a persistent browser profile so FastMoss and 1688 logins can survive across runs.
- Do not switch to Edge unless the user explicitly changes the requirement.
- Use human-like pacing:
  - move the mouse in steps
  - scroll before clicking
  - hover before important clicks
  - insert short random pauses

### 2. FastMoss Demand Scan

Confirm the target market first, then inspect all relevant FastMoss entry points below:

- product search
- sales ranking
- new products ranking
- hot promotion ranking
- video product ranking

For every relevant category and every entry point:

- inspect at least the first 2 pages
- do not stop at page 1

For each promising product:

- click into the FastMoss product detail page
- do not rely only on ranking cards

Record as many of these fields as FastMoss exposes:

- product name
- selling price
- 7-day sales or recent sales
- trend direction or trend change
- number of shops
- number of creators
- number of videos or video selling activity
- notable market signals from the detail page

Also extract:

- short-video selling angle
- likely content hooks
- hot keywords and search terms

Prefer products with obvious TikTok short-video hooks:

- pain point
- before/after
- convenience
- cleaning
- storage
- transformation
- hygiene
- visual reveal

Reject or downgrade products that are:

- too heavy
- easy to break
- strongly seasonal
- obvious IP or infringement risks
- weak on content angle

### 3. Candidate Selection

Select 10 trend or opportunity products from the FastMoss pass.

Apply these rules:

- prioritize products suitable for US TikTok short-video selling
- prefer strong visual demonstration potential
- prefer clear pain-point products
- keep categories reasonably spread out
- avoid too many near-duplicate variants

If the user provides a past selection list, exclude close repeats against that list.
If no historical list is available, still dedupe aggressively inside the current run and state that historical dedupe was limited to current context.

### 4. 1688 Sourcing Pass

For each selected product:

- use at least 2 different Chinese keywords on 1688
- inspect at least the first 2 pages for each keyword
- click into at least 2 to 3 product detail pages for comparison
- do not stop at the search results page

Focus on supplier-side checks:

- procurement price
- shipping cost or displayed freight
- repeat purchase rate
- whether one-piece dropshipping is supported
- whether one-piece minimum order is supported
- store good-review rate when available
- dispatch speed or fulfillment speed when available

After comparing multiple suppliers for one product, keep only 1 best 1688 source.

### 5. Human-Like 1688 Behavior

When browsing 1688:

- always use human-like Playwright actions
- avoid rapid page flipping
- avoid opening many tabs at once
- reuse a small number of tabs
- insert random pauses between searches, page turns, and detail opens
- let content load before extracting

### 6. Captcha and Verification

If FastMoss or 1688 shows any of the following, stop and ask the user to handle it:

- login page
- QR login
- slider captcha
- punish page
- verification wall

Resume only after the user confirms completion.

## Ranking Guidance

Rank final products by this order unless the user overrides it:

1. FastMoss demand strength
2. TikTok content friendliness
3. supplier quality on 1688
4. landed cost attractiveness
5. shipping and fulfillment quality

Prefer smaller, easier-to-ship items when demand quality is similar.

## Output

Use [references/report-format.md](references/report-format.md) when assembling the final response.

At minimum, the final answer should include:

- the 10 selected products from FastMoss
- why each was selected
- one best 1688 source for each product
- FastMoss demand notes
- 1688 pricing and supplier checks
- keywords and hot terms

If a run stops due to verification, clearly state:

- which site blocked progress
- which step was interrupted
- what the user needs to do
