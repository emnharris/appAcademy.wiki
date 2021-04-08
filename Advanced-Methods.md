# Common Enumerable Methods
Enumerable methods essentially use `each` and a block to iterate through elements of an object. In that block, you may define what you want the method to do with every element of a collection. Ruby has loads of useful built-in methods to use, including these enumerable methods. Note that many of them are Boolean methods that return `true`, `false`, or `nil`.

Reference [Ruby Docs](https://ruby-doc.org/core-3.0.1/Enumerable.html) for more complete documentation of every enumerable method available in Ruby.

#### `all?`

Returns `true` when all elements passed into the block result in `true`.

```ruby
p [2, 4, 6].all? { |el| el.even? }  # => true
p [2, 3, 6].all? { |el| el.even? }  # => false
```
#### `any?`
Returns `true` when at least one element passed into the block results in `true`.

```ruby
p [3, 4, 7].any? { |el| el.even? }  # => true
p [3, 5, 7].any? { |el| el.even? }  # => false
```
#### `none?`
Returns `true` when no elements result in `true` when passed into the block.

```ruby
p [1, 3, 5].none? { |el| el.even? } # => true
p [1, 4, 5].none? { |el| el.even? } # => false
```
#### `one?`
Returns `true` when exactly one element results in `true` when passed into the block.

```ruby
p [1, 4, 5].one? { |el| el.even? }  # => true
p [1, 4, 6].one? { |el| el.even? }  # => false
p [1, 3, 5].one? { |el| el.even? }  # => false
```

#### `count`
Returns a number representing the count of elements that result in true when passed into the block.

```ruby
p [1, 2, 3, 4, 5, 6].count { |el| el.even? }    # => 3
p [1, 3, 5].count { |el| el.even? }             # => 0
```

#### `sum`
Returns the total sum of all elements.

```ruby
p [1, -3, 5].sum   # => 3
```
#### `max` and `min`
Return the maximum or minimum elements.

```ruby
p [1, -3, 5].min    # => -3
p [1, -3, 5].max    # => 5
p [].max            # => nil
```

#### `flatten`
Returns the one-dimensional version of any multi-dimensional array.

```ruby
multi_d = [
    [["a", "b"], "c"],
    [["d"], ["e"]],
    "f"
]

p multi_d.flatten   # => ["a", "b", "c", "d", "e", "f"]
```