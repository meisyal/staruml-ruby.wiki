Generalization is mapped into inheritance. The classes in the lower hierarchy inherit all attributes and method from the higher hierarchy. This class is called as a subclass. The class in the higher hierarchy is called a superclass. For example,

![Generalization](https://res.cloudinary.com/daokp8cnd/image/upload/v1477023950/staruml-ruby/generalization.png)

This extension will generate Ruby code below:

`super_class.rb`

```ruby
class SuperClass
  def initialize()
  end

  def to_s
    "Your string representation of the object will be written here."
  end
end
```

`sub_class.rb`

```ruby
class SubClass < SuperClass
  def initialize()
  end

  def to_s
    "Your string representation of the object will be written here."
  end
end
```