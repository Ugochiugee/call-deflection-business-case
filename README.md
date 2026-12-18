# Call Deflection Business Case: Banking Contact Centre

Which client contact reasons could move from the contact centre to digital self-service, and what is it worth?

![Savings by theme](savings_by_theme.png)

## Key findings (base case, 1M calls a year)
- About **29% of in-scope contacts** could be handled digitally
- **286,000 calls deflected**, **32,700 agent hours freed (about 22 agents)**, **$2.35M saved per year**
- Range: **$1.18M to $3.53M** across scenarios
- **Top opportunity: Disputes & refunds ($733K).** Most dispute calls are status checks. Recommended first initiative: an in-app dispute status tracker.

## How it works
1. Banking77 dataset (13,083 banking customer queries, 77 reasons)
2. Removed reasons with no Canadian bank equivalent
3. Grouped into 8 business themes
4. Rated deflectability from 5 years of frontline fraud and dispute experience
5. Savings model: deflected calls x handle time x cost per minute
6. Conservative, base and optimistic scenarios
7. KPIs, guardrails and a Day 2 tracking plan

## Limitations
Banking77 is balanced by design, so it shows the mix of reasons, not real call volumes. Deflection rates and costs are stated assumptions to be replaced with real contact centre data.

Full analysis in `call_deflection_business_case.ipynb`.
