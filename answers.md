Q1 – Tests Analysis
1. Choose two tests and explain which behaviour they protect.
- test_simple_average(): Verifies that the simple average is calculated correctly.
- test_coefficients_are_used(): Verifies that coefficients are correctly considered when calculating the weighted average.

2. Which test would fail if somebody changed >= into > in module_status?

test_pass_mark_is_inclusive() would fail because it checks that a grade of exactly 10 is accepted. If >= were changed to >, a grade of 10 would no longer be validated

Q2. The Python version is written "3.14" with quotes. What would happen with an unquoted python-version: 3.10?
YAML may interpret the unquoted value 3.10 as a number (3.1) instead of the string "3.10". This could cause setup-python to select an incorrect Python version or fail to find the requested version.
Quotation marks ensure that 3.10 is interpreted as a string, preserving the exact Python version.
