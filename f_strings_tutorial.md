# Introduction to F-Strings

Every programming language has **functions or instruments** to handle strings. **Python** as a modern programming language has great features to handle strings. **F-strings** are part of this beautiful syntax and example of **syntactic feature**. Let's start with examples:


***Intro***:
In this example, you will define two variables, which are *name* and *surname*.
These variables store the text *"Lorem İpsum"* and then will combine them in new variable named *full_name*, then **print** the *full_name*

```Python
# Definition of variables
name = "George"
surname = "Smith"

# F-string combination
full_name = f"{name} {surname}"

# Last print statement
print(full_name)

```
In this example, you have created variables which are *name* and *surname*. Then, you could combine it with an **f** letter. ***You need to put “f” to the beginning of the string*** to get united result which is a **f-string**. Here it combines and prints the *full_name* variable as this

***Output***:
```
George Smith
```

**F-strings** mean **Formatted String Literals**,
which are manuplated, readable result strings in **Python**. There are alternatives, but you could practise this usage for its practical way and pythonic system. After the 3.6 version of **Python**, it has become one of the best syntax instrument, fast and a standard practice in the **Python** community.

Another example will make it clearer to understand.

***Intro***: In this example, you create three variables *number*, *other_number* and *result*. As in example before, you will hold the first two variable in *result* a last variable. Then, finally, you could print it.

```Python
# Definition of variables
number = 7
other_number = 42

# Last result variable that is combined with number and other number variables. Notice variable and "f" usage.
result = f"The number {number} multiplied by {other_number} is {number * other_number}."

# Lastly printing the result
print(result)
```

***Output***:
```
The number 7 multiplied by 42 is 294.
```

***Note***: In ***Python***, for convenience, any variable can be assigned using '=', and there is no distinction between strings and numbers during the assignment process.

***Important***: 
This output is the printed last string. As you can see, when ***you put “f” to the beginning of the string***, you may insert your defined variables with **{}** and it works with strings, integers and floats inside curly brackets. Inside curly brackets, you could use operators and normal python calculation instruments.


Another example with casual approach to combine variables in strings and comparing it with **F-string** syntax instrument.

```Python
# Definition of variables
string_1 = "Hello"
string_2 = "World"

# Old way to combine variables with "+" operator.
previous_way = string_1 + ", " + string_2 + "!"

# Printing old way string
print(previous_way)


# Our target method to combine variables into f-string
combined = f"{string_1}, {string_2}!"

# Lastly printing combined f-string
print(combined)
```

***Output***:
```
Hello, World!
Hello, World!
```

## Why do you use this format in Python ? 

Because in **Python** , general usage is to create more effortless syntax and abstract the functionality into more understandable code chunks. That way, you could make it more united to understand and write better performant code.

```
previous_way = string_1 + ", " + string_2 + "!"
```

This is the usage without **F-string**. Therefore, in the background, usage of **“f”** makes a similar operation and hides the details. You would need to use the “+” operand with every space. This could be tiresome for large strings. And as you can see, it seems more professional and readable with **F-string** synthatic feature.

