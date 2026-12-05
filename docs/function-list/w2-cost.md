# W2 Costing and roll-up: Verified Vehicle Report
Fully derived from the W1 function list (`w1-function-list.md`), the effective priorities in the W4_Prioritization sheet (no priority changes are recorded there yet, so they equal the initial priorities) and the class Parameters:

- Person-hours = base hours x AI leverage factor + base hours x verification factor.
- AI leverage: FE 0.35, BE 0.7, INT 1.0. Verification factor: 0.15 when the EARS criterion is precise, 0.4 when it is vague.
- Rate: FE Junior 200.000 VND/h; BE and INT Senior 300.000 VND/h.

## Cost per L3 work item

| L3 ID | Feature | Layer | Base h | AI-adj. h | Verif. h | Person-hours | Band | Cost (VND) | Effective priority |
|---|---|---|---|---|---|---|---|---|---|
| FR-01-01-FE | F-01 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Must |
| FR-01-01-BE | F-01 | BE | 8 | 5.6 | 1.2 | 6.8 | Senior | 2.040.000 | Must |
| FR-01-02-FE | F-01 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Must |
| FR-01-02-INT | F-01 | INT | 4 | 4.0 | 0.6 | 4.6 | Senior | 1.380.000 | Must |
| FR-01-03-FE | F-01 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Must |
| FR-01-03-INT | F-01 | INT | 8 | 8.0 | 1.2 | 9.2 | Senior | 2.760.000 | Must |
| FR-01-04-FE | F-01 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Must |
| FR-01-04-BE | F-01 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Must |
| FR-01-05-FE | F-01 | FE | 8 | 2.8 | 1.2 | 4.0 | Junior | 800.000 | Should |
| FR-01-05-FE2 | F-01 | FE | 8 | 2.8 | 1.2 | 4.0 | Junior | 800.000 | Should |
| FR-01-05-BE | F-01 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Should |
| FR-01-06-BE | F-01 | BE | 16 | 11.2 | 2.4 | 13.6 | Senior | 4.080.000 | Could |
| FR-01-07-INT | F-01 | INT | 8 | 8.0 | 1.2 | 9.2 | Senior | 2.760.000 | Should |
| FR-01-07-BE | F-01 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Should |
| FR-01-08-FE | F-01 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Could |
| FR-01-08-INT | F-01 | INT | 8 | 8.0 | 1.2 | 9.2 | Senior | 2.760.000 | Could |
| FR-01-08-INT2 | F-01 | INT | 8 | 8.0 | 1.2 | 9.2 | Senior | 2.760.000 | Could |
| FR-01-08-BE | F-01 | BE | 16 | 11.2 | 2.4 | 13.6 | Senior | 4.080.000 | Could |
| FR-01-08-BE2 | F-01 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Could |
| FR-01-09-FE | F-01 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Must |
| FR-01-10-INT | F-01 | INT | 8 | 8.0 | 3.2 | 11.2 | Senior | 3.360.000 | Must |
| FR-01-11-INT | F-01 | INT | 8 | 8.0 | 1.2 | 9.2 | Senior | 2.760.000 | Should |
| FR-01-12-INT | F-01 | INT | 8 | 8.0 | 1.2 | 9.2 | Senior | 2.760.000 | Must |
| FR-01-13-BE | F-01 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Must |
| FR-01-13-FE | F-01 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Must |
| FR-02-01-BE | F-02 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Must |
| FR-02-02-INT1 | F-02 | INT | 16 | 16.0 | 2.4 | 18.4 | Senior | 5.520.000 | Must |
| FR-02-02-INT2 | F-02 | INT | 16 | 16.0 | 2.4 | 18.4 | Senior | 5.520.000 | Must |
| FR-02-02-BE2 | F-02 | BE | 8 | 5.6 | 3.2 | 8.8 | Senior | 2.640.000 | Must |
| FR-02-03-BE | F-02 | BE | 8 | 5.6 | 1.2 | 6.8 | Senior | 2.040.000 | Must |
| FR-02-04-BE | F-02 | BE | 16 | 11.2 | 6.4 | 17.6 | Senior | 5.280.000 | Must |
| FR-02-05-BE | F-02 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Should |
| FR-02-06-BE | F-02 | BE | 16 | 11.2 | 2.4 | 13.6 | Senior | 4.080.000 | Must |
| FR-02-07-BE | F-02 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Could |
| FR-02-07-INT | F-02 | INT | 8 | 8.0 | 1.2 | 9.2 | Senior | 2.760.000 | Could |
| FR-02-08-INT | F-02 | INT | 8 | 8.0 | 1.2 | 9.2 | Senior | 2.760.000 | Could |
| FR-02-08-BE | F-02 | BE | 8 | 5.6 | 1.2 | 6.8 | Senior | 2.040.000 | Could |
| FR-02-09-FE | F-02 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Must |
| FR-02-09-BE | F-02 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Must |
| FR-02-10-FE | F-02 | FE | 8 | 2.8 | 1.2 | 4.0 | Junior | 800.000 | Should |
| FR-02-10-BE | F-02 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Should |
| FR-03-01-FE | F-03 | FE | 8 | 2.8 | 1.2 | 4.0 | Junior | 800.000 | Must |
| FR-03-01-BE | F-03 | BE | 8 | 5.6 | 1.2 | 6.8 | Senior | 2.040.000 | Must |
| FR-03-01-BE2 | F-03 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Must |
| FR-03-02-FE | F-03 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Should |
| FR-03-02-BE | F-03 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Should |
| FR-03-03-FE | F-03 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Should |
| FR-03-03-BE | F-03 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Should |
| FR-03-04-FE | F-03 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Should |
| FR-03-04-BE | F-03 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Should |
| FR-03-05-FE | F-03 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Must |
| FR-03-05-BE | F-03 | BE | 8 | 5.6 | 1.2 | 6.8 | Senior | 2.040.000 | Must |
| FR-03-05-INT | F-03 | INT | 8 | 8.0 | 1.2 | 9.2 | Senior | 2.760.000 | Must |
| FR-03-06-FE | F-03 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Must |
| FR-03-06-BE | F-03 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Must |
| FR-03-07-FE | F-03 | FE | 8 | 2.8 | 1.2 | 4.0 | Junior | 800.000 | Must |
| FR-03-07-BE | F-03 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Must |
| FR-03-08-FE | F-03 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Should |
| FR-03-08-BE | F-03 | BE | 8 | 5.6 | 1.2 | 6.8 | Senior | 2.040.000 | Should |
| FR-03-08-BE2 | F-03 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Should |
| FR-03-08-INT | F-03 | INT | 8 | 8.0 | 1.2 | 9.2 | Senior | 2.760.000 | Should |
| FR-03-09-INT | F-03 | INT | 8 | 8.0 | 1.2 | 9.2 | Senior | 2.760.000 | Should |
| FR-03-10-FE | F-03 | FE | 4 | 1.4 | 0.6 | 2.0 | Junior | 400.000 | Should |
| FR-03-10-BE | F-03 | BE | 4 | 2.8 | 0.6 | 3.4 | Senior | 1.020.000 | Should |

