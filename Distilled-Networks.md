In an attempt to find the dimensions that work best on CPU, I've been distilling the test 10 network, ID11258 down to various sized se networks.

- [11258-16x2-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-16x2-se)
- [11258-96x8-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-96x8-se)
- [11258-112x9-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-112x9-se)

Other distilled networks:

- [11248-128x10-se](http://hforsten.com/leelaz/128x10-se-distill-ccrl-11248.pb.gz)
- [11248-256x12-se](http://hforsten.com/leelaz/256x12-se-distill-ccrl-11248.pb.gz)

And scs-ben’s other [small networks](http://webphactory.net/lczero/).

## Incomplete and Imperfect CPU Tournament

For a sense of strength, here a tournament, 2+2, Noomen 3, played twice, no tb.

```
   # PLAYER                  :  RATING  ERROR  POINTS  PLAYED   (%)  CFS(%)    W    D    L  D(%)
   1 ethereal                :    3324     45   318.0     354  89.8     100  291   54    9  15.3
   2 crafty25.2              :    3032     34   249.5     395  63.2      63  206   87  102  22.0
   3 ID11258-112x9-se        :    3024     34   148.0     256  57.8      68  100   96   60  37.5
   4 ID36092                 :    3011     44   107.5     183  58.7      52   69   77   37  42.1
   5 ID35689                 :    3009     39   129.0     211  61.1      58   89   80   42  37.9
   6 ID11258-96x8-se-5       :    3004     32   189.5     338  56.1      55  133  113   92  33.4
   7 ID11248-128x10-se       :    3001     30   239.5     415  57.7      61  180  119  116  28.7
   8 ID35975                 :    2994     35   161.5     288  56.1      54  109  105   74  36.5
   9 ID36089                 :    2991     43    92.0     171  53.8      64   56   72   43  42.1
  10 cheng4                  :    2979     46    73.5     141  52.1      83   53   41   47  29.1
  11 amoeba                  :    2949     40    88.0     182  48.4      54   56   64   62  35.2
  12 scs-64x8-run1-550000    :    2946     46    72.5     155  46.8      75   48   49   58  31.6
  13 192x10-se-net58         :    2921     58    46.5      94  49.5     100   31   31   32  33.0
  14 ID11248-256x12-se       :    2810     46    53.0     162  32.7      52   26   54   82  33.3
  15 winter                  :    2809     49    50.5     169  29.9     100   31   39   99  23.1
  16 crafty19.18             :    2678     35    85.0     395  21.5      64   56   58  281  14.7
  17 ID11258                 :    2666     60    28.5     138  20.7      98   16   25   97  18.1
  18 ID11258-16x2-se-3       :    2571     65    24.0     140  17.1      72   13   22  105  15.7
  19 ID11258-16x2-se-4       :    2546     68    24.0     173  13.9     ---   12   24  137  13.9
```

## Installing on CPU System

You will need a recent lc0 executable to run the nets. You can find v0.20.1 [here](https://github.com/LeelaChessZero/lc0/releases/tag/v0.20.1)

If you are running on cpu, you want the blas flavor. 

As far as setting it up, it’s a uci engine. Point your GUI at it. The three uci options worth changing are: 

`option name WeightsFile type string default <autodiscover>` 

You’ll want to point it at wherever you placed the .pb.gz weights file. 

`option name DirichletNoise type check default false` 

You’ll want to set this to true to get a little variety in play. 

`option name SyzygyPath type string default`

You want a semicolon separated list of dirs where you keep your endgame tablebases. 

Best of luck. 