SEC Earnings-Quality Screen (Q3 2026)

The ultimate question for this analyis: which public companies actually turn revenue into profit, and where does reported profit fail to show up as cash?
 
I built this to get past the headline numbers. Net income is an accounting result. Operating cash flow is harder to dress up. When the two disagree, that gap is usually where the interesting story is.

Dashboard: Tableau Public: SEC Earnings Quality Q3 2026
Stack: SQL (SQLite / DB Browser), Tableau Public, SEC EDGAR Financial Statements Data Sets

Data and method

Source. SEC Financial Statements Data Sets, 2026 Q3 zip. I used the SUB, NUM, and TAG tables, which come to 6,516 filings and 3,905,397 individual XBRL facts.

Scope. 10-K and 10-K/A filings only. If a company filed an amendment, the latest filing wins for each tag, so amendments overwrite the originals.

Cleaned view. Everything runs off one view, company_financials, with one row per company. That's 373 companies (344 10-K filers plus the companies that only filed an amendment this quarter). 278 of them report nonzero revenue, and that's the base for the margin work.

Tag mapping. I did not go into the data with exact knowledge of the pre-sorting tags each companies used when reporting to SEC. Through a search I then found which tags where prominent in order to sort the data.

Revenue: Thw largest reported value across the contract-with-customer revenue tags and Revenues. The contract tag is far more common (113,901 facts vs. 51,296 for Revenues). Taking the MAX keeps me from double-counting companies that report both.
Profit: NetIncomeLoss
Operating cash flow: NetCashProvidedByUsedInOperatingActivities
Assets: Assets

Consolidated the numbers only. I was able to filter on segments IS NULL. My first sector run included segment-level rows, and it showed every division with a negative margin, one of them at -352%. Segment rows were getting mixed in with consolidated totals, so I took them out.

How margins are calculated. Sector and quartile margins are aggregate: total profit divided by total revenue, so they're weighted by dollars. I don't average company-level margins, because one tiny company with $50K of revenue and a $5M loss would drag the average all over the place.

December 2026 correction

I found a bug in the dedup logic and fixed it. A single 10-K contains facts for the current year and the prior comparison years, all under the same filing. My original view ordered by filing date only, so within one 10-K it could pick a stale year. Two examples:

Super Micro showed FY24 profit ($1.15B) instead of FY26 ($2.23B).
Microsoft's revenue showed FY24 ($245B) instead of FY26 ($332B).

The view now orders by filing date and then by period end date (ddate), so each company resolves to its latest fiscal year. Every finding below comes from the corrected view. A few conclusions changed because of it, and I call those out where they did.

Findings
1. Bigger companies are more profitable, and it holds at every step

I split the 278 revenue-reporting companies into revenue quartiles and calculated the aggregate margin for each:

Revenue quartile	Aggregate margin
Smallest	-789%
Q2	-20.4%
Q3	-0.6%
Largest	+14.7%

Only the largest quartile is profitable in aggregate. The -789% looks extreme, but it's just how the math works: a few very small companies post big losses against almost no revenue, and that blows out the dollar-weighted number. The takeaway is the direction, not the exact depth.

2. Sector margins vary a lot

Aggregate margins for SIC divisions with 10 or more companies:

Division	Margin	Companies
Business services	+34.7%	53
Instruments	+25.1%	17
Machinery	+24.8%	20
Chemicals / pharma	+12.7%	27
Food	-9.0%	10
Electronics	-30.4%	26

This is one of the places the correction mattered. Food flipped negative and electronics dropped hard, so there are now two negative divisions instead of one.

3. "Most companies lose money" and "the sector makes money" can both be true

81.8% of pharma companies are unprofitable, but pharma's aggregate margin is +12.7%. A handful of large, profitable firms outweigh dozens of small biotechs that are losing money. Business services shows the same thing: 61.8% unprofitable, +34.7% aggregate margin.

It's the difference between counting companies and counting dollars, and you need both to get the full picture.

4. Losses cluster in R&D- and exploration-heavy industries

Share of companies that are unprofitable:

Mining: 100% (12 of 12)
Pharma: 81.8% (36 of 44)
Instruments: 72.2% (13 of 18)
Food: 66.7% (8 of 12)
Business services: 61.8% (34 of 55)
Electronics: 61.5% (16 of 26)

These are mostly businesses that spend years drilling, researching, or developing before revenue shows up.

5. Thin margins on huge revenue are a business model, not distress

The high-revenue, low-profit corner of the scatter is wholesale and food distribution. Those companies run on volume:

Cardinal Health: 0.67% margin on $254B revenue
Sysco: 2.08%
Performance Food: 0.53%

A 1% margin would be alarming for a software company. For a distributor, it's normal.

6. Paper profits: profitable on the income statement, weak on cash

Cash conversion here is operating cash flow divided by net income. Anything under 0.5 for a profitable company gets flagged.

