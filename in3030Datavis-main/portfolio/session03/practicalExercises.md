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

# Session 3: Practical Exercises

{(task|}

Use this document as a place to add your answers to the week's practical exercises.

{|task)}

- **Task 1 Answer:** 
(a). Tidy because each row represents a political party and percentVote and numMPs are separate variables. No changes are needed.
(b). Not tidy. Gold, silver and bronze medals are stored in separated columns even though they are all values of the same variable of medal type.
(c). Tidy. Each row represents a station's temperature readings on a particular date. The station ID, date, maximum temperature and minimum temperature are separate variables.
(d). Not tidy. The year is included in the column names such as percentVote2017 and percentVote2019 instead of being stored in its own column.

- **Task 2 Answer:** 

```elm
medalTable : Table
medalTable =
    """Rank,Country,NumGold,NumSilver,NumBronze
1,China,96,60,51
2,GB,41,38,45
3,US,37,36,31
4,RPC,36,33,49"""
        |> fromCSV
```

```elm
tidyMedals : Table
tidyMedals =
    medalTable
        |> gather "Medal" "Count"
            [ ( "NumGold", "Gold" )
            , ( "NumSilver", "Silver" )
            , ( "NumBronze", "Bronze" )
            ]
```

```elm
medalSummary : List String
medalSummary =
    tableSummary 12 tidyMedals
```

- **Task 3 Answer:**

**Research question**

Is there a relationship between a country's GDP per capita and its life expectancy?

**Data shaping**

I will use data from Gapminder and select the country, GDP per capita and life expectancy variables. I will remove records with missing values so that the visualisation can compare countries with both measurements available.

**Visualisation design**

I will use a scatterplot with GDP per capita on the x-axis and life expectancy on the y-axis. Each point will represent a country allowing me to look for patterns and differences between countries.

- **Task 4 Answer:**

titanicSurvivors : Spec
titanicSurvivors =
    let
        data =
            dataFromUrl
                "https://gicentre.github.io/data/titanic/titanic.json"
                []

        trans =
            transform
                << filter (fiExpr "datum.survived == 1")

        enc =
            encoding
                << position X
                    [ pName "pclass"
                    , pAxis [ axTitle "Passenger Class" ]
                    ]
                << position Y
                    [ pAggregate opCount
                    , pTitle "Number of Survivors"
                    ]
                << color
                    [ mName "sex"
                    , mTitle "Sex"
                    ]
    in
    toVegaLite
        [ width 400
        , height 300
        , data []
        , trans []
        , enc []
        , bar []
        ]