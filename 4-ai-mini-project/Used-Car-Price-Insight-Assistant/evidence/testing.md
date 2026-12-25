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

Run `pytest -v -rs --cov=src --cov=app` and paste the summary here.

Run pytest -v -rs --cov=src --cov=app --cov-report=term-missing
============================= test session starts ==============================
platform linux -- Python 3.11.18, pytest-9.2.0, pluggy-1.7.0 -- /opt/hostedtoolcache/Python/3.11.18/x64/bin/python
cachedir: .pytest_cache
rootdir: /home/runner/work/Used-Car-Price-Insight-Assistant/Used-Car-Price-Insight-Assistant/4-ai-mini-project/Used-Car-Price-Insight-Assistant
plugins: anyio-4.16.0, cov-7.1.0
collecting ... collected 35 items

tests/test_ai.py::test_no_settings_means_no_provider PASSED              [  2%]
tests/test_ai.py::test_auto_detection PASSED                             [  5%]
tests/test_ai.py::test_openai_key_is_not_sent_to_a_different_url PASSED  [  8%]
tests/test_ai.py::test_bad_configuration[env0] PASSED                    [ 11%]
tests/test_ai.py::test_bad_configuration[env1] PASSED                    [ 14%]
tests/test_ai.py::test_bad_configuration[env2] PASSED                    [ 17%]
tests/test_ai.py::test_bad_configuration[env3] PASSED                    [ 20%]
tests/test_ai.py::test_openai_request_format PASSED                      [ 22%]
tests/test_ai.py::test_gemini_request_format PASSED                      [ 25%]
tests/test_ai.py::test_errors_raise_and_never_leak_the_key[reply0] PASSED [ 28%]
tests/test_ai.py::test_errors_raise_and_never_leak_the_key[reply1] PASSED [ 31%]
tests/test_ai.py::test_errors_raise_and_never_leak_the_key[reply2] PASSED [ 34%]
tests/test_ai.py::test_errors_raise_and_never_leak_the_key[reply3] PASSED [ 37%]
tests/test_ai.py::test_errors_raise_and_never_leak_the_key[reply4] PASSED [ 40%]
tests/test_ai.py::test_errors_raise_and_never_leak_the_key[reply5] PASSED [ 42%]
tests/test_ai.py::test_errors_raise_and_never_leak_the_key[reply6] PASSED [ 45%]
tests/test_ai.py::test_unreachable_endpoint PASSED                       [ 48%]
tests/test_ai.py::test_live_gemini SKIPPED (set RUN_LIVE_GEMINI=<you...) [ 51%]
tests/test_ai.py::test_key_whitespace_is_removed PASSED                  [ 54%]
tests/test_ai.py::test_unsendable_key_gives_readable_error PASSED        [ 57%]
tests/test_ai.py::test_long_history_starts_with_a_user_message PASSED    [ 60%]
tests/test_app.py::test_app_loads_and_predicts_without_ai PASSED         [ 62%]
tests/test_app.py::test_app_reports_incomplete_ai_settings PASSED        [ 65%]
tests/test_app.py::test_app_shows_ai_failure_and_keeps_estimate PASSED   [ 68%]
tests/test_app.py::test_server_starts PASSED                             [ 71%]
tests/test_model.py::test_name_splitting PASSED                          [ 74%]
tests/test_model.py::test_valid_input PASSED                             [ 77%]
tests/test_model.py::test_invalid_inputs_are_rejected PASSED             [ 80%]
tests/test_model.py::test_unusual_combination_warns PASSED               [ 82%]
tests/test_model.py::test_prediction_without_any_ai_key PASSED           [ 85%]
tests/test_model.py::test_newer_car_is_worth_more PASSED                 [ 88%]
tests/test_model.py::test_model_quality PASSED                           [ 91%]
tests/test_model.py::test_insights PASSED                                [ 94%]
tests/test_model.py::test_very_high_km_warns PASSED                      [ 97%]
tests/test_model.py::test_changed_inputs_mark_estimate_outdated PASSED   [100%]

================================ tests coverage ================================
_______________ coverage: platform linux, python 3.11.18-final-0 _______________

Name                  Stmts   Miss  Cover   Missing
---------------------------------------------------
app.py                  134     17    87%   35-37, 64-66, 76-78, 90, 94, 100, 108, 114, 152, 165-166
src/__init__.py           0      0   100%
src/ai/__init__.py        0      0   100%
src/ai/assistant.py       9      0   100%
src/ai/providers.py      98      5    95%   30, 62, 75-76, 78
src/data.py              31      1    97%   31
src/insights.py          48      7    85%   45, 56-57, 62-63, 67-68
src/model.py             50      0   100%
src/validation.py        37      2    95%   39, 47
---------------------------------------------------
TOTAL                   407     32    92%
=========================== short test summary info ============================
SKIPPED [1] tests/test_ai.py:113: set RUN_LIVE_GEMINI=<your key> to run
======================== 34 passed, 1 skipped in 52.38s ========================