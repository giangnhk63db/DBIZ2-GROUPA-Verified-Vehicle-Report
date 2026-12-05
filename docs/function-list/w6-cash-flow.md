# W6 Cash flow and investment decision: Verified Vehicle Report

## 1. Assumptions

| Assumption | Value |
|---|---|
| Initial investment / CAPEX | 79.440.000 VND (W5 Base scenario: Must + Should) |
| Max revenue capacity | 357.600.000 VND |
| Discount rate (WACC) | 15% per year |
| Corporate income tax | 20% |
| Useful life | 5 years |
| Market penetration rate (share of max revenue capacity) | Year 1: 30% · Year 2: 60% · Year 3: 80% · Year 4: 100% · Year 5: 100% |

Derived lines: maintenance = 15% of CAPEX per year; marketing = 25% of revenue; payment gateway = 2% of revenue; depreciation = CAPEX / 5 (straight line). Server, API and customer service costs are fixed per year.

## Cash flow projection

| Line item | Year 0 | Year 1 | Year 2 | Year 3 | Year 4 | Year 5 |
|---|---|---|---|---|---|---|
| Investment (CAPEX) | -79.440.000 | 0 | 0 | 0 | 0 | 0 |
| Revenue | 0 | 107.280.000 | 214.560.000 | 286.080.000 | 357.600.000 | 357.600.000 |
| Server cost | 0 | -24.000.000 | -24.000.000 | -24.000.000 | -24.000.000 | -24.000.000 |
| API cost | 0 | -48.000 | -48.000 | -48.000 | -48.000 | -48.000 |
| Maintenance | 0 | -11.916.000 | -11.916.000 | -11.916.000 | -11.916.000 | -11.916.000 |
| Marketing | 0 | -26.820.000 | -53.640.000 | -71.520.000 | -89.400.000 | -89.400.000 |
| Customer service | 0 | -36.000.000 | -36.000.000 | -36.000.000 | -36.000.000 | -36.000.000 |
| Payment gateway | 0 | -2.145.600 | -4.291.200 | -5.721.600 | -7.152.000 | -7.152.000 |
| **Total OPEX** | 0 | -100.929.600 | -129.895.200 | -149.205.600 | -168.516.000 | -168.516.000 |
| Depreciation | 0 | -15.888.000 | -15.888.000 | -15.888.000 | -15.888.000 | -15.888.000 |
| **EBT (earnings before tax)** | 0 | -9.537.600 | 68.776.800 | 120.986.400 | 173.196.000 | 173.196.000 |
| Tax (20%) | 0 | 0 | -13.755.360 | -24.197.280 | -34.639.200 | -34.639.200 |
| **Net income** | 0 | -9.537.600 | 55.021.440 | 96.789.120 | 138.556.800 | 138.556.800 |
| **Net cash flow (NCF)** | -79.440.000 | 6.350.400 | 70.909.440 | 112.677.120 | 154.444.800 | 154.444.800 |
| Cumulative NCF | -79.440.000 | -73.089.600 | -2.180.160 | 110.496.960 | 264.941.760 | 419.386.560 |

## Results

| Metric | Base: Must + Should |
|---|---|
| Year-0 investment (VND) | 79.440.000 |
| NPV at 15% (VND) | 218.877.524 |
| IRR | 70.8% |
| Payback period (years) | 2.02 |

Formulas: NPV = sum of net cash flow / (1 + r)^t for t = 0 to 5; IRR is the rate at which NPV = 0; payback interpolates inside the year in which the cumulative net cash flow turns positive. Net cash flow = net income + depreciation (+ CAPEX in year 0). Tax is 0 in a year with a loss.
