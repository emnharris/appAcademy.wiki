# Test-driven Development (TDD)

Test-driven development is a strategy for developing programs that turns the program requirements into test cases. The point of TDD is to write code methodically and test thoroughly.

Below is a high-level overview of a basic TDD workflow to create a method. Once all four steps have been completed, we have completed one iteration of TDD. One iteration of the TDD cycle will work to add one "feature" to our method. We will keep making iterations until our method has complete coverage of all scenarios we can give it.

### When Should We Use TDD?
TDD is a popular development strategy to employ in the professional world. The methodical the process is. Adding one feature and one test at a time is indeed painstaking and tedious at times. If you are chomping at the bit to complete a method (like when you are facing a deadline) you will probably diverge from the TDD process and not follow it as strictly. However, you should follow it as best you can to be thorough!

You don't have to employ a true TDD workflow at this point in your programming careers, however you should at least have it in mind. The big picture idea to take away from this lesson is that you should think how a method should behave before writing it. If you are designing a method, you should think of example method calls for yourself. If you understand how the method should behave, then you have a clear goal in mind and the code you write should bring you closer to this goal.

When writing an example call about how a method should behave, we note its input (arguments) and output (return value). Designing an example call is like plotting start and end points on a map. After we have established the start and end, we can then choose the turns to take in the hope of reaching the end point.

Next we'll learn about RSPEC, a tool we can use to automate our testing and speed up the development process!

## TDD Basic Workflow

1. Write a new test.
2. Run all tests and check for fail.
   * The new test should fail. If it passes, it should be rewritten.
3. Make changes to the method to satisfy the tests.
4. Run all tests and check for pass.
   * If any tests fail, go to back step 3.
   * If all tests pass, but more test coverage is needed, go to step 1.

## TDD Example Workflow
Let's explore a TDD workflow more in depth with a real example. We will develop a method called `prime?`. The method should take in a number and return a Boolean indicating whether or not the number is a prime. A prime number is a number only divisible by two numbers: 1 and itself.


### Iteration 1: Write a new test

Add the first test. The test below will check if the method is correctly able to identify numbers that are not prime. Notice that the desired output is only about a **single requirement** for the method. There are multiple example cases, but they all test the same program requirement: the method should return false when the number is not prime.

```ruby
# TDD Iteration 1: return false if the number is not prime

# new test
prime?(6) # => false
prime?(8) # => false
prime?(9) # => false
```

### Iteration 1: Run all tests and check for new failure

Run the test to verify that it fails. This step seems trivial, but it is very important. If you have followed a true TDD cycle thus far, the test will almost certainly fail, as you have not yet implemented code to support the test. However, you cannot assume this is what will happen. **You need to know that the test can fail, otherwise it may not be testing anything at all.**

Imagine a scenario in which you unknowingly wrote a broken test that always passes. The bad test will give a false sense of security, and this can be very costly. Take a moment to verify that the new test fails.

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
This is what we want. TDD is driven by failure. This seems counterintuitive, but this is what makes TDD so thorough. A test is only valuable if it has more than one outcome. Now we know that the test has a possible failure outcome, and we can proceed.

### Iteration 1: Make changes to the method

Now it's time to code. Our goal is to change the method so that it satisfies the failing test. Now we run into another key principle of TDD. **Only make changes to the method that will support the test.** Do not add any extra functionality. Writing a minimal amount of logic at this stage will allow us to pass the test, help keep our code simple, and avoid over-engineering. Even if you anticipate further functionality requirements, save implementation for another iteration of the TDD cycle.

Now write some code to support the test at hand: checking if a number is not prime.

```ruby
# TDD Iteration 1: return false if the number is not prime

def prime?(num)
  (2...num).each do |i|
    return false if num % i == 0
  end
end
```
### Iteration 1: Run all tests

Now it's time to see if the changes have met the requirements. At this point, we must run all tests, even those from previous TDD iterations. It is important to run all tests to verify that the changes made did not break any existing functionality. If any tests fail, go back to the last stage and debug. If all tests pass, continue.

```ruby
# TDD Iteration 1: return false if the number is not prime

def prime?(num)
  (2...num).each do |i|
    return false if num % i == 0
  end
end

# desired output
prime?(6) # => false
prime?(8) # => false
prime?(9) # => false
```

```
prime?(6) # => false (PASS)
prime?(8) # => false (PASS)
prime?(9) # => false (PASS)
```

All of the tests are passing. At this point, consider adding more tests to the method. Although the current implementation of `prime?` is passing all tests, it lacks complete coverage. Additional iterations of TDD can fix this.

### Iteration 2: Write a New Test
Test whether the method can handle prime numbers correctly.

```ruby
# TDD Iteration 2: return true if the number is prime

prime?(2)   # => true
prime?(7)   # => true
prime?(11)  # => true
```

### Iteration 2: Run all tests and check for new failure

```ruby
# TDD Iteration 2: return true if the number is prime

def prime?(num)
  (2...num).each do |i|
    return false if num % i == 0
  end
end

# desired output
prime?(2)   # => true
prime?(7)   # => true
prime?(11)  # => true
```

```
prime?(2)   # => 2...2 (FAIL)
prime?(7)   # => 2...7 (FAIL)
prime?(11)  # => 2...11 (FAIL)
```

### Iteration 2: Make changes to the method

```ruby
# TDD Iteration 2: return true if the number is prime

def prime?(num)
  (2...num).each do |i|
    return false if num % i == 0
  end

  true
end
```
### Iteration 2: Run all tests and check for pass

```ruby
# TDD Iteration 2: return true if the number is prime

def prime?(num)
  (2...num).each do |i|
    return false if num % i == 0
  end

  true
end

# desired output
prime?(2)   # => true
prime?(7)   # => true
prime?(11)  # => true
```
```
prime?(2)   # => true (PASS)
prime?(7)   # => true (PASS)
prime?(11)  # => true (PASS)
```
### Iteration 3: Write a new Test
Make sure the method can handle numbers less than 2 properly.

```ruby
# TDD Iteration 3: return false if the number is less than 2, since 2 is the smallest prime

prime?(1)   # => false
prime?(0)   # => false
prime?(-42) # => false
```
### Iteration 3: Run all tests and check for failure
```ruby
# TDD Iteration 3: return false if the number is less than 2, since 2 is the smallest prime

def prime?(num)
  (2...num).each do |i|
    return false if num % i == 0
  end

  true
end

# desired output
prime?(1)   # => false
prime?(0)   # => false
prime?(-42) # => false
```
```
prime?(1)   # => true (FAIL)
prime?(0)   # => true (FAIL)
prime?(-42) # => true (FAIL)
```
### Iteration 3: Make changes to the method
```ruby
def prime?(num)
  return false if num < 2

  (2...num).each do |i|
    return false if num % i == 0
  end

  true
end
```
### Iteration 3: Run all tests and check for pass
```ruby
def prime?(num)
  return false if num < 2

  (2...num).each do |i|
    return false if num % i == 0
  end

  true
end

# desired output
prime?(1)   # => false
prime?(0)   # => false
prime?(-42) # => false
```
```
prime?(1)   # => false
prime?(0)   # => false
prime?(-42) # => false
```
After three TDD iterations, the method is ready.
