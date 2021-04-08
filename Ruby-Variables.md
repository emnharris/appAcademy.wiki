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