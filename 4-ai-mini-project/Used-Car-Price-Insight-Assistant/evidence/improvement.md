# Improvement: warning for unusually high kilometres

**Before:** 450,000 km was accepted with no warning, and the estimate (₹5.02 lakh) was higher than for 50,000 km (₹4.74 lakh).

**Change:** `src/validation.py` now warns when kilometres exceed the dataset's 99th percentile (170,000 km). A test was added to `tests/test_model.py`.

**After:** the same input shows a warning that the estimate is unreliable. The estimate itself is unchanged.

**Check:** the warning appears and the normal example has no warning (function run directly). The new test has not yet been run under pytest.
