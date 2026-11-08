---
id: litvis

narrative-schemas:
  - ../../lectures/narrative-schemas/teaching.yml
---

@import "../../lectures/css/datavis.less"

<!-- Everything above this line should probably be left untouched. -->

# Coding Gym 3 : Parameterising and Transforming Lists

_These exercises are designed to help you build confidence programming with Elm. They assume no prior experience of coding in any language other than that arising from previous weeks of this module. This document is designed to be viewed in VSCode with litvis so you can add your own code blocks to answer each question._

## 3.1. Functions with Parameters

The functions you have created in the previous gyms return the same value every time they are called. You can customise what they return by providing input _parameters_ that are used to generate the output. Parameters are indicated in a type annotation, naming their type and separating each of them and the output with a `->` symbol. For example:

```elm {l}
add : Float -> Float -> Float
add firstNum secondNum =
    firstNum + secondNum


greeting : String -> String
greeting name =
    "Good evening " ++ name
```

Parameterised functions can be _called_ by providing values for each of the parameters after the function name. For example:

```elm {l r}
summary : Float
summary =
    add 120 84
```

```elm {l r}
welcomeMessage : String
welcomeMessage =
    greeting "Ada Lovelace"
```

{(task|}

Create separate parameterised functions, each in their own code block, that do the following. Each code block should have the header `elm {l}`. To see the result, you should create separate code blocks with the header `elm {l r}` and than call the functions you have created providing values for the parameters. See the examples `summary` and `welcomeMessage` above if you are unsure. If created successfully, you should see the evaluation of these functions appear in the preview window.

- A function that given two words as `String` parameters returns a single string with the words separated by the word 'or'.
- A function that given a single `String` parameter representing a colour, returns "My second favourite colour is ", naming the colour provided.
- A function to add three numbers provided as parameters.
- A function that creates a list of integers from 1 to a number provided as a parameter.
- A function that given two `Float` parameters, provides the square root of the sum of their squares.

{|task)}

```elm {l r}
eitherOr : String -> String -> String
eitherOr firstWord secondWord =
    firstWord ++ " or " ++ secondWord
```

```elm {l r}
testEitherOr : String
testEitherOr =
    eitherOr "Tea" "Coffee"
```

```elm {l r}
secondFavouriteColour : String -> String
secondFavouriteColour colour =
    "My second favourite colour is " ++ colour
```

```elm {l r}
testColour : String
testColour =
    secondFavouriteColour "blue"
```

```elm {l r}
addThree : Float -> Float -> Float -> Float
addThree firstNum secondNum thirdNum =
    firstNum + secondNum + thirdNum
```

```elm {l r}
testAddThree : Float
testAddThree =
    addThree 10 20 30
```

```elm {l r}
numbersUpTo : Int -> List Int
numbersUpTo number =
    List.range 1 number
```

```elm {l r}
testNumbers : List Int
testNumbers =
    numbersUpTo 5
```

```elm {l r}
squareRootOfSquares : Float -> Float -> Float
squareRootOfSquares firstNum secondNum =
    sqrt (firstNum * firstNum + secondNum * secondNum)
```

```elm {l r}
testSquareRoot : Float
testSquareRoot =
    squareRootOfSquares 3 4
```
## 3.2. Transforming Lists

Just as we applied operators to individual items, we can apply them to all the items in a list. This is commonly achieved with the in-built function [List.map](https://package.elm-lang.org/packages/elm/core/latest/List#map). This function takes two parameters: the first is the function that will be applied to each item in the list and the second is the list itself. For example to increment all the values in a list by 1 we could do the following:

```elm {l}
incByOne : List Int -> List Int
incByOne myList =
    let
        inc num =
            num + 1
    in
    List.map inc myList
```

```elm {l r}
newList : List Int
newList =
    incByOne [ 10, 20, 30, 40 ]
```

{(task|}

Create separate parameterised functions, each in their own code block, that do the following. Each code block should have the header `elm {l}`. Test them by creating separate functions that supply the list as a parameter (like `newList` above)

- A function that given a list of words, adds the word "potato" to each of them.
- A function that adds 2023 to all the items in a list of numbers.
- A function that creates a new list that comprises the numbers in a given list multiplied by 5.
- A function that finds the sum of the squares of all numbers in a list (_Hint: You may find the function [List.sum](https://package.elm-lang.org/packages/elm/core/latest/List#sum) helpful here_).
- A function that given an integer, creates a list of multiples of 5 (5, 10, 15 etc.) from 5 to that integer.

{|task)}

```elm {l}
addPotato : List String -> List String
addPotato words =
    let
        addToWord word =
            word ++ " potato"
    in
    List.map addToWord words
```

```elm {l r}
testPotato : List String
testPotato =
    addPotato [ "chips", "salad", "rice" ]
```

```elm {l}
add2023 : List Int -> List Int
add2023 numbers =
    let
        addToNumber number =
            number + 2023
    in
    List.map addToNumber numbers
```

```elm {l r}
testAdd2023 : List Int
testAdd2023 =
    add2023 [ 1, 10, 100 ]
```

```elm {l}
multiplyByFive : List Int -> List Int
multiplyByFive numbers =
    let
        multiply number =
            number * 5
    in
    List.map multiply numbers
```

```elm {l r}
testMultiply : List Int
testMultiply =
    multiplyByFive [ 2, 4, 6, 8 ]
```

```elm {l}
sumOfSquares : List Int -> Int
sumOfSquares numbers =
    let
        square number =
            number * number
    in
    List.sum (List.map square numbers)
```

```elm {l r}
testSumSquares : Int
testSumSquares =
    sumOfSquares [ 2, 3, 4 ]
```

```elm {l}
multiplesOfFive : Int -> List Int
multiplesOfFive number =
    List.map (\n -> n * 5) (List.range 1 (number // 5))
```

```elm {l r}
testMultiples : List Int
testMultiples =
    multiplesOfFive 27
```

