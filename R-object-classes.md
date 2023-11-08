# R classes
In R, a "class" is a characteristic of an object that determines how it behaves and interacts with functions within the R environment.
Every object in R has a class attribute that defines its properties and the operations that can be performed on it.
Classes are a key part of R's object-oriented programming capabilities.

Here are some key points about classes in R:

1. **S3 Classes**: This is a more informal class system in R and is defined mainly by the `class()` attribute of an object.
   It allows for polymorphism, where the same function can behave differently for objects of different classes.
   For example, the `print()` function will give different outputs depending on whether it's printing a `data.frame`, a `matrix`, or a `factor`.

2. **S4 Classes**: This is a more formal and strict system compared to S3.
   It includes explicit class definitions, which can specify slots (essentially named components), and uses the `@` symbol to access them.
   S4 classes also support multiple inheritance.

3. **Reference Classes** (or R5): These are more similar to classes in traditional object-oriented programming languages.
   They are mutable objects, meaning their state can be changed after they are created.
   They allow for reference semantics in R.

An example of defining a simple S3 class might be:

```R
# Creating a simple S3 object
my_vector <- 1:10
class(my_vector) <- "my_class"

# Generic function that behaves differently for "my_class"
print.my_class <- function(x) {
  cat("This is an object of class 'my_class':\n")
  print.default(x)
}

# Now printing my_vector calls the custom print function
print(my_vector)
```

For S4, it's a bit more complex:

```R
# Defining a new S4 class
setClass("Person", 
         slots = list(name = "character", age = "numeric"))

# Creating an instance of the S4 class
john <- new("Person", name = "John", age = 30)

# Accessing slots
john@name
john@age
```

Reference Classes would be defined and used like this:

```R
# Defining a reference class
Person <- setRefClass("Person",
                      fields = list(name = "character", age = "numeric"))

# Creating an instance of the reference class
john <- Person$new(name = "John", age = 30)

# Accessing fields
john$name
john$age

# Methods can be defined that can modify the fields
Person$methods(
  celebrate_birthday = function() {
    age <<- age + 1
    cat(paste0("Happy birthday ", name, "! You are now ", age, " years old.\n"))
  }
)

# Using the method
john$celebrate_birthday()
```

# DETAILS ON S4 classes

**What Are S4 Classes?**

S4 classes are a way of organizing data and functions in R. Think of a class as a template for a kind of data object, like defining what a "Car" is supposed to be. It specifies what information (like color, brand, and horsepower) should be included and what actions (functions) you can do with it, like drive or refuel.

**Key Elements of S4 Classes:**

1. **Slots**: These are like predefined placeholders for specific pieces of information. When you define a "Car" class, you might have slots for "color," "brand," and "horsepower."

2. **Methods**: These are functions that are specifically designed to work with objects of the S4 class. So, if you have a "Car" object, you might have a method called "drive" that only works with "Car" objects.

3. **Formality**: S4 classes are strict about what you put in those slots. You can't just decide to add a new piece of information on the fly. If it's not in the class definition, you can't add it to an object of that class without altering the class template itself.

**Creating an S4 Class:**

When you create an S4 class, you are essentially writing out a blueprint for your data. Here's a simple example in more conversational terms:

```r
setClass(
  "Car",                          # Here's our template for "Car"
  slots = list(                    # We're listing the pieces of information we want.
    color = "character",           # The color slot will store text (like "red").
    brand = "character",           # The brand slot will also store text (like "Toyota").
    horsepower = "numeric"         # The horsepower slot will store numbers.
  )
)
```

**Creating an Object of an S4 Class:**

Once you have your blueprint, you can make a specific "Car" object:

```r
my_car <- new("Car", color = "red", brand = "Toyota", horsepower = 150)
```

Now `my_car` is an object that follows the "Car" blueprint: it's red, it's a Toyota, and it has 150 horsepower.

**Accessing and Modifying Data:**

You use a special symbol, `@`, to access or change the data in those slots:

```r
my_car@color      # Get the color of the car, which would be "red".
my_car@color <- "blue"  # Change the color to "blue".
```

**Defining Methods for S4 Classes:**

Methods let you define actions for your objects. For example, you could define a method that "starts" the car. Here's a quick look at how you'd set up such a function:

```r
setGeneric("start", function(car) standardGeneric("start"))

setMethod("start", "Car", function(car) {
  message("The ", car@brand, " car has started!")
})
```

Now when you call `start(my_car)`, it will print a message saying the Toyota car has started.

That's a rundown of S4 classes in R using straightforward language. They're a structured way to keep your data organized and to define what you can do with that data.


# Differences between $ (S3) and @ (S4) operators

In R, `$` and `@` are operators used to access elements inside more complex structures, but they serve different roles:

1. **`$` Operator:**
   - The `$` operator is used with lists and data frames to access their elements by name. For example, if you have a data frame named `df`, you can access its column named `age` with `df$age`.
   - It's also used with reference classes (sometimes referred to as R5 classes) to access fields and methods.

2. **`@` Operator:**
   - The `@` operator is specific to S4 objects and is used to access the slots within S4 class objects. For instance, if you have an S4 object `car` of class `Car` that has a slot named `color`, you would access it with `car@color`.
