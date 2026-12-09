# Vishnu Akumalla

## About Me

**Aiming for:** analyst roles in supply chain analytics, business analysis, and consulting

MS in Management Information Systems (Eller College of Management, University of Arizona) with a Graduate Certificate in Business Intelligence & Analytics, graduating December 2026. B.E. in Mechanical Engineering from BITS Pilani. I build dashboards that answer one business decision at a time: the recommendation first, then the evidence and the data behind it.

[Tableau Public](https://public.tableau.com/app/profile/vishnu.akumalla) · [LinkedIn](https://www.linkedin.com/in/vishnu-akumalla-639041273/)

## Featured Work

### Pilot Wildcat Rewards in Texas: 43% of its customers qualify, the highest of any large state

**Client:** Bear Down Bank · **For:** VP of Card Growth · **Decision:** which one customer group receives the single pilot mailing of the Wildcat Rewards offer before the January launch

**Recommendation:** Send the pilot to Texas. At a 670 FICO cutoff, 68 of its 159 customers (42.8%) meet all three credit-risk guardrails, against 20.4% across the bank (407 of 2,000). No other state with at least 50 customers exceeds 26.9%.

**Built with:** Tableau (relationships, parameter, navigation buttons), Excel

[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/vishnu.akumalla/viz/CardGrowthAnalysis-WildcatRewardsOffer/ExploratoryDashboard)

### Replace 440 non-contactless cards early for $3,520; 1,253 more will be replaced automatically

**Client:** Bear Down Bank · **For:** Director of Card Operations · **Decision:** which non-contactless cards justify one early-replacement batch at about $8 per card

**Recommendation:** Replace the 440 non-contactless cards with more than 6 months until expiration, for $3,520. The other 1,253 expire within 6 months and will be replaced automatically, so including them would waste $10,024.

**Built with:** Tableau (filter actions, navigation buttons), Excel

[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/vishnu.akumalla/viz/CardPortfolioReview_17924780898620/ExploratoryDash)

### Put Tables on the margin recovery plan: 64% of its orders lose money

**Client:** Southwest Office Solutions · **For:** VP of Merchandising · **Decision:** which one product subcategory goes on the margin recovery plan for the coming fiscal year

**Recommendation:** Tables. Its loss is systemic: 64% of individual Tables orders lose money, far more than any other subcategory. Bookcases and Supplies are also unprofitable, but on much smaller revenue.

**Built with:** Tableau (filter actions, focus color), Excel

[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/vishnu.akumalla/viz/AdvancinginExcelandTableauPt_1/ExploratoryDash)

## More Work

**Account service policy (Tableau):** which single change to the FY2026 account service policy Sales should fund to stop losing money on low-revenue accounts. [View on Tableau Public](https://public.tableau.com/app/profile/vishnu.akumalla/viz/AdvancinginExcelTableauPt_2/AccountPortfolioDashboard#1)

**Industry growth rates (Tableau):** average three-year growth rate by industry. [View on Tableau Public](https://public.tableau.com/app/profile/vishnu.akumalla/viz/Flex1_17880550659370/Sheet1)

**Data storytelling work sample and product pitch (Adobe Express):** a one-page work sample and a pitch deck for a fictional analytics firm. [See the adobe folder](adobe)

## Training and Credentials

[Power BI skills story (Tableau Public)](https://public.tableau.com/app/profile/vishnu.akumalla/viz/PowerBITrainingCertifications_17905794516940/PowerBIStory) 

**Power BI (DataCamp):** Introduction to Power BI, Introduction to DAX in Power BI, and Data Visualization in Power BI. [See the power-bi folder](power-bi)

**Adobe Express:** Data Storytelling and Product Pitch with Generative AI trainings, with badges. [See the adobe folder](adobe)

**AI Fluency: Framework & Foundations:** certificate of completion. [See the ai folder](ai)

## How I Use AI

I use AI as a second reader: to plan calculations, check my counts against the source files, critique dashboards, and tighten my writing. I don't rely on it for the numbers or the conclusions. I verify every figure against the data and make the final recommendation myself. [See the ai folder](ai)

## Course Log

Portfolio of projects from my Data Visualization course. This will include the completion of assignments in Excel, Tableau, Power BI through DataCamp, Adobe Express, and various AI tools. 

Advancing in Excel and Tableau Pt. 1 | Which product subcategory is the highest priority for our recovery plan? | https://public.tableau.com/app/profile/vishnu.akumalla/viz/AdvancinginExcelandTableauPt_1/ExploratoryDash | One thing I would change would be the formatting: right now the dashboard with the map and the scatter don't clearly display text. 

Advancing in Excel and Tableau Pt. 2 | Which single change to the FY2026 account service policy should Sales fund to stop losing money on low-revenue accounts? | https://public.tableau.com/app/profile/vishnu.akumalla/viz/AdvancinginExcelTableauPt_2/AccountPortfolioDashboard#1 | One thing I would change is marking the $4,000 threshold directly on the bar chart with a reference line, since that break point is the whole recommendation and right now the reader has to infer it from where the bars turn positive.

Introduction to Power BI | Completed on September 28, 2026. 
https://public.tableau.com/app/profile/vishnu.akumalla/viz/PowerBITrainingCertifications_17905794516940/PowerBIStory

Introduction to DAX in Power BI | Completed on October 04, 2026. 
https://public.tableau.com/app/profile/vishnu.akumalla/viz/PowerBITrainingCertifications_17905794516940/PowerBIStory
In Flex 4, I calculated net contribution per account by hand in a Pivot Table (SUM(Profit) minus the Cost to Serve for that account's tier, computed once for all 793 accounts in the Account Summary tab). I would build this as a measure, not a calculated column, because the Cost to Serve isn't a fixed property stored on each row. It depends on a lookup against the account's tier and the number has to re-aggregate correctly whenever someone filters by tier, region, or a revenue band rather than being computed once per account and left static. A measure also avoids storing a row-by-row value that silently goes stale if tier assignments or cost-to-serve rates change next year. For Marcus, this means he stops asking me to rerun the Pt. 2 analysis every time he wants to test a different cut. Now he can filter by region or rep himself and watch net contributions recalculate live in the meeting, instead of waiting on a new Pivot Table and a new Tableau publish each time the question changes. 

Data Visualization in Power BI | Completed on October 12, 2026. 
https://public.tableau.com/app/profile/vishnu.akumalla/viz/PowerBITrainingCertifications_17905794516940/PowerBIStory
Sarah, 
I'm ready to take on BI work at Southwest because I've now built the same kind of analysis three different ways and can tell you when each tool earns its place. In Flex 4, I calculated net contribution per account by hand in a PivotTable, subtracting each tier's cost-to-serve from account profit to find that low-revenue Inside Sales accounts were losing money despite looking healthy on revenue alone. In Power BI, that same logic becomes a DAX measure rather than a static column, so it recalculates live as Marcus filters by region or rep instead of waiting on a new PivotTable each time his question changes. From this course specifically, I'd rebuild my Flex 3 subcategory margin table as a conditionally formatted matrix, so the losing lines are visually unmissable to Anita without a separate chart competing for her attention. 
Here is how I would divide my labor: Excel for one-time investigation and ad hoc questions, Tableau when a single polished chart needs to carry a specific recommendation to a decision-maker in one meeting, and Power BI when the same report will be reopened and resliced repeatedly by someone who isn't an analyst. 
My gap is real: I've never published a report to the Power BI Service or maintained one that other people depend on and refresh independently of me. I'd close it by asking to own a small recurring Southwest report end-to-end, including the refresh schedule, so I learn what breaks after I've moved on to the next thing. 
Vishnu
Please note: AI was used to edit and formalize this note, while the content and thoughts are original. 

Advancing in Excel & Tableau - Pt. 3 (Card Portfolio Review - Contactless Readiness): Which non-contactless cards should Bear Down Bank replace early in one batch, how many are there, and what will it cost? If I did it again, I would add a view showing the fallback batch of cards with more than 12 months left (211 cards, $1,688), so Renee could see a smaller option side by side. 
https://public.tableau.com/app/profile/vishnu.akumalla/viz/CardPortfolioReview_17924780898620/ExploratoryDash

Advancing in Excel & Tableau - Pt. 4 (Card Growth Analysis - Wildcats Rewards Offer): Which group of Bear Down customers should receive the pilot mailing of the Wildcat Rewards card, based on where the most customers qualify under Credit Risk's guardrails?
https://public.tableau.com/app/profile/vishnu.akumalla/viz/CardGrowthAnalysis-WildcatRewardsOffer/ExploratoryDashboard
If I did it again, I would add a minimum-customers control to the state chart, so a viewer could see small, high-rate states like Colorado (13 of 23 customers) instead of my fixed 50-customer cutoff hiding them. 

Nov 1, 2026 - Data Storytelling with Adobe Express

Work sample for Jordan Ellis, VP of Card Growth at Bear Down Bank: pilot the Wildcat Rewards Card mailing in Texas, where 68 customers (42.8% of Texas' 159) are eligible at the 670 FICO cutoff. 

Work sample: https://github.com/vishnua-create/mis561-portfolio/blob/main/adobe/akumalla-data-storytelling.pdf

Adobe Express: https://new.express.adobe.com/id/urn:aaid:sc:US:bcf63092-1488-425a-be55-abc653793f5d?accept=true&invite=true&promoid=Z2G1FQKR&mv=other

Design choice: I used a ranked horizontal bar chart with Texas highlighted because Jordan has to choose one group, and the bars show Texas 15.9 points ahead of the next-best state without any explanation. I considered a map of states, but shading is harder to compare precisely. I cut the chart from twelve states to the top five plus the bank-wide rate; the lower seven did not change the decision and only added clutter. 

Training completed: Nov 1, 2026

AI use: Anthropic. (2026). Claude (Sonnet 5.5) used November 1, 2026, to plan the page, check figures, edit and spell-check text, and generate a reference chart image from figures I supplied. 

Nov 16, 2026: Product Pitch with Generative AI in Adobe Express

Pitch to Jordan Ellis, VP of Card Growth at Bear Down Bank: approve a six-week first phase to pilot the Wildcat Rewards Card in Texas. 

Pitch deck: https://github.com/vishnua-create/mis561-portfolio/blob/main/adobe/akumalla-product-pitch.pdf
Adobe Express: https://new.express.adobe.com/id/urn:aaid:sc:US:806f51e9-fcbc-4bee-a11a-2c61864fee65?accept=true&invite=true&promoid=Z2G1FQKR&mv=other

Toughest objection: "68 customers is too few to prove the offer works." Slide 6 answers it: the pilot tests whether eligible Texas customers respond at all, and Phase 2 adds North Carolina, Georgia and Ohio (58 more eligible customers, 126 in total) before any full-launch decision. 

AI use: Claude, Nov 16, 2026: used to plan the deck structure and slide titles, advise on formatting, and play the executive to find the toughest objection. No AI-generated images or data. 

Training completed: Nov 16, 2026
