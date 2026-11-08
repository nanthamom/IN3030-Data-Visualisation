
---
follows: imdbRoot
---

## A minimalist histogram

This design reduces unnecessary decoration and focuses on the distribution of IMDb ratings.

```elm {l v}
minimalistHistogram : Spec
minimalistHistogram =
    let
        enc =
            encoding
                << position X
                    [ pName "IMDB Rating"
                    , pBin []
                    , pAxis [ axTitle "IMDb Rating", axGrid False ]
                    ]
                << position Y
                    [ pAggregate opCount
                    , pAxis [ axTitle "Number of Movies", axGrid False ]
                    ]
    in
    toVegaLite
        [ width 600
        , height 350
        , data
        , enc []
        , bar [ maColor "slategrey" ]
        ]
```

### Evaluation

The minimalist chart removes the colour legend and uses a single bar colour, making the data easier to focus on. Removing unnecessary gridlines reduces clutter, although the gridlines could still help readers estimate values.
