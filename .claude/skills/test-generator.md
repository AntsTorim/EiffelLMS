# Test Generator

Generate comprehensive unit tests for the specified code.

## Requirements

1. **Framework**: Use Python's `unittest` framework (matching existing tests in psyst_test.py)

2. **Test Coverage**: Include tests for:
   - Normal/happy path scenarios
   - Edge cases and boundary conditions
   - Error conditions and exceptions
   - Invalid inputs
   - State changes and side effects

3. **Test Structure**: Follow the existing pattern:
   - Use descriptive test method names (test_*)
   - Include docstrings explaining what each test verifies
   - Use setUp() for test fixtures when appropriate
   - Use appropriate assertions (assertEqual, assertAlmostEqual, assertRaises, etc.)

4. **Test Quality**:
   - Each test should be independent
   - Use clear, descriptive assertions
   - Test one thing per test method
   - Include comments for complex test logic

5. **Integration**:
   - Follow the style and patterns from psyst_test.py
   - Use similar naming conventions
   - Ensure tests are runnable with `python -m unittest`

Please specify which class, method, or module you'd like me to generate tests for.
