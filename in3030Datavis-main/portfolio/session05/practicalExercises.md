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

# Session 5: Practical Exercises

{(task|}

Use this document as a place to add your answers to the week's practical exercises.

{|task)}

**Exercise One:**

| Data | Measurement type | Colour Scheme | Justification |
|---|---|---|---|
| 1. Student cohorts in an attendance streamgraph | Nominal | category20 | Cohorts are separate categories without a natural order. Distinct colours help distinguish each stream over time. |
| 2. FTSE 100 indices over the last 12 months | Quantitative | blues | Index values are numerical measurements. A sequential colour scheme communicates increasing and decreasing values through differences in colour intensity. |
| 3. Assessment marks for all completed modules | Quantitative | purples | Marks are numerical values. A sequential palette represents the progression from lower to higher marks. |
| 4. Political party of elected MPs | Nominal | dark2 | Political parties are distinct categories, so contrasting colours help distinguish them without implying an order. |
| 5. Responses to a 5-point Likert survey question | Ordinal | redblue | Responses have a natural order. A diverging scheme distinguishes negative responses from positive responses, with a neutral midpoint. |

**Exercise Two:** 

```elm {l r}
attendance : Spec
attendance =
    let
        cfg =
            configure
                << configuration (coView [ vicoStroke Nothing ])
                << configuration
                    (coAxis
                        [ axcoTicks False
                        , axcoDomain False
                        , axcoLabelAngle 0
                        ]
                    )

        data =
            dataFromUrl "https://gicentre.github.io/data/attendance.csv"
                [ parse [ ( "session", foNum ) ] ]

        enc =
            encoding
                << position X [ pName "session" ]
                << position Y
                    [ pName "attendance"
                    , pQuant
                    , pStack stCenter
                    , pAxis []
                    ]
                << detail [ dName "id" ]
                << color
                    [ mName "cohort"
                    , mScale [ scScheme "dark2" [] ]
                    ]

    in
    toVegaLite
        [ width 600
        , height 300
        , cfg []
        , data []
        , enc []
        , area
            [ maLine (lmMarker [])
            , maInterpolate miMonotone
            ]
        ]
```

**Exercise Three:**

```elm {l r}
temperatureChart : Spec
temperatureChart =
    let
        data =
            dataFromUrl
                "https://gicentre.github.io/data/temperatureAnomalies.json"
                []

        enc =
            encoding
                << position X
                    [ pName "Date"
                    , pTemporal
                    ]
                << position Y
                    [ pName "Anomaly"
                    , pQuant
                    , pTitle "Temperature Anomaly (°C)"
                    ]
                << color
                    [ mName "Anomaly"
                    , mQuant
                    , mScale
                        [ scScheme "redblue" []
                        , scDomain (doMid 0)
                        ]
                    , mLegend []
                    ]

    in
    toVegaLite
        [ width 600
        , height 300
        , title "Global Temperature Anomalies" []
        , data []
        , enc []
        , line [ maStrokeWidth 2 ]
        ]
```


