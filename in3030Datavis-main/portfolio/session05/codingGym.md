---
id: litvis

narrative-schemas:
  - ../../lectures/narrative-schemas/teaching.yml
---

@import "../../lectures/css/datavis.less"

<!-- Everything above this line should probably be left untouched. -->

# Coding Gym 5 : Boolean Operators and Filtering

_These exercises are designed to help you build confidence programming with Elm. They assume no prior experience of coding in any language other than that arising from previous weeks of this module. This document is designed to be viewed in VSCode with litvis so you can add your own code blocks to answer each question._

## 5.1. Boolean Operators

Most of the operators and expressions you have created so far in Elm have been to derive either new numbers or new strings from existing numbers and strings (e.g. `3 + 4 * 5` or `"hot" ++ " potatoes"`). We can also create expressions that evaluate to either a Boolean `True` or `False`. For example:

```elm {l}
isDatavis : String -> Bool
isDatavis moduleCode =
    moduleCode == "INM402" || moduleCode == "IN3030"
```

which we can test with shorthand 'triple hat' notation:

^^^elm r=(isDatavis "IN1007")^^^

^^^elm r=(isDatavis "IN3030")^^^

Valid Boolean operators include:

| Operator | Description                           | Example                                           |
| -------- | ------------------------------------- | ------------------------------------------------- |
| `==`     | 'Equal to' test                       | `moduleCode == "IN3030"`                          |
| `/=`     | 'Not equal to' test                   | `moduleCode /= "IN3030"`                          |
| `<`      | 'Less than' test                      | `age < 18`                                        |
| `>`      | 'Greater than' test                   | `record > 0`                                      |
| `<=`     | 'Less than or equal to' test          | `population <= 50000`                             |
| `>=`     | 'Greater than or equal to' test       | `temperature >= 30`                               |
| `&&`     | 'AND' operator                        | `temperature > -5 && temperature <= 30`           |
| `‖`      | 'OR' operator                         | `moduleCode == "INM402" ‖ moduleCode == "IN3030"` |
| `not`    | Negate (reverse) a Boolean expression | `not (favourite == "cat")`                        |

{(task|}

Using Boolean operators, write functions to do the following. You should also add test functions to check they behave as you expect them to (you can use triple hat notation as above or write your own functions in code blocks).

- Determine if a number provided as a parameter is positive or not
- Determine if a string provided as a parameter matches the word `petrichor`
- Determine if a number provided as a parameter is odd (hint, have a look at [modBy](https://package.elm-lang.org/packages/elm/core/latest/Basics#modBy) to help.)
- Determine if a list of numbers provided as a parameter has at least 2 entries
- Determine if a number is not divisible by 5 and is even.

{|task)}

```elm {l r}
-- Exercise 1: Positive number
isPositive : Int -> Bool
isPositive number =
    number > 0


-- Exercise 2: Matches petrichor
isPetrichor : String -> Bool
isPetrichor word =
    word == "petrichor"


-- Exercise 3: Odd number
isOdd : Int -> Bool
isOdd number =
    modBy 2 number /= 0


-- Exercise 4: List has at least 2 entries
hasAtLeastTwo : List number -> Bool
hasAtLeastTwo numbers =
    List.length numbers >= 2


-- Exercise 5: Not divisible by 5 AND even
isNotDivisibleBy5AndEven : Int -> Bool
isNotDivisibleBy5AndEven number =
    modBy 5 number /= 0 && modBy 2 number == 0
```

## 5.2. Filtering Lists

Functions that take a value as input and return either `True` or `False` like the ones you have created in the previous task are called _predicates_. They can be usefully applied to a list of items, _filtering_ the values where the predicate is `True`. For example:

```elm {l r}
smallNumbers : List Int
smallNumbers =
    List.filter (\n -> n > 0 && n < 10) (List.range -100 100)
```

{(task|}

Filter the following lists using the predicates you created in the previous task:

- Filter only the positive numbers in `List.range -100 40`
- Filter only words that match `petrichor` in the following list `["pet rich or", "tiddles", "abc123", "systemDefault", "petrichor", "18Jan2023"]`
- Filter only even numbers in `List.range 1 40`
- Filter only lists of at least 2 entries from the following list of lists:

  ```elm
  [[1,2], [10,11,21,24], [], [0,0,0,0,0,0], [0], [-1,-2,-3]]
  ```

- Provide a list of all the even numbers between 1 and 40 inclusive that are not divisible by 5

{|task)}

```elm {l r}

-- Exercise 1: Filter positive numbers
positiveNumbers : List Int
positiveNumbers =
    List.filter isPositive (List.range -100 40)

-- Exercise 2: Filter words matching petrichor
petrichorWords : List String
petrichorWords =
    List.filter isPetrichor
        ["pet rich or", "tiddles", "abc123", "systemDefault", "petrichor", "18Jan2023"]

-- Exercise 3: Filter even numbers
evenNumbers : List Int
evenNumbers =
    List.filter (\n -> modBy 2 n == 0) (List.range 1 40)

-- Exercise 4: Filter lists with at least 2 entries
longEnoughLists : List (List Int)
longEnoughLists =
    List.filter hasAtLeastTwo
        [[1,2], [10,11,21,24], [], [0,0,0,0,0,0], [0], [-1,-2,-3]]

-- Exercise 5: Even numbers not divisible by 5
evenNotDivisibleBy5 : List Int
evenNotDivisibleBy5 =
    List.filter isNotDivisibleBy5AndEven (List.range 1 40)
```
