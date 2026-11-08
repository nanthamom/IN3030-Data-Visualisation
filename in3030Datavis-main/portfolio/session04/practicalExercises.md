---
id: litvis

narrative-schemas:
  - ../../lectures/narrative-schemas/teaching.yml

elm:
  dependencies:
    gicentre/elm-vegalite: latest
    gicentre/tidy: latest
---

@import "../../lectures/css/datavis.less"

```elm {l=hidden}
import Tidy exposing (..)
import VegaLite exposing (..)
```

<!-- Everything above this line should probably be left untouched. -->

# Session 4: Practical Exercises

{(task|}

**Task 1 - Matching visual variables to data type and task property**

| Visual Variable | Measurement Type |
|---|---|
| Colour hue | Nominal |
| Colour saturation | Ordinal, Quantitative |
| Colour lightness | Ordinal, Quantitative |
| Orientation | Nominal, Ordinal |
| Shape | Nominal |
| Texture | Nominal, Ordinal |
| Arrangement | Nominal, Ordinal, Quantitative |
| Size | Ordinal, Quantitative |
| Focus | Ordinal |
| Location | Nominal, Ordinal, Quantitative |

**Explanation:**

Visual variables should match the type of data being represented. Colour hue and shape are useful for distinguishing categories, while size and colour lightness can represent ordered or quantitative differences. Position is also useful for showing numerical values and relationships.

**Task 2 - Graphical summary of channel properties**

```elm {l}
vvTable =
    let
        table =
            """visualVariable, q, o, s, a, d
colour hue, 1, 1, 3, 3, 3
colour saturation, 2, 2, 2, 2, 2
colour lightness, 2, 2, 2, 2, 2
orientation, 1, 2, 2, 2, 2
shape, 1, 1, 3, 3, 3
texture, 1, 1, 2, 2, 2
arrangement, 2, 2, 3, 3, 2
size, 2, 2, 3, 2, 3
focus, 1, 1, 3, 2, 2
location, 3, 3, 3, 3, 2"""
                |> fromCSV
                |> gather "property"
                    "rating"
                    [ ( "q", "quantitative" )
                    , ( "o", "orderable" )
                    , ( "s", "selective" )
                    , ( "a", "associative" )
                    , ( "d", "dissociative" )
                    ]
    in
    dataFromColumns []
        << dataColumn "visualVariable"
            (table |> strColumn "visualVariable" |> strs)
        << dataColumn "property"
            (table |> strColumn "property" |> strs)
        << dataColumn "rating"
            (table |> numColumn "rating" |> nums)
```

```elm {l v}
summary : Spec
summary =
    let
        enc =
            encoding
                << position Y [ pName "visualVariable" ]
                << position X [ pName "property" ]
                << color [ mName "rating", mQuant ]
                << size [ mName "rating", mQuant ]
    in
    toVegaLite
        [ width 450
        , height 400
        , vvTable []
        , enc []
        , point [ maFilled True ]
        ]
```
The grapical summary uses position to organise the visual variables and their properties. Colour and size represent the rating from 1 to 3 making it easier to compare the strengths of different visual varaibles. Using both colour and size reinforces the rating, although it introduces some double-encoding. 

**Task 3 - Design Challenge: Exploring data-channel design options**

```elm {l v}
bubbleChart : Spec
bubbleChart =
    let
        data =
            dataFromUrl
                "https://vega.github.io/vega-lite/data/gapminder-health-income.csv"
                []

        enc =
            encoding
                << position X
                    [ pName "income"
                    , pScale [ scType scLog ]
                    ]
                << position Y [ pName "health", pQuant ]
                << size [ mName "population", mQuant ]
    in
    toVegaLite
        [ width 500
        , height 350
        , data
        , enc []
        , circle []
        ]
```
```elm {l v}
colourChart : Spec
colourChart =
    let
        data =
            dataFromUrl
                "https://vega.github.io/vega-lite/data/gapminder-health-income.csv"
                []

        enc =
            encoding
                << position X
                    [ pName "income"
                    , pScale [ scType scLog ]
                    ]
                << position Y [ pName "health", pQuant ]
                << color [ mName "population", mQuant ]
    in
    toVegaLite
        [ width 500
        , height 350
        , data
        , enc []
        , circle []
        ]
```


{|task)}
