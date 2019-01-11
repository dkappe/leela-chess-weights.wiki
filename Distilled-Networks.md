In an attempt to find the dimensions that work best on CPU, I've been distilling the test 10 network, ID11258 down to various sized se networks.

- [11258-16x2-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-16x2-se)
- [11258-96x8-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-96x8-se)

Other distilled networks:

- [11248-128x10-se](http://hforsten.com/leelaz/128x10-se-distill-ccrl-11248.pb.gz)
- [11248-256x12-se](http://hforsten.com/leelaz/256x12-se-distill-ccrl-11248.pb.gz)

## Incomplete and Imperfect CPU Tournament

For a sense of strength, here a tournament, 2+2, Noomen 3, played twice, no tb.

```
   # PLAYER               : RATING  ERROR   POINTS  PLAYED    (%)
   1 ethereal             :   3349     52    256.5     282   91.0%
   2 crafty25.2           :   3040     38    208.0     327   63.6%
   3 ID35975              :   3019     43    124.5     214   58.2%
   4 ID11248-128x10-se    :   3013     34    203.0     343   59.2%
   5 ID11258-96x8-se-5    :   3011     44    110.0     197   55.8%
   6 ID36092              :   3003     60     59.5     102   58.3%
   7 ID35689              :   2983     52     83.0     137   60.6%
   8 amoeba               :   2949     99     16.5      33   50.0%
   9 ID11248-256x12-se    :   2781     70     26.5      83   31.9%
  10 winter               :   2760    132      6.0      24   25.0%
  11 crafty19.18          :   2689     40     74.0     327   22.6%
  12 ID11258              :   2668     67     26.0     124   21.0%
  13 ID11258-16x2-se-3    :   2582     68     21.5     126   17.1%
  14 ID11258-16x2-se-4    :   2573     66     24.0     159   15.1%
```
