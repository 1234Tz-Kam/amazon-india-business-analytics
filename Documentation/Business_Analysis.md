# Amazon India Dashboard – Business Insights & Recommendations

## 1. Dataset and overall performance

The analysis uses 10,000 distinct orders from 1 January 2024 to 30 August 2026, covering five product categories, 25 products, five payment methods, three fulfillment methods and ten states.

| KPI | Result |
|---|---:|
| Recorded sales | ₹15,57,89,893.89 (₹15.58 crore) |
| Recorded profit | ₹3,31,67,008.49 (₹3.32 crore) |
| Orders | 10,000 |
| Units sold | 24,926 |
| Average recorded sales per order | ₹15,578.99 |
| Recorded profit margin | 21.29% |

**Overall insight:** The dataset records approximately ₹15.58 crore in sales and ₹3.32 crore in profit, with a calculated profit margin of 21.29%. The average recorded sales value per order is approximately ₹15,579.

## 2. Category and product performance

### Key findings

- **Electronics & Mobiles** is the largest category by a wide margin: ₹12.36 crore in recorded sales, or 79.32% of total sales. It represents 30.45% of orders and generates approximately ₹2.63 crore in recorded profit.
- **Home & Kitchen** is the second-largest category, contributing 11.54% of sales. Apparel & Fashion contributes 6.31%; Beauty & Personal Care 1.85%; and Pantry & Groceries 0.98%.
- The five highest-sales products are Laptop Backpack (₹2.65 crore), Power Bank 20000mAh (₹2.55 crore), 5G Smartphone (₹2.43 crore), Wireless Earbuds (₹2.38 crore) and Smartwatch (₹2.33 crore).
- Category profit margins are relatively close, ranging from approximately 20.92% to 21.59%. This suggests the large sales and profit difference between categories is mainly associated with sales volume/value mix rather than a large difference in recorded margin.

### Recommendations

1. Prioritise availability and performance monitoring for the Electronics & Mobiles category because it contributes the majority of recorded sales.
2. Track the five leading products separately for stock availability, pricing and profitability because they account for a substantial share of sales.
3. Review growth opportunities in Home & Kitchen and Apparel & Fashion while monitoring whether their sales can grow without reducing margins.
4. Do not assume the smaller categories are unprofitable; assess their costs, strategic value and growth potential before reducing investment.

## 3. Order status, returns and cancellations

| Order status | Orders | Share of all orders |
|---|---:|---:|
| Delivered | 8,147 | 81.47% |
| Shipped | 868 | 8.68% |
| Returned | 485 | 4.85% |
| Cancelled | 500 | 5.00% |
| **Total** | **10,000** | **100.00%** |

### Category-level return and cancellation pattern

| Category | Return rate within category | Cancellation rate within category | Combined share |
|---|---:|---:|---:|
| Beauty & Personal Care | 5.00% | 5.60% | 10.61% |
| Apparel & Fashion | 4.26% | 5.74% | 10.00% |
| Electronics & Mobiles | 5.39% | 4.47% | 9.85% |
| Home & Kitchen | 4.77% | 4.82% | 9.59% |
| Pantry & Groceries | 4.66% | 4.15% | 8.81% |

**Key findings:** 81.47% of orders are marked Delivered. Returned and Cancelled orders together account for 9.85% of all orders. Beauty & Personal Care has the highest combined return/cancellation share (10.61%), while Apparel & Fashion has the highest cancellation rate (5.74%).

### Recommendations

1. Investigate return reasons in Beauty & Personal Care and cancellation reasons in Apparel & Fashion at product level.
2. Review product descriptions, images, sizing/specification information and customer expectations where return rates are elevated; these are hypotheses to investigate, not proven causes in this dataset.
3. Monitor shipped orders separately: 868 orders (8.68%) are still labelled Shipped in this snapshot. Review ageing or delivery status if tracking timestamps become available.
4. Track return and cancellation rates over time, by product and by category rather than relying only on overall averages.

