# Sales Analysis 2019 – Real-world data science tasks without coding

Student: Kuanysh Fatima

This project repeats the task from Henrik Massow's article "Solving real world data science tasks with Power BI". It answers four business questions about one year of sales in an electronics store.

**Data:** [KeithGalli/Pandas-Data-Science-Tasks](https://github.com/KeithGalli/Pandas-Data-Science-Tasks), folder `SalesAnalysis/Sales_Data`. It has 12 CSV files, one per month of 2019.

**Report:** `Sales_Analysis_2019_KuanyshFatima.html` (open in any browser), also as PDF and PNG.

![Report](Sales_Analysis_2019_KuanyshFatima.png)

## Data preparation (Power Query steps)

1. Get Data → Folder → Combine loads 186,850 rows from 12 CSV files.
2. Remove the `Source.Name` column and promote the first row to headers.
3. Remove 545 blank rows and 355 repeated header rows. The repeated headers caused the type-conversion errors.
4. Set the data types:
   - `Order ID`, `Product`, `Purchase Address`: Text
   - `Quantity Ordered`: Whole Number
   - `Price Each`: Decimal
   - `Order Date`: Date/Time, locale en-US
5. Add a custom column `Sales = [Quantity Ordered] * [Price Each]`. This leaves 185,950 clean rows.
6. Add a `City` column with Column From Examples, using the text between the commas in `Purchase Address`.
7. Add an `Hour` column with Add Column → Time → Hour.
8. Find the products sold together:
   1. Duplicate the query and keep only the rows with a duplicate `Order ID`.
   2. Group by `Order ID`.
   3. List every pair of different products in each order with the custom function `combinations`.
   4. Count how often each pair appears.

## Results

| # | Question | Answer |
|---|----------|--------|
| 1 | Best month for sales, and how much was earned? | **December**: $4,613,443.34 |
| 2 | City with the highest sales? | **San Francisco**: $8,262,203.91 |
| 3 | When should ads be displayed? | Orders peak at **11:00–12:00** and **18:00–19:00**, so ads should run just before these hours |
| 4 | Products most often sold together? | **iPhone + Lightning Charging Cable** (1,011 orders), then **Google Phone + USB-C Charging Cable** (997 orders) |

Total sales for 2019: $34.49M in 178,437 orders.

## Conclusion

Power Query covers the whole cleaning process without code: combining the files, removing bad rows, setting data types and extracting columns. The product-pairs task is the exception, because it needs a small custom M function.