Super Micro is the strongest flag in the set: $2.23B net income but -$6.81B operating cash flow, a conversion of -3.05. It got stronger after the correction.
Western Digital is new to the list after the fix: $942M profit at 0.42 conversion.
Coherent converts only 0.10 of its $805M profit into cash.
Nutanix dropped off. With FY26 operating cash of $917M, its conversion is 0.61, which clears the cutoff. Its $1.51B profit still includes about $1.2B of one-time tax benefit, though, so I'd still question the profit itself. It just doesn't fail the cash test anymore.

It goes the other way too. General Mills reports a $2.01B loss but generates $2.17B in operating cash. ConAgra loses $1.92B and generates $1.40B. Losses like these are often driven by non-cash charges such as impairments, so they don't hit cash. Profit and cash can split in either direction.

7. What earnings quality looks like: Microsoft

$332B revenue, 40.3% margin, 1.37 cash conversion. It's big, it's very profitable, and it brings in more cash than it books in profit.

One caution: don't read conversion by itself. Cardinal Health has a 3.02 conversion, which looks great, but it's just a small profit number divided into a large cash flow. That's thin-margin arithmetic, not better quality. Always look at conversion next to margin.

8. Consumer packaged goods: the big names convert, the small names burn

I built a CPG slice from SIC codes: 2000–2099 (food and beverages), 2840–2844 (soap, cleaning, cosmetics), and 2100–2199 (tobacco). That gives 20 companies with revenue in this quarter's data.

P&G is in a league of its own. $87.0B revenue, $16.0B profit, 18.4% margin, 1.22 conversion. It ranks first on both size and profitability, and it's bigger than the next several names combined.

The established names convert profit to cash at or above 1: P&G 1.22, Clorox 1.04, Marzetti 1.48, Sanfilippo 2.00, Campbell's 2.58, Lamb Weston 3.25. The mid-size names in that group generate far more cash than they book in profit.

The reverse split shows up here too: General Mills, ConAgra, and Coty all report losses while still generating cash.

Small names (under about $100M revenue) mostly lose money and burn cash at the same time: Ispire, Karbon-X, Borealis, Zone Frontier, Orion Bliss, Legend Spices, Goldenwell, Elite Performance, Seguin, Bowen, Blue Line. For these companies the conversion ratio stops being useful, because a negative divided by a negative gives a positive number that looks healthy. The real read is the pair: a loss plus cash burn.

The one clean case of a small, profitable name with weak conversion is Axil Brands: $2.7M profit and essentially zero operating cash (0.00 conversion).

Caveats on this slice: Estée Lauder's net income tag is missing from this quarter's filings, which is a data gap, not a zero. Coca-Cola and PepsiCo aren't here at all because they have December year-ends, so their 10-Ks land outside the Q3 filing window. This slice is small and skewed. It's not the whole CPG market.

The screen

Here's how I'd use this to sort companies:

Bucket	Profile	What to do
Quality	Large, profitable, conversion near or above 1	Microsoft-type. Benchmark against these.
Investigate the model	Large, thin or negative margin	Distribution-type. Understand how the business makes money before judging the margin.
Red flag	Profitable, conversion well under 0.5 or negative	Super Micro-type. Dig into receivables, inventory, and working capital. Profit that isn't showing up as cash is usually stuck in one of those.
Exclude or adjust	Funds and pre-revenue companies	A private credit fund's deeply negative conversion comes from fund accounting, not a problem. Pre-revenue firms should be judged on burn and runway, not margins.
Limitations
One quarter of filings (2026 Q3). Companies that file 10-Ks in Q3 skew heavily toward June fiscal year-ends, which is why Microsoft, P&G, and Nike are in here. This isn't a random cross-section of the market.
One year of data. No trends over time yet.
Finance and pre-revenue companies are underrepresented in the margin analysis, since banks and funds use different income concepts and pre-revenue firms have no revenue line.
Revenue is the largest reported revenue tag per company. That's a documented assumption, not a perfect one. Segment-level facts are excluded.
4 companies have no SIC code and drop out of the sector analysis. Some companies are also missing a net income tag (Estée Lauder in the CPG slice, for example).
The CPG slice is only 20 companies, with the same Q3 skew. "CPG" here is my own grouping from SIC ranges, not an official category.
Reproducibility

SQL: sec_analysis.sql in this repo. It contains the view build, all six analyses, and the CPG slice.
Data: SEC Financial Statements Data Sets, 2026 Q3.

To rerun it:

Download the 2026 Q3 zip.
Import sub.txt, num.txt, and tag.txt into SQLite (tab-separated, headers on).
Create the idx_num_tag and idx_num_adsh indexes. Without them, the joins on the NUM table are painfully slow.
Run sec_analysis.sql top to bottom.

The raw data isn't in the repo because the NUM table alone is about 875 MB. The .gitignore keeps the database and source files out.
link to tableau: [Tableau Public: SEC Earnings Quality Q3 2026](https://public.tableau.com/app/profile/divam.gupta1213/viz/SECEarningsQualityQ32026/Sheet2)
