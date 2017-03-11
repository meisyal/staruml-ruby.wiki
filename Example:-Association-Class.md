A class can have a relationship with another class. One of relationship between classes is association. For example, there are two classes associated each other, `Class1` and `Class2`.

![Association Class](http://res.cloudinary.com/daokp8cnd/image/upload/v1489220060/staruml-ruby/class-association.png)

If you generate Ruby code using this extension, there will be two separated `.rb` files:

`class1.rb`

```ruby
require_relative 'class2.rb'

class Class1
  attr_accessor :class2

  def initialize()
    @class2 = Class2.new
  end

  def to_s
    "Your string representation of the object will be written here."
  end
end
```

`class2.rb'

```ruby
require_relative 'class1.rb'

class Class2
  attr_accessor :class1

  def initialize()
    @class1 = Class1.new
  end

  def to_s
    "Your string representation of the object will be written here."
  end
end
```