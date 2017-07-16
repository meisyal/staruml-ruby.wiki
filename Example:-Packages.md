A package is a collection of classes. For example,

![Package](https://res.cloudinary.com/daokp8cnd/image/upload/v1477030053/staruml-ruby/package.png)

If you generate Ruby code of class diagram above, this extension will convert the package as a Ruby module. Ruby module is a folder which has a name. The folder name refers to package name. So, you will have `Geometry` folder that contains Ruby code of `Circle` and `Square` classes.

`geometry/circle.rb`

```ruby
module Geometry
  class Circle
    def initialize()
    end

    def to_s
      "Your string representation of the object will be written here."
    end
  end
end
```

`geometry/square.rb`

```ruby
module Geometry
  class Square
    def initialize()
    end

    def to_s
      "Your string representation of the object will be written here."
    end
  end
end
```

This example uses default configuration of the extension