## 4. Payment method performance

- UPI is the largest payment method, representing 4,972 orders (49.72%) and ₹7.85 crore in recorded sales (50.40%).
- Credit/Debit Card contributes 19.94% of recorded sales, and Cash on Delivery contributes 14.83%.
- Together, UPI, Credit/Debit Card and Cash on Delivery account for approximately 85.17% of recorded sales.
- Recorded profit margins across payment methods are close, ranging from approximately 21.00% to 21.96%.

### Recommendations

1. Maintain a reliable UPI checkout experience because it is the dominant payment method in this dataset.
2. Monitor payment-method conversion, failed-payment and cancellation rates in future reporting; the current dataset does not include payment failure reasons.
3. Continue offering a mix of payment methods while comparing transaction costs and customer experience if those fields become available.

## 5. Fulfillment performance

- **Amazon (FBA)** handles 7,054 orders (70.54%) and contributes 69.02% of recorded sales (approximately ₹10.75 crore).
- **Seller Flex** contributes 20.03% of recorded sales and has the highest recorded profit margin among the three fulfillment methods (21.84%). Its cancellation rate is 6.31%.
- **Merchant (FBM)** contributes 10.95% of recorded sales. It has the lowest recorded profit margin (20.33%), the highest return rate (5.31%) and a 5.61% cancellation rate.

### Recommendations

1. Monitor FBA capacity and service performance because it handles the largest share of orders and sales.
2. Investigate Seller Flex cancellations (6.31%) to identify whether process, stock or dispatch issues are involved; the dataset does not identify the cause.
3. Review FBM returns, cancellations and operating costs to understand its lower recorded margin and higher return rate.
4. Compare fulfillment methods using delivery time, shipping cost and service-level data before making any channel-allocation decision.

## 6. Geographic performance

- Maharashtra is the largest state by recorded sales, with approximately ₹2.96 crore (18.97% of total sales) and 1,840 orders.
- Karnataka is second with approximately ₹2.44 crore (15.67%), followed by Delhi with approximately ₹2.24 crore (14.35%).
- These three states together contribute approximately 49.00% of recorded sales.

### Recommendations

1. Prioritise service and stock monitoring in Maharashtra, Karnataka and Delhi because together they represent about half of recorded sales.
2. Compare state-level order volume, profit and return/cancellation rates to identify where service improvements may have the greatest impact.
3. Explore lower-sales states for growth only after checking demand, delivery coverage and profitability.

## 7. Overall management recommendations

1. Protect the Electronics & Mobiles sales base while monitoring concentration risk and product-level availability.
2. Investigate return and cancellation patterns in Beauty & Personal Care and Apparel & Fashion.
3. Maintain a strong UPI experience and monitor payment performance.
4. Review Seller Flex cancellations and Merchant (FBM) returns/margins before changing fulfillment allocation.
5. Focus regional service monitoring on Maharashtra, Karnataka and Delhi while evaluating opportunities in other states.
6. Extend future reporting with refund amounts, cancellation reasons, return reasons, delivery timestamps, shipping/fulfillment costs and customer identifiers to support root-cause and true revenue-loss analysis.

## 8. Data limitations and interpretation notes

- The workbook contains sales value, profit, discount, payment, fulfillment, status and ship-state fields, but does not provide refund amounts, explicit lost-revenue amounts, return/cancellation reasons, delivery timestamps, operating-cost breakdowns or customer identifiers.
- Therefore, return and cancellation rates can be calculated, but the exact financial loss caused by returns/cancellations cannot be established from this dataset alone.
- Refer to Total_Sales_INR as **recorded sales** in the analysis. Do not automatically describe all recorded sales as realised revenue, especially when orders may be Returned or Cancelled.
- Recommendations about why a category or fulfillment method has a higher rate are investigation suggestions, not proven causal explanations.
