A class has also some methods. A method of a class has responsibility for processing a single task.

For example, this picture below shows methods of `Circle` class.

![Class Methods](https://res.cloudinary.com/daokp8cnd/image/upload/v1476926857/staruml-ruby/class-methods.png)

If you generate Ruby code with this extension, this extension will create a `.rb` file as well. The generated code of class methods is shown as follows:

`circle.rb`

```ruby
class Circle
  def initialize()
  end

  def getRadius
    # TODO(person name): Implement this method here.
  end

  def getArea
    # TODO(person name): Implement this method here.
  end

  def to_s
    "Your string representation of the object will be written here."
  end
end
```

Using default configuration, the extension generates methods; constructor and a to string instance methods as well. The methods will also be grouped by theirs visibility.