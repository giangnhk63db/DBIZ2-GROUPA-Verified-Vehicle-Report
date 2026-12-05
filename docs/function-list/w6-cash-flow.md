# W6 Cash flow and investment decision: Verified Vehicle Report

## 1. Assumptions

| Assumption | Value |
|---|---|
| Initial investment / CAPEX | 83.220.000 VND (W5 Base scenario: Must + Should) |
| Max revenue capacity | 357.600.000 VND |
| Discount rate (WACC) | 15% per year |
| Corporate income tax | 20% |
| Useful life | 5 years |
| Market penetration rate (share of max revenue capacity) | Year 1: 30% · Year 2: 60% · Year 3: 80% · Year 4: 100% · Year 5: 100% |

Derived lines: maintenance = 15% of CAPEX per year; marketing = 25% of revenue; payment gateway = 2% of revenue; depreciation = CAPEX / 5 (straight line). Server, API and customer service costs are fixed per year.

## Cash flow projection

| Line item | Year 0 | Year 1 | Year 2 | Year 3 | Year 4 | Year 5 |
|---|---|---|---|---|---|---|
| Investment (CAPEX) | -83.220.000 | 0 | 0 | 0 | 0 | 0 |
| Revenue | 0 | 107.280.000 | 214.560.000 | 286.080.000 | 357.600.000 | 357.600.000 |
| Server cost | 0 | -24.000.000 | -24.000.000 | -24.000.000 | -24.000.000 | -24.000.000 |
| API cost | 0 | -48.000 | -48.000 | -48.000 | -48.000 | -48.000 |
| Maintenance | 0 | -12.483.000 | -12.483.000 | -12.483.000 | -12.483.000 | -12.483.000 |
| Marketing | 0 | -26.820.000 | -53.640.000 | -71.520.000 | -89.400.000 | -89.400.000 |
| Customer service | 0 | -36.000.000 | -36.000.000 | -36.000.000 | -36.000.000 | -36.000.000 |
| Payment gateway | 0 | -2.145.600 | -4.291.200 | -5.721.600 | -7.152.000 | -7.152.000 |
| **Total OPEX** | 0 | -101.496.600 | -130.462.200 | -149.772.600 | -169.083.000 | -169.083.000 |
| Depreciation | 0 | -16.644.000 | -16.644.000 | -16.644.000 | -16.644.000 | -16.644.000 |
| **EBT (earnings before tax)** | 0 | -10.860.600 | 67.453.800 | 119.663.400 | 171.873.000 | 171.873.000 |
| Tax (20%) | 0 | 0 | -13.490.760 | -23.932.680 | -34.374.600 | -34.374.600 |
| **Net income** | 0 | -10.860.600 | 53.963.040 | 95.730.720 | 137.498.400 | 137.498.400 |
| **Net cash flow (NCF)** | -83.220.000 | 5.783.400 | 70.607.040 | 112.374.720 | 154.142.400 | 154.142.400 |
| Cumulative NCF | -83.220.000 | -77.436.600 | -6.829.560 | 105.545.160 | 259.687.560 | 413.829.960 |

## Results

| Metric | Base: Must + Should |
|---|---|
| Year-0 investment (VND) | 83.220.000 |
| NPV at 15% (VND) | 213.853.745 |
| IRR | 67.9% |
| Payback period (years) | 2.06 |

Formulas: NPV = sum of net cash flow / (1 + r)^t for t = 0 to 5; IRR is the rate at which NPV = 0; payback interpolates inside the year in which the cumulative net cash flow turns positive. Net cash flow = net income + depreciation (+ CAPEX in year 0). Tax is 0 in a year with a loss.
