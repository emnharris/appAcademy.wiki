**Exceptions** are what Ruby uses to deal with errors or other unexpected events. Here are two examples of classic exceptions or errors that will halt execution:

```ruby
def my_method(arg_1, arg_2)
  puts arg_1
  puts arg_2
end
```
```
ArgumentError: wrong number of arguments (given 1, expected 2)
```

***

```ruby
5 + nil
```
```
TypeError: nil can't be coerced into Integer
```

## Handling Exceptions
Upon reaching an exception, Ruby's default behavior is to terminate the program. However, we can also define our own behavior to handle exceptions.

Take some isolated code that is vulnerable to an exception:
```ruby
10 / num
puts "finished"
```
What if num is 0?
```
ZeroDivisionError: divided by 0
```

Reaching the ZeroDivisionError exception would halt execution of the program, and we would never get to reach the final puts "finished." This could be deadly if there is some critical code after the exception that we still want to execute, regardless of the fact we got an exception.

With that in mind, let's redesign this code to handle division by zero more gracefully. We'll need to use a new structure that is specific to handling exceptions, `begin...rescue`.

The code in the `begin` block will execute until an exception is reached. Once an exception is reached, the execution will immediately jump to `rescue`. If no exception is met, the `begin` block will never trigger in the first place.

```ruby
num = 0

begin
  puts "dividing 10 by #{num}"
  ans = 10 / num
  puts "the answer is #{ans}"
rescue
  puts "There was an error with that division."
end

puts "--------"
puts "finished"
```
dividing 10 by 0:
```
There was an error with that division.
--------
finished
```

## Raising Exceptions
By now, you're probably familiar with native exceptions like ZeroDivisionError. You can also define your own exceptions.

Say we wrote this method:
```ruby
def format_name(first, last)
  first.capitalize + " " + last.capitalize
end

format_name("grace", "HOPPER") # => "Grace Hopper"
```
It's obvious how this method should be used. That is, we ought to pass in two strings when calling `format_name`. But this is still prone to misuse:
```
format_name(42, true) # => NoMethodError: undefined method `capitalize' for 42:Integer
```
This code will reach a native exception, but it could be better. We want the exception message to really describe how our `format_name` method was misused. Right now, the error message really pertains to misuse of `capitalize`. The current exception message is also uncomfortable because it exposes the inner implementation details of our `format_name` method. For someone that is calling our method, maybe we don't want them to know what operations we do inside. If they have intelligence of the inner workings of our method, they could use that knowledge to deduce how to break our code.

Let's implement a custom exception for `format name` that addresses the exception. As we want to raise an exception when the arguments are not strings, we'll need a quick aside on how to check data type:
```ruby
"hello".instance_of?(String)  # => true
42.instance_of?(String)       # => false
```

Let's use this to rewrite `format_name`:
```ruby
def format_name(first, last)
  if !(first.instance_of?(String) && last.instance_of?(String))
    raise "arguments must be strings"
  end

  first.capitalize + " " + last.capitalize
end

first_name = 42
last_name = true
begin
  puts format_name(first_name, last_name)
rescue
  # do stuff to rescue the "arguments must be strings" exception...
  puts "there was an exception :("
end
```
In the code above, `raise` is how we can make exceptions manually. You'll commonly hear the phrase "raise an error" or "raise an exception" to refer to this.

To recap quickly:

* `raise` is how we bring up an exception
* `begin...rescue` is how we react to that exception