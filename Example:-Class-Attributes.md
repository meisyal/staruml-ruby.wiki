A class has some attributes. An attribute of a class means data members of an object. It can be a public, private, or protected attribute.

For example, this picture below shows attributes of `Author` and `Book` classes.

![Class Attributes](https://res.cloudinary.com/daokp8cnd/image/upload/v1476926138/staruml-ruby/class-attributes.png)

If you generate Ruby code with this extension, this extension will create two separated .rb files as well. The generated code of class attributes is shown as follows:

`author.rb`

```ruby

class Author
  def initialize(name, email)
    @name = name
    @email = email
  end

  private
    def name
      @name
    end

    def name=(value)
      @name = value
    end

    def email
      @email
    end

    def email=(value)
      @email = value
    end

  def to_s
    "Your string representation of the object will be written here."
  end
end
```

`book.rb`


```ruby
class Book
  def initialize(name, price, qty)
    @name = name
    @price = price
    @qty = qty
  end

  private
    def name
      @name
    end

    def name=(value)
      @name = value
    end

    def price
      @price
    end

    def price=(value)
      @price = value
    end

    def qty
      @qty
    end

    def qty=(value)
      @qty = value
    end

  def to_s
    "Your string representation of the object will be written here."
  end
end
```

The extension generates setter and getter methods for attributes, constructor, and a to string instance method, by default. Setter and getter methods are grouped by theirs visibility.