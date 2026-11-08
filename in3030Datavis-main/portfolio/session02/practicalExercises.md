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

# Session 2: Practical Exercises

{(task|}

Use this document as a place to add your answers to the week's practical exercises.

{|task)}

1. Evaluating Design Approaches
1.1 See, Think, Design, Produce - Johnathan Corum 

- What is a good number of design alternatives to emerge from an initial brainstorming exercise? Why do you think this is the case?

**Answer:** I think three to five alternatives is a good number because it gives use different ideas to compare. Sketching alternatives asl ohelps us avoid choosing the first design too quickly. 

- To what extent do you agree with Corum's statement that _"the goal of the design process is to find a clear thought and then show it."_?

**Answer:** Yes, because a good visualisation should communicate a clear message. The chart design should help pepole understand the main idea easily.

- To what extent do you agree with Corum's statement that _"visualization is not counting"_ and that it should only _"find and show **meaningful** patterns"_?

**Answer:** Yes, because visualisation should help us understand patterns and trends, not just display numbers. However, exact values are also useful when we need detailed information.

- Where do Corum's goals fit into Bloom's taxonomies described above?

**Answer:** They relate to analysing, evaluating and creating because we analyse data, compare designs and create visualisations. Visualisations can also influence how people feel about a topic. 

1.2 Data Humanism - Sara Weber's Train Delay Scarf

- Is this a data visualization? What elements of it embrace _data humanism_ and _feminist data visualization_?

**Answer:** Yes, because the scarf uses colours and knitting to represent train delays over time. It reflects data humanism by turning everyday personal experiences into data and presenting them in a creative, human way.

1.3 Data Humanism - Dear Data

- Can the approach represented by Lupi and Posavec in _Dear Data_ be reconciled with Corum's assertion that "visualization is not counting"? Apart from the subject matter how does personal visualization differ from other forms of data visualization?

**Answer:** Yes, because counting collects the data, while the drawings help communicate its meaning. Personal visualisation focuses on individual experiences and often uses creative, hand-drawn designs instead of standard charts.

1.4 Edward Tufte - Data Ink and Chart Junk

- Identify the "data ink" and "non-data ink" in the graphics above. Would you consider any of it "chart junk" ? Why do you think some data visualizations include chart-junk?

**Answer:** Data ink represents the data, while non-data ink includes decoration such as backgrounds and illustrations. Some decoration may distract from the data, but it can also attract attention and make a visualisation more memorable.

1.5 Edward Tufte - Lie Factor

What is the lie factor of the following [visualization produced by the BBC](https://www.bbc.co.uk/news/uk-politics-46738126)?

![BBC Migration graphic](https://staff.city.ac.uk/~jwo/datavis2023b/session02/images/migration.png)

**Answer:* The lie factor is the size of the effect shown in the graphic divided by the size of the effect in the data. I would need to measure the graphic and compare it with the actual values to calculate the exact number.

1.6 Accessible Chart Makeover

- To what extent is the accessible chart makeover influenced by Tufte's minimalism, and how does it differ?

**Answer:** It follows Tufte's principles by reducing unnecessary decoration and keeping attention on the data. However, it also uses accessibility features such as clear labels, readable text and strong contrast to help more people understand the chart.

