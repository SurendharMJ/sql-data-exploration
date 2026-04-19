# SQL Data Exploration - Key Insights

## Dataset Overview
- **Total Properties Analyzed:** 10
- **Date Range:** January 2020 - October 2020
- **Property Types:** Residential (8), Commercial (2)

## Key Findings

### 1. Price Analysis
| Metric | Value |
| :--- | :--- |
| Average Sale Price | £305,000 |
| Highest Sale Price | £750,000 (Commercial) |
| Lowest Sale Price | £160,000 (Residential) |

### 2. Residential vs Commercial Comparison
| Property Type | Count | Avg Price | Avg Acreage |
| :--- | :--- | :--- | :--- |
| Commercial | 2 | £625,000 | 1.5 acres |
| Residential | 8 | £238,750 | 0.34 acres |

**Insights:**
- Commercial properties are **2.6x more expensive** than Residential
- Commercial properties require **4.4x more land**

### 3. Price Categories
| Category | Count | Avg Price |
| :--- | :--- | :--- |
| Premium (£300k+) | 4 | £470,000 |
| Mid-Range (£200-300k) | 3 | £248,333 |
| Budget (under £200k) | 3 | £178,333 |

### 4. Monthly Sales Trend
- **Peak Month:** July (£750,000 - Commercial sale)
- **Lowest Month:** September (£160,000)
- **Total Revenue (10 months):** £3,050,000

### 5. Running Total Analysis
- January: £250,000
- July: £750,000 (highest single month)
- October: £310,000 (strong finish)
- **Cumulative Total by October:** £3,050,000

### 6. Tax District Comparison
| District | Count | Avg Price |
| :--- | :--- | :--- |
| City B | 4 | £438,750 |
| City A | 6 | £234,167 |

**Insight:** City B properties command **87% higher prices** than City A

## Business Recommendations
1. **Focus on Commercial properties** - Higher revenue per transaction
2. **Target City B** - Higher average prices
3. **Premium segment** (£300k+) represents 40% of properties
4. **Consider investment** in mid-range properties (largest volume segment)

## SQL Skills Demonstrated
- Basic queries (SELECT, WHERE, ORDER BY)
- Aggregations (AVG, COUNT, MIN, MAX)
- GROUP BY with multiple columns
- CASE statements for categorization
- Subqueries for comparative analysis
- Date functions (strftime)
- Window functions (RANK, Running Total)
- CTEs (Common Table Expressions)