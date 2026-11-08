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

# Session 1: Practical Exercises

{(task|}

Use this document as a place to add your answers to the week's practical exercises.

{|task)}

## Q.2 Datavis Evaluation

Best Data Visualisation Projects of 2025 By Nathan Yau - (Size of Life)

1. Complex data

the visualisation presents information about the sizes of living things in understandable way instead of reading a table of measurements, users can explore the sizes visually.

2. Connections and Comparisons

The visualisation helps users compare the sizes of living things and understand the differences between them.

3. Interaction

Users actively explore the visualisation rather than looking at a static image. This encourages curiosity and allows users to engage with the information at their own pace.

4. Narrative

The visualisation creates a learning experience by guiding users through comparisons of living things. It helps communicate the differences in size between organism and encourages users to learn more about the natural world.

5. Aesthetics 

The illustrations, music and sound make the visualisation engaging and enjoyable to explore. The design choices attract users' attention and make the experience more memorable. 

- I did not identify an obvious failure from the shortline alone. Yet, a visualisation could be visually attractive but still be ineffective if its data is difficult to interpret or its design does not communicate a clear message. 

## Q.3 Bicycle Hires Visualization

```elm {l v}
bikehireBarchart : Spec
bikehireBarchart =
    let
        data =
            dataFromUrl "https://gicentre.github.io/data/bicycleHiresLondon.csv"

        enc =
            encoding
                << position X [ pName "Month", pTemporal ]
                << position Y [ pName "NumberOfHires", pQuant ]
    in
    toVegaLite [ width 640, data [], enc [], bar [] ]
```

## Q.4 Creating a Scatterplot

```elm {l v}
bikehireScatterplot : Spec
bikehireScatterplot =
    let
        data =
            dataFromUrl "https://gicentre.github.io/data/bicycleHiresLondon.csv"

        enc =
            encoding
                << position X [ pName "AvHireTime", pQuant ]
                << position Y [ pName "NumberOfHires", pQuant ]
    in
    toVegaLite [ width 640, data [], enc [], circle [] ]
```

## Q.5 Data Challenge

**Question:** How has public opinion changed over time on whether the United Kingdom should join the European Union or stay out?

```elm {l v}
euPollsScatterplot : Spec
euPollsScatterplot =
    let
        data =
            dataFromUrl "https://gicentre.github.io/data/euPolls3.json"

        enc =
            encoding
                << position X [ pName "Date", pTemporal ]
                << position Y [ pName "Percent", pQuant ]
                << color [ mName "Answer", mNominal ]
    in
    toVegaLite [ width 640, data [], enc [], circle [] ]
```

## Q.6 Design Challenge

![Sketch for EU polling visualisation](euPollSketch.jpg)