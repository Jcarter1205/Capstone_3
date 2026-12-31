# Capstone 3: EmporiUm Regional Sales Analysis

A Power BI report analyzing four years of sales (2022–2025) for EmporiUm, a "virtual student bookstore" that sells books and tech gear in stores and online. This report focuses on the East Region, which includes New York and Connecticut. It was created for the East sales team, including the regional director, territory managers, and store managers.

## Video Demo

[Insert video link here]

## Questions Answered

- How have sales changed over the full period?
- Which product categories perform best?
- How do sales compare across the states in the region?
- Which individual products generate the most revenue?
- Which general audience books and authors sell the most?
- How do online and in-store sales compare?

## Report Pages

| Page | Visualizations |
|---|---|
| East Region Overview | East Region total sales, online vs. in-store sales by state, and total sales by order year |
| Product Performance | Product revenue by year and category, top 10 products by revenue, and product revenue by category |
| Book Analysis | Top-selling in-store books and their authors, and top-selling online books and their authors |

## Key Insights

- **Sales trend:** East Region sales increased from approximately $1.55 million in 2022 to $4.24 million in 2025. Sales remained relatively steady between 2023 and 2024 before increasing by 71.73% in 2025.

- **Top category:** Technology & Accessories was the highest-performing category, generating $7.89 million and accounting for 73.5% of total revenue. Textbooks came in second at approximately $1.68 million.

- **Top state:** New York was the highest-performing state, generating approximately $7.5 million in combined sales, compared to Connecticut's $3.2 million.

- **Sales channel performance:** In-store sales generated more revenue than online sales in both states. Connecticut showed an opportunity for improvement in online sales.

- **Top-performing product:** The LG Gram 17 generated $291,805 in revenue. All ten highest-revenue products belonged to the Technology & Accessories category.

- **Lowest-performing category:** Stationery and Supplies generated $154,799 in revenue, presenting an opportunity for promotions and product bundles.

- **Best-performing in-store books by revenue:**
  - Harry Potter and the Sorcerer's Stone by J.K. Rowling — 121 sales and $3,499.32 in revenue.
  - The Art of War by Sun Tzu — 131 sales and $3,458.40 in revenue.

- **Best-performing online books by revenue:**
  - Dune by Frank Herbert — 16 sales and $1,922.08 in revenue.
  - Digital Minimalism by Cal Newport — 10 sales and $1,806.95 in revenue.

- **Book sales performance:** Customer purchasing preferences differ between online and in-store sales. Separate marketing strategies and book promotions could help improve performance across both sales channels.

**Product performance:** The top 10 product visualization identifies the individual products generating the most revenue and helps highlight opportunities for inventory planning and promotions.

## Data Preparation

The data came from an Excel workbook containing sales data and a text file containing book titles and authors. I used Power Query to clean and shape the data for my report.

Some of the data cleaning steps included:

- Removing unnecessary and duplicate columns.
- Reviewing and correcting data types.
- Addressing missing product category values using product numbers.
- Cleaning book titles by removing unnecessary numbers and symbols.
- Separating book titles and authors into individual columns.
- Correcting missing author names.
- Organizing state and region information.
- Preparing online and in-store sales data for analysis.

## Data Modeling

I created relationships between tables using common fields such as product numbers, store IDs, and dates. These relationships allowed me to analyze information from multiple tables within Power BI.

I also created DAX measures to calculate:

- Eastern Store Sales
- Eastern Online Sales
- Eastern Total Sales
- Product Revenue
- Eastern Store Books Sold
- Eastern Online Books Sold
- Total Books Sold
- Eastern Store Book Revenue
- Eastern Online Book Revenue
- Total Book Revenue

## Strategic Recommendations

- Continue promoting the highest-performing product categories to maintain revenue.
- Monitor the top 10 products to support inventory and purchasing decisions.
- Review sales trends throughout the year to identify opportunities for seasonal promotions.
- Promote popular books and authors based on their performance in each sales channel.
- Compare New York and Connecticut's sales performance to identify opportunities for improvement.

## Conclusion

This project helped me develop my skills in data cleaning, data modeling, DAX, and data visualization using Power BI. The report provides the East Region management team with a better understanding of sales trends, product performance, and customer purchasing patterns.

These insights can help EmporiUm make more informed decisions about inventory, marketing, promotions, and future sales strategies.

## Repository Contents

| File | Description |
|---|---|
| Carter_capstone3.pbix | Power BI report containing the data model, measures, and visualizations |
| Capstone3_Sample_Sales.xlsx | Original Excel sales dataset |
| Carter_capstone3.pptx | PowerPoint presentation summarizing the analysis and findings |
| book list.txt | Text file containing book titles and authors |
| README.md | Project overview, findings, and documentation |

## How to View

1. Clone or download this repository.
2. Open the `Carter_capstone3.pbix` file in Power BI Desktop.
3. Navigate through the report pages.
4. Use the filters and click on the visualizations to explore the results.

## Tools Used

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Microsoft PowerPoint
- Git
- GitHub

## Author

**Jada Carter**

Year Up United Data Analytics Training Academy
