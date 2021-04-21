## Why Automated Testing?
Manual testing can be tedious, repetitive, and — worst of all — vulnerable to both false positives and false negatives. The larger your code base is, the more chances there are for mistakes to occur. Relying on manual testing alone is not a sustainable solution when working on larger code projects written by multiple people. Enter automated testing.

When using automated testing, developers code **test suites**, or collection of test cases that are intended to show that a program demonstrates some specified set of behaviors. There are many libraries dedicated to doing this; the most popular one for Ruby is [RSpec](https://rspec.info/). Though it takes more time upfront to write and update code for test suite, the advantage is that we can instantly and easily test that code at any time from then on, in a way that will be simpler and more robust than doing it manually.

Testing is a huge topic that we'll learn more about later on. However, the core concept is simple: tests set up expectations of behavior and then check that the code meets expectations.

For now, our goal is to be able to interpret tests and understand the basics of RSpec, not necessarily write tests in RSpec.

## Anatomy of an RSpec project
To use RSpec, you must structure your project files in a certain way. Separate implementation code files from the testing files using `/lib` and `/spec` folders respectively. Another word for a "test" is a "spec" (short for "specification," because tests specify how our code should behave).

```
📁 example-project
   📁 lib
        📄 prime.rb
   📁 spec
        📄 prime_spec.rb
```
## How to Read Specs
Reading specs shouldn't be too hard; though they are code, they read very closely to English. For example, read the following spec for the `prime` method we covered in TDD; you can probably tell exactly what's going on:

```ruby
# /spec/prime_spec.rb
require "prime"

describe "prime? method" do
  it "should accept a number as an argument" do
    expect { prime?(7) }.to_not raise_error
  end

  context "when the number is prime" do
    it "should return true" do
      expect(prime?(7)).to eq(true)
      expect(prime?(11)).to eq(true)
      expect(prime?(13)).to eq(true)
    end
  end

  context "when the number is not prime" do
    it "should return false" do
      expect(prime?(4)).to eq(false)
      expect(prime?(9)).to eq(false)
      expect(prime?(20)).to eq(false)
      expect(prime?(1)).to eq(false)
    end
  end
end
```
Here are some core RSpec terms you'll see in every spec file:

* `describe`: names the method being tested
* `it`: expresses the expected behavior of the method being tested
* `expect`: shows how that behavior is tested

## How to Run RSpec
Install RSpec using the terminal:

`gem install rspec`

Make sure your file setup is correct and open the project location in VS Code.

   * ❗ Remember to use the WSL path, or the computer won't be able to use Ruby and your terminal commands will fail.

   * It should look something like this:

![Folder hierarchy VS Code](https://github.com/emnharris/appAcademy/blob/master/wiki/screenshots/RSpec-anatomy.PNG)

While still in the project file location, use the command `bundle install` to install the gems in `\Gemfile`.

Once everything is installed, you can run RSpec with the commmand `bundle exec rspec`.