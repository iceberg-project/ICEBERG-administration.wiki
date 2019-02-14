# Introduction

There are a series of test that are required when developing software. These are called unit, component, integration and acceptance tests. Each test a different aspect of the development phase. They ensure the correct functionality of the system as well as the expected behavior in corner cases. This testing is separate and in addition to evaluation of the results for scientific validation. These test emphasize software quality and maintenance, and are of utmost importance to assure funders, beta-testers, and eventual community users that our products can be trusted. In addition, thorough testing at this stage makes the code more extensible and maintainable in the long run. 

To get started we will focus mainly on functional testing, but also consider usability, security, and performance which we will add tests for in future releases. The end goal is full compliance testing for certification.* 

Tests should not be written after the development phase, but at least in synch. This ensures that the developer is not biased from their own code when writing test cases.

Testing is incremental and as we move from unit test to acceptance tests, there will be a sense of replication and retesting. Despite that all steps are necessary and important.

Testing is automated through a system called Travis. The CI team will integrate your testing code with Travis on GitHub.  This system will eventually run all the tests from a pull request ( will not be done in a commit basis) and will report back whether the testing was completed correctly or not. 

The document continues with a more detailed description of each type of test.

# Unit Tests

Unit tests test the behavior of a single method or function. They are supposed to provide different inputs and verify the output. The test developer has to keep in mind a few things when writing a unit test. First, it should test all the common case inputs, Second, if there are branches, the test should check all possible outcomes of the branch. Third, test for inputs that are invalid. The last one is very important because it avoids false positive answers from the software.

Let’s say, for example, that you develop a function that does addition, subtraction and division. Multiplication is not supported. The function takes as input two number and a word such as ‘add’, ‘subtract’, ‘div’. A test should make sure that all arithmetic operations are correct, division with 0 produces the correct error message and a different word other than the three mentioned produce an error message.

Furthermore, unit tests test only the lines of code that do not call or interact with other components, methods or functions. For example, we are trying to test how the code of a function reacts based on the output of a called function. Instead of actually calling, we mock the call and return well known values that would trigger and test different parts of the code.

# Integration Test

Integration tests test how different part of the system work together. That includes internal component interactions, component interaction with the outside world, function or method integration.

The purpose of these tests to verify that when multiple parts of the code work together they do what is expected. Based on the last example, instead of mocking the called function the test now allows the call. Based on the result of the test, we can conclude whether the integration was successful or not.

Integration tests can lead to component level testing. When testing the interaction of different components we execute again an integration test.
Acceptance Test
This is the final test for a system. It tests whether the system is working according to its requirements. This test will be performed before a release of the software system.

# References

For more information about testing: [Software Testing Fundamentals](http://softwaretestingfundamentals.com/)

# Existing Unit tests

Unit tests exist in the Seals use case repo in the [experimental/data-design](https://github.com/iceberg-project/Seals/tree/experimental/data-design) branch.
