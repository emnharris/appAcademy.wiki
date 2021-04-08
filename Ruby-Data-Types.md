# Navigation
* [Numbers](https://github.com/emnharris/appAcademy/wiki/Ruby-Data-Types#numbers)
* [Strings](https://github.com/emnharris/appAcademy/wiki/Ruby-Data-Types#strings)
* [Booleans](https://github.com/emnharris/appAcademy/wiki/Ruby-Data-Types#booleans)
* [Symbols](https://github.com/emnharris/appAcademy/wiki/Ruby-Data-Types#symbols)
* [Arrays](https://github.com/emnharris/appAcademy/wiki/Ruby-Data-Types#arrays)
* [Hashes](https://github.com/emnharris/appAcademy/wiki/Ruby-Data-Types#hashes)

# Numbers
Numbers in Ruby can be integers like `5` or decimals (_**floats**_) like `5.0`.

You can use regular math operators like `+`, `-`, `*`, and `/` to add, subtract, multiply, and divide numbers.

You can also use special operators like _**modulo**_, or `%`, which returns the remainder.
```ruby
5 % 2
```
```
1
```
> _**A note on style:**_ use spaces around operators except in a few special cases, like the exponent operator `**`.

Calculations using **_only integer numbers_** will return **_integers_**.
```ruby
5 / 2
```
```
2
```
If **_any_** of the numbers is a _**float**_, the answer will return as a **_float_**.
```ruby
5 / 2.0
```
```
2.5
```
To denote an inclusive _**range**_ of numbers, use the notation `(max..min)`
```ruby
(1..3).each |num|
  puts num
end
```
```
1
2
3
```
To make the range noninclusive, just add a dot: `(max...min)`
```ruby
(1...3).each |num|
  puts num
end
```
```
1
2
```
To turn a number variable into a string so you can concatenate it with another string, use `.to_s`

# Strings
Strings are objects representing text, and they are enclosed in quotes:
```ruby
"This is a string."
'This is also a string.'
```
You can _**concatenate**_, or tie together, strings just like you would add numbers.
```ruby
"kit" + "ten"
```
```
kitten
```
A better (and more common) way to do this, though, is _**string interpolation**_.
```ruby
name = "Ada"
puts "Hello, #{name}!"
```
```
Hello, Ada!
```
The text inside the curly brackets is treated as code within the string. Note that string interpolation only works in strings declared with double quotes.

Another thing to note is that _**escape sequences**_ only work with double quotes too:
```ruby
puts "one\ntwo\nthree"
```
```
one
two
three
```
Kinda seems like you should just stick to double quotes whenever possible, huh?

You can also multiply strings:
```ruby
"cats " * 3
```
```
cats cats cats 
```

You can _**index**_ the characters in a string, starting at zero:

```ruby
cat = "Kirito"

puts cat[0]
puts cat[1]
puts cat[2]
```
```
K
i
r
```

## Some useful built-in methods for strings:

`.upcase`  | capitalizes every character in a string

`.downcase`   | lowercases every character in a string

`.capitalize`   | capitalizes the first character in a string

`.length`   | returns the number of characters in a string

`.reverse`   | returns the original string, reversed

## Some Ruby escape sequences:

`\"` | double quote

`\\` | single backslash

`\r` | carriage return

`\s` | space

`\t` | tab

`\n` | new line

# Booleans

Booleans are the states of `true`, `false`, and `nil`.

> Fun fact: methods that end in `?` are expected to return a Boolean.

> Fun fact: Boolean values always have the same **object id** (see [Symbols](https://github.com/emnharris/appAcademy/wiki/Ruby-Data-Types#symbols) below).

# Symbols
Symbols are written with preceding colons, like this: `:symbol`. Name symbols with underscores instead of spaces if using more than one word.

Symbols will seem like strings because they often read like text, but actually they are _**unique identifiers**_ that are considered _**code**_, not data.

Symbols will create and reuse a unique object, whereas a string will create a new object every time. Consider this code:

```ruby
"string".object_id
"string".object_id
"string".object_id
"string".object_id

```
```ruby
70358630335100   # different
70358640625960   # object ids
70358644379620   # every
70358645671390   # time
```

Now look at what happens when we do this with a symbol: 

```ruby
:symbol.object_id
:symbol.object_id
:symbol.object_id
:symbol.object_id

```
```ruby
1086748   # same
1086748   # object id
1086748   # every
1086748   # time
```

The `object_id` is a unique id that Ruby uses internally in order to keep track of all the objects in program.

Because symbols are ideal for hash keywords, there is a quick and easy notation for setting up hashes, minus the hash rocket:

```ruby
patient = {
   first: Emily,
   last: Harris,
   age: 27,
   insured: true
}
```

# Arrays
Arrays are objects that contain other objects; they can contain lots of things: numbers, strings, Booleans, symbols, even other arrays.

Denote an array with square brackets and commas between the array items: 
```ruby
array = [1, true, "three", :four]
```
Here is an example of a nested array:
```ruby
[
   [1, 2, 3],
   [4, 5, 6],
   [7, 8, 9],
   [0]
]
```
You can think of nested arrays as tables with rows and columns.

Arrays have a defined order, so you can retrieve items starting at the zero position.
```ruby
cats = ["Kirito", "Kazuto", "Ada"]

puts cats[1]
```
```
Kazuto
```
We can set positions in an array using indices too:
```ruby
cats = ["Kirito", "Kazuto", "Ada"]
cats[2] = "Luna"

puts cats[2]
```
```
Luna
```

We can also perform operations on arrays, such as adding arrays to each other:  

```ruby
[11, 22] + [33, 44]   # adding arrays
```
```
[11, 22, 33, 44]
```
... subtracting arrays from each other:
```ruby
[11, 22, 33, 44] - [33, 44] 
```
```
[11, 22]
```
... or multiplying an array by a number:
```ruby
["pizza", "salad"] * 2
```
```
["pizza", "salad", "pizza", "salad"]
```
## Some more simple array operations:

`[array1] & [array2]`   | find the values present in both arrays

`.first`   | retrieve the first element of an array

`.last`   | retrieve the last element of an array

`.length`   | return the length of an array

`.sort`   | put elements of an array in position from least to greatest

`.compact`   | remove `nil` values from an array and slide elements into the empty positions

`.index(element)`   | return the index position of an element in an array

`. rotate(num)   | rotate the position of an array's elements to the right `num` times

`.transpose`   | turn the "row" array elements into "column" arrays


# Hashes
Hashes are like dictionaries: they look things up (_**values**_) using input tied to the lookup value (_**keys**_). Hashes can have as many key/value pairs as you like. Like arrays, you can have hashes with different kinds of data types, you can assign/overwrite specific values in a hash, merge the values of multiple hashes into one hash...

Here is an example of declaring a hash. Note the curly braces and the "hash rocket" used to associate the key with the value:
```ruby
french = { "one" => "un", "two" => "deux", "three" => "trois" }
```

Here is a newer syntax for declaring hashes with symbol keywords that is commonly seen:

```ruby
french = { one: "un", two: "deux", three: "trois" }
```

We can look up values:
```ruby
french = { "one" => "un", "two" => "deux", "three" => "trois" }

puts french["two"]
```
```
deux
```

If you have a method that accepts a hash as an argument, you can omit the braces when passing in the hash:

```ruby
def method(hash)
    p hash  # {"location"=>"SF", "color"=>"red", "size"=>100}
end

method({"location"=>"SF", "color"=>"red", "size"=>100})

#This also works:
method("location"=>"SF", "color"=>"red", "size"=>100)
```
This can really clean things up when you have other arguments before the hash:

```ruby
def modify_string(str, options)
    str.upcase! if options["upper"]
    p str * options["repeats"]
end

# less readable
modify_string("bye", {"upper"=>true, "repeats"=>3}) # => "BYEBYEBYE"

# more readable
modify_string("bye", "upper"=>true, "repeats"=>3)   # => "BYEBYEBYE"
```
Combining this with the default arguments we covered in the previous section can make our code even more flexible:

```ruby
def modify_string(str, options={"upper"=>false, "repeats"=>1})
    str.upcase! if options["upper"]
    p str * options["repeats"]
end

modify_string("bye")   # => "bye"
modify_string("bye", "upper"=>true, "repeats"=>3)   # => "BYEBYEBYE"
```

## Some useful methods for hashes:
`{ hash1 }.merge({ hash2 })`   | merge two hashes together

`.fetch(key)` | look up a value (same thing as square brackets)

`hash.keys` | return an array of all the keys a hash knows

`.length` or `.size` | returns the number of key/value pairs a hash has
