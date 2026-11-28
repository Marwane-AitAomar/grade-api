Q1 – Tests Analysis
1. Choose two tests and explain which behaviour they protect.
- test_simple_average(): Verifies that the simple average is calculated correctly.
- test_coefficients_are_used(): Verifies that coefficients are correctly considered when calculating the weighted average.

2. Which test would fail if somebody changed >= into > in module_status?

test_pass_mark_is_inclusive() would fail because it checks that a grade of exactly 10 is accepted. If >= were changed to >, a grade of 10 would no longer be validated


