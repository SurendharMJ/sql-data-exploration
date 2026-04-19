# SQL Data Exploration Project

## Project Overview
This project demonstrates SQL skills using a real estate dataset. I performed data exploration, aggregation, and analysis to uncover business insights about property prices, land use patterns, and market trends.

## Dataset
- **Source:** Nashville Housing Data
- **Records:** 10 properties
- **Time Period:** January 2020 - October 2020
- **Property Types:** Residential, Commercial

## Skills Demonstrated

| Category | Techniques |
| :--- | :--- |
| Basic Queries | SELECT, WHERE, ORDER BY, DISTINCT |
| Aggregations | COUNT, AVG, MIN, MAX, SUM |
| Grouping | GROUP BY, HAVING |
| Conditional Logic | CASE statements |
| Subqueries | Correlated subqueries |
| Date Functions | strftime for date extraction |
| Window Functions | RANK, Running Total (SUM OVER) |
| CTEs | Common Table Expressions with WITH |

## Files in This Repository

| File | Description |
| :--- | :--- |
| `nashville_housing.csv` | Raw dataset |
| `queries.sql` | All SQL queries used in analysis |
| `analysis.md` | Key insights and findings |

## Sample Query

```sql
-- Residential vs Commercial comparison
SELECT LandUse,
       COUNT(*) as PropertyCount,
       ROUND(AVG(SalePrice), 0) as AvgPrice,
       ROUND(AVG(Acreage), 2) as AvgAcreage
FROM [Nashville Housing]
WHERE LandUse IN ('Residential', 'Commercial')
GROUP BY LandUse;