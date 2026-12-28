# Clothing Review Analysis

I used SQL to analyze 23,486 customer reviews from an online clothing store and find which complaints show up most in low ratings. I then rebuilt the analysis as an interactive Power BI dashboard.

## Dashboards

**Power BI**

[View file](clothing_review_dashboard.pbix)

![Power BI Dashboard](clothing_review_dashboard.png)

**Google Sheets**

[View file](https://docs.google.com/spreadsheets/d/1bJFrMr7xxGVRH-3CAEHQSVkY3ScJIu_n8PR3xwkEYrY/edit?usp=sharing)

![Google Sheets Dashboard](dashboard.png)

## Data

[Women's E-Commerce Clothing Reviews](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews) from Kaggle. Each review includes a star rating, whether the customer would recommend the item, the department and product type, and the review text.

I compared low-rated reviews (1-2 stars, 2,407 reviews) with high-rated reviews (4-5 stars, 18,208 reviews).

Tools: SQLite (DB Browser for SQLite), Google Sheets, Power BI (Power Query, DAX)

## Findings

1. **Fabric is more closely tied to bad reviews than sizing.** Fabric complaints appear about 3.5x more often in bad reviews than good ones (15% vs 4.3%). Sizing complaints appear about 1.7x more often (9.7% vs 5.8%).
2. **Customers with fabric complaints are the least likely to recommend.** 39.6% of them wouldn't recommend the item, compared to 25.2% with sizing complaints and 17.8% overall.
3. **"Cheap" is the top complaint in bad reviews.** It came up in 173 bad reviews. The next most common fabric complaint was see-through (65). Holes, pilling, and shrinking came up much less.
4. **Sweaters have the most fabric complaints in Tops.** 20.6% of bad sweater reviews mention fabric problems, the highest rate of any type of top.
5. **Jackets have the highest fabric complaint rate overall.** 24.7% of bad jacket reviews mention fabric problems, the highest of any product type with 50+ bad reviews.

## Power BI Build

- Used Power Query to group ratings into Bad (1-2), Neutral (3), and Happy (4-5), and to flag fabric and sizing complaints with the same keywords as my SQL.
- Wrote DAX measures for total reviews, complaint rates, and the percent of customers who wouldn't recommend.
- Built a dashboard with a department filter, summary cards, key findings, and three charts.

## How I Checked My Results

I first searched for the word "size," but a lot of happy customers used it too, so I switched to phrases like "runs small." I read 30 random fabric matches and 24 were real complaints. The other 6 were about armholes, because searching "holes" also matched "armholes," so I fixed the search. I also read 20 matches for "cheap" and all of them were real quality complaints.

I read 20 fabric matches from happy sweater reviews and 8 were compliments like "not itchy," so I adjusted my sweater finding. I also compared the Power BI complaint and recommendation rates to my SQL results, and they all matched.

## Limitations

- Keyword searches can't tell "itchy" from "not itchy," so some compliments were counted as complaints.
- Complaints are linked to low ratings, but this doesn't prove they caused them.
- The data is nine years old.

## Recommendations

- Fix fabric quality before sizing.
- Start with sweaters, jackets, and thin or see-through fabrics.
- Show how thick or see-through the fabric is in product photos and descriptions.

## Files

- [clothing_analysis.sql](clothing_analysis.sql): all my SQL queries grouped by finding.
- [clothing_review_dashboard.pbix](clothing_review_dashboard.pbix): the Power BI dashboard file.
- [clothing_review_dashboard.pdf](clothing_review_dashboard.pdf): a PDF of the Power BI dashboard.
