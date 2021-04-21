# Test-driven Development (TDD)

Test-driven development is a strategy for developing programs that turns the program requirements into test cases. The point of TDD is to write code methodically and test thoroughly.

Below is a high-level overview of a basic TDD workflow to create a method. Once all four steps have been completed, we have completed one iteration of TDD. One iteration of the TDD cycle will work to add one "feature" to our method. We will keep making iterations until our method has complete coverage of all scenarios we can give it.

## TDD Basic Workflow

1. Write a new test.
2. Run all tests and check for fail.
   * The new test should fail. If it passes, it should be rewritten.
3. Make changes to the method to satisfy the tests.
4. Run all tests and check for pass.
   * If any tests fail, go to back step 3.
   * If all tests pass, but more test coverage is needed, go to step 1.

## TDD Example Workflow
Let's explore a TDD workflow for developing a method called `prime?`. The method should take in a number and return a Boolean indicating whether or not the number is a prime. A prime number is a number only divisible by two numbers: 1 and itself.


### Iteration 1: Write a new test

Let's add our first test. The test below will check if the method is correctly able to identify numbers that are not prime. Notice that the desired output is only about a **single requirement** for the method. There are multiple example cases, but they all test the same program requirement: the method should return false when the number is not prime.

```ruby
# TDD Iteration 1: return false if the number is not prime

# new test
prime?(6) # => false
prime?(8) # => false
prime?(9) # => false
```

### Iteration 1: Run all tests and check for new failure

Now that we have added a test, we should run the test to verify that it fails. This step seems trivial, but it is actually very important. If we have followed a true TDD cycle thus far, the test will almost certainly fail as we have not yet implemented code to support the test. However, we cannot assume. **We need to know that the test can fail, otherwise it may not be testing anything at all**.

Imagine a scenario in which we unknowingly wrote a broken test that always passes. If we don't have the expectation that the test should fail as soon as we add it, we will unwittingly add the broken test to our test suite. The bad test will give us false sense of security and this can be very deadly. Because false positives can be costly, let's take a moment to verify that our new test fails.

```ruby
# TDD Iteration 1: return false if the number is not prime

def prime?(num)

end

# desired output
prime?(6) # => false
prime?(8) # => false
prime?(9) # => false
```
```
prime?(6) # => nil (FAIL)
prime?(8) # => nil (FAIL)
prime?(9) # => nil (FAIL)
```