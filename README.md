# Superstore Sales Dashboard

## Project Overview

This project is an interactive **Power BI dashboard** built using the
Superstore sales dataset. It helps users explore sales performance,
profit by region, product-category performance, and detailed order
information.

## Objectives

-   Review overall sales and profit performance.
-   Compare sales across product categories.
-   Understand profit performance across regions.
-   Identify the top 5 sub-categories by sales.
-   Explore order-level information.
-   Filter the report by category and region.

## Dashboard Pages

### 1. Sales Dashboard

The main dashboard contains the following visuals:

  -----------------------------------------------------------------------
  Visual                              What it shows
  ----------------------------------- -----------------------------------
  Sales by Category                   Compares total sales across product
                                      categories.

  Profit by Region                    Compares profit across regions.

  Sales KPI Card                      Displays the sales total.

  Profit KPI Card                     Displays the profit total.

  Quantity KPI Card                   Displays the total quantity.

  Discount KPI Card                   Displays the discount
                                      value/aggregation.

  Top 5 Sub-Categories by Sales       Shows the five sub-categories with
                                      the highest sales.

  Category Slicer                     Filters the dashboard by product
                                      category.

  Region Slicer                       Filters the dashboard by region.
  -----------------------------------------------------------------------

### 2. Order Details

This page provides a detailed order table with fields such as: - Order
ID - Order Date and Ship Date - Shipping Mode - Customer Name -
Segment - City and State - Region - Category and Sub-Category - Sales -
Quantity - Discount - Profit

The page is intended for viewing the underlying order information in
more detail.

## Dataset Fields

The report uses the **Sample - Superstore (2)** table. Fields referenced
in the report include:

-   Order ID
-   Order Date
-   Ship Date
-   Shipping Mode
-   Customer Name
-   Segment
-   City
-   State
-   Region
-   Category
-   Sub-Category
-   Sales
-   Quantity
-   Discount
-   Profit

## Tools and Features

-   **Power BI Desktop** --- report creation and data visualization.
-   **KPI Cards** --- quick view of key business measures.
-   **Column Chart** --- category-wise sales comparison.
-   **Bar Chart** --- top sub-categories by sales.
-   **Slicers** --- interactive filtering by Category and Region.
-   **Table Visual** --- detailed order-level view.
-   **Drill-through page** --- access to the Order Details page from the
    report.

## How to Use

1.  Open `Superstore Sales Dataset.pbix` in Power BI Desktop.
2.  Go to the **Sales Dashboard** page to view the overall report.
3.  Use the **Category** slicer to focus on a product category.
4.  Use the **Region** slicer to focus on a geographic region.
5.  Review the KPI cards and charts to understand the selected data.
6.  Open the **Order Details** page to inspect individual order records.
7.  Clear slicer selections to return to the broader report view.

## Project File

-   `Superstore Sales Dataset.pbix` --- Power BI report file containing
    the report pages, visuals, and data model.

## Conclusion

The Superstore Sales Dashboard presents key sales and profit information
in an interactive format. It combines summary KPIs, category and
regional comparisons, top sub-category analysis, filters, and detailed
order records to support exploration of the Superstore dataset.
