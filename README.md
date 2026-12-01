**Sales & Finance Analytics Dashboard (Power BI)**

An interactive 9-page Power BI dashboard that analyses sales performance and financial results across regions, categories, products,
segments and countries. It combines KPI cards, trend and growth analysis, drill-through and bookmark navigation so a manager can move 
from a company-wide view to a single region in a few clicks.

**Finance Dashboard**

**Business Problem**

Leadership needs a single place to answer questions such as:

How are sales, COGS and profit changing year over year?
Which categories, sub-categories, regions and ship modes drive profit?
Which countries, segments and products perform best financially?
Where are discounts reducing profit?
Tools & Skills
Area	Details
Tool	Power BI Desktop
Data preparation	Power Query (cleaning, data types, date table)
Modelling	Fact and dimension tables, relationships, calculated measures
DAX	Total Sales, Last Year Sales, Growth %, Total Profit, Total COGS, Units Sold
Visuals	Line, column, bar, donut, pie, waterfall, matrix, table, KPI cards
Interactivity	Slicers, bookmarks, drill-through, page navigator, action buttons
Design	Custom theme, consistent colour palette, 1920 x 1080 grid layout


**Dashboard Pages**
#	Page	What it shows

1	Yearly Sales and Growth	Total sales vs last year's sales, year-over-year growth %
2	Sales by Category	Waterfall chart of each category's contribution to sales
3	Sales Matrix	Total sales broken down in a matrix
4	Sales, COGS and Profit	Switch between Year, Quarter and Month using bookmarks
5	Profit by Region	Profit share by region (donut)
6	West region detail	Drill-through page: sales by region and category, profit by ship mode
7	Sub-Category Details	Sales, profit, quantity and discount by sub-category
8	Finance Dashboard	KPI cards, sales by year and month, profit by country, year and country slicers
9	Finance Analysis Page	Total sales by product, profit by segment

**Key Features**

Bookmarks: one click switches the same chart between Year, Quarter and Month.
Drill-through: right-click a region on Profit by Region to open the West region detail page.
Slicers: filter the Finance Dashboard by year and country.
Navigation: page navigator and back buttons for easy movement between pages.
Key DAX Measures


**DAX**

Total Sales = SUM ( Orders[Sales] )

Last Year Sales =
CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )

Growth % =
DIVIDE ( [Total Sales] - [Last Year Sales], [Last Year Sales] )

Total Profit = SUM ( financials[Profit] )
Total COGS   = SUM ( financials[COGS] )

**Dataset**

Sample_-_ Superstore sales (Orders) and finance (financials) datasets used for learning and portfolio purposes. 

**How to Open**

Install Power BI Desktop (free, Windows).
Download Powerbi_Dashboard.pbix from this repository.
Open it in Power BI Desktop. If asked, click Refresh or point the data source to the files in the data/ folder.









