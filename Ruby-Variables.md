We assign names to objects that our program deals with (e.g., [object-oriented programming](https://www.freecodecamp.org/news/object-oriented-programming-concepts-21bb035f7260/)). In Ruby, we do this with the assignment operator, `=`.

```ruby
number = 1   # assigns the variable "number"
```
Note that variables are just names for objects, not the objects themselves.

Variables can be reused and reassigned:
```ruby
number = 4
number = number * 3
puts number + 2
```
```
14
```

Name variables in a way that makes sense. Ruby traditionally uses _**camel case**_ or _**underscores**_ for naming multiword variables:
```ruby
camelCase = 1  # note, we don't start with caps, that's for methods

underscore_variable = 1
```
Ruby evaluates the expression on the right before it assigns it to a variable.

## Default Arguments

As you are writing methods there are times where you may want to make an argument optional. In this scenario, we can assign a default value in the parameter list:

```ruby

def repeat(message, num=1)   # default value of num = 1
    message * num
end

p repeat("hi") # => "hi"
p repeat("hi", 3) # => "hihihi"
```
The repeat method above has an optional num argument. If we call repeat without explicitly passing in a value for num, num will be implicitly passed in with the value 1. This is useful for implementing methods with a default behavior.

We are free to use any default value for an optional argument, so the possibilities are endless. A fairly common design pattern is to set an argument to `nil` by default and have logic based on that scenario:

```ruby
def greet(person_1, person_2=nil)
    if person_2.nil?
        p "Hey " + person_1
    else
        p "Hey " + person_1 + " and " + person_2
    end
end

greet("Ada") # => "Hey Ada"
greet("Ada", "Luna") # => "Hey Ada and Luna"
```