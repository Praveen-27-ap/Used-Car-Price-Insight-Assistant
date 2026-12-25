# Testing

Base input: 2015 Maruti Swift, 50,000 km, Petrol, Manual, First owner, Chennai. Run on 24 December 2026.

| # | Change to base input | Expected | Actual after improvement | Result |
|---|---|---|---|---|
| 1 | none | Estimate, no warning | ₹4.74 lakh | Pass |
| 2 | year 2018 | Higher than case 1 | ₹5.33 lakh | Pass |
| 3 | 2010, 150,000 km, Third owner | Lower than case 1 | ₹1.97 lakh | Pass |
| 4 | Hyundai i20, Bangalore | Estimate | ₹5.44 lakh | Pass |
| 5 | year 2025 | Rejected | Rejected | Pass |
| 6 | km -1 | Rejected | Rejected | Pass |
| 7 | brand Acme | Rejected | Rejected | Pass |
| 8 | fuel Electric | Warning | Warning | Pass |
| 9 | km missing | Rejected | Rejected | Pass |
| 10 | year 2015.5 | Rejected | Rejected | Pass |
| 11 | km 450,000 | Warning | Warning | Pass |
| 12 | km 450,000 | Lower price than case 1 | ₹5.02 lakh, higher | **Fail** |

**Total 12: 11 passed, 1 failed.** Before the improvement: 10 passed, 2 failed (cases 11 and 12).

**Why case 12 fails:** very few listings have such high kilometres, and a random forest does not guarantee that price falls as kilometres rise. The prediction logic was left unchanged.

## Automated tests (pytest)
**NOT RUN on the current code:** `pytest` and `streamlit` could not be installed (no network).

| Item | Status |
|---|---|
| pytest passed / failed / skipped | Not available |
| Coverage | Not measured |
| `test_app.py` (4 tests, needs Streamlit) | Not executed |
| Live Gemini test | Not executed (no key) |

A smoke check ran the functions in `test_ai.py` and `test_model.py` with a custom script: 30 ran without errors, 0 failed, 1 skipped. **This is not a pytest result.**

**[PENDING]** Run `pytest -v -rs --cov=src --cov=app` and paste the summary here.
