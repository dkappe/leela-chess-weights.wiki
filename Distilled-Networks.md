In an attempt to find the dimensions that work best on CPU, I've been distilling the test 10 network, ID11258 down to various sized se networks.

- [11258-16x2-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-16x2-se)
- [11258-96x8-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-96x8-se)

Other distilled networks:

- [11248-128x10-se](http://hforsten.com/leelaz/128x10-se-distill-ccrl-11248.pb.gz)
- [11248-256x12-se](http://hforsten.com/leelaz/256x12-se-distill-ccrl-11248.pb.gz)

And scs-ben’s other [small networks](http://webphactory.net/lczero/).

## Incomplete and Imperfect CPU Tournament

For a sense of strength, here a tournament, 2+2, Noomen 3, played twice, no tb.

```
   # PLAYER                  : RATING  ERROR   POINTS  PLAYED    (%)
   1 ethereal                :   3385     52    278.5     306   91.0%
   2 crafty25.2              :   3077     34    224.0     351   63.8%
   3 ID36092                 :   3056     52     78.0     128   60.9%
   4 ID11258-96x8-se-5       :   3054     37    161.0     280   57.5%
   5 ID35975                 :   3052     40    137.5     236   58.3%
   6 ID11248-128x10-se       :   3046     32    215.5     366   58.9%
   7 ID35689                 :   3020     48     96.0     159   60.4%
   8 scs-64x8-run1-550000    :   2975     84     21.5      46   46.7%
   9 amoeba                  :   2949     54     56.5     126   44.8%
  10 winter                  :   2842     58     33.5     111   30.2%
  11 ID11248-256x12-se       :   2829     57     36.5     109   33.5%
  12 crafty19.18             :   2726     37     79.0     351   22.5%
  13 ID11258                 :   2707     61     26.0     124   21.0%
  14 ID11258-16x2-se-3       :   2621     73     21.5     126   17.1%
  15 ID11258-16x2-se-4       :   2612     65     24.0     159   15.1%
```