## Roll-up per feature

| Feature | Name | L2 | L3 | Base h | Must p-h | Should p-h | Could p-h | In-scope p-h | In-scope cost (VND) | Must share | Transactional FP | Base h per FP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| F-01 | Verified Vehicle Identification & Status | 13 | 25 | 164 | 59.8 | 20.6 | 63.6 | 144.0 | 41.000.000 | 42% | 51 | 3.2 |
| F-02 | Market Price | 10 | 16 | 136 | 92.4 | 10.8 | 28.6 | 131.8 | 38.940.000 | 70% | 28 | 4.9 |
| F-03 | Sale Request & Preliminary Quote | 10 | 23 | 124 | 45.0 | 52.2 | 0.0 | 97.2 | 26.960.000 | 46% | 30 | 4.1 |
| **Project** | | **33** | **64** | **424** | **197.2** | **83.6** | **92.2** | **373.0** | **106.900.000** | **53%** | **109** | **3.9** |

## The three headline figures

| Scenario | Scope | Person-hours | Cost (VND) | Meaning |
|---|---|---|---|---|
| Committed | Must only | 197.2 | 56.560.000 | What the team guarantees to deliver — the Minimum Usable SubseT |
| Expected | Must + Should | 280.8 | 79.440.000 | The figure given to the client; the base cash flow for Session 8 |
| Ceiling | Must + Should + Could | 373.0 | 106.900.000 | If the Could contingency pool is never consumed |

## Threshold check (after W4)

| Indicator | Value | Threshold | Verdict |
|---|---|---|---|
| Must share of in-scope effort | 52.9% | at most 60% | PASS |
| Could share (contingency pool) | 24.7% | target 20% | PASS |
| In-scope effort vs team capacity | 373.0 p-h | at most 300 p-h | FAIL |
| Hidden technical work, share of effort | 26.1% | at least 10% | PASS |
| L3 rows above 16 hours | 0 | 0 | PASS |
| Feature count | 3 | 3 to 6 | PASS |
| Function-point cross-check: 212 FP (109 transactional + 103 data) x 3 h = 636 h, plus 56 h non-functional, = 692 h vs 424 bottom-up base h | 38.7% apart | at most 30% | REVIEW |
