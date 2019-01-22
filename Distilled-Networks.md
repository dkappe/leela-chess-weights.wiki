In an attempt to find the dimensions that work best on CPU, I've been distilling the test 10 network, ID11258 down to various sized se networks.

- [11258-16x2-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-16x2-se)
- [11258-96x8-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-96x8-se)
- [11258-112x9-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-112x9-se)

Other distilled networks:

- [11248-128x10-se](http://hforsten.com/leelaz/128x10-se-distill-ccrl-11248.pb.gz)
- [11248-256x12-se](http://hforsten.com/leelaz/256x12-se-distill-ccrl-11248.pb.gz)

And scs-ben’s other [small networks](http://webphactory.net/lczero/).

## "Turbo" Network

I distilled a 200x20-se network under the assumption that it would be as strong as the 256x20 and faster. Well, not quite. Maybe it needs to be a little bigger. 216x20? Maybe someone can figure out what to do with it.

```
   # PLAYER                  :  RATING  ERROR  POINTS  PLAYED   (%)  CFS(%)    W    D    L  D(%)
   1 ID11258                 :       0     22    22.0      40  55.0      94    5   34    1  85.0
   2 ID11258-200x20-se-10    :     -35     22    18.0      40  45.0     ---    1   34    5  85.0
```

- [11258-200x20-se](https://mega.nz/#!EJlAXCbD!NbnA2xXlqynlRhSiDczEBRaoXYpIPkEJRduQ0189UgI)

## Incomplete and Imperfect CPU Tournament

For a sense of strength, here a tournament, 2+2, Noomen 3, played twice, no tb. (Used ccrl loose anchors for ab engines.)

```
   # PLAYER                  :  RATING  ERROR  POINTS  PLAYED   (%)  CFS(%)    W    D    L  D(%)
   1 ethereal                :    3291     23   396.5     442  89.7     100  362   69   11  15.6
   2 ID11258-112x9-se        :    2968     29   207.0     341  60.7      91  147  120   74  35.2
   3 ID36092                 :    2937     36   159.5     268  59.5      52  106  107   55  39.9
   4 crafty25.2              :    2936     19   300.0     478  62.8      50  246  108  124  22.6
   5 cheng4                  :    2936     22   124.0     225  55.1      51   89   70   66  31.1
   6 amoeba                  :    2936     19   137.0     266  51.5      51   92   90   84  33.8
   7 ID11248-128x10-se       :    2936     28   300.0     503  59.6      69  224  152  127  30.2
   8 ID35689                 :    2925     34   179.0     297  60.3      61  124  110   63  37.0
   9 ID35975                 :    2918     31   211.5     372  56.9      51  143  137   92  36.8
  10 ID11258-96x8-se-5       :    2918     30   234.5     422  55.6      60  162  145  115  34.4
  11 ID36089                 :    2912     37   140.5     255  55.1      91   85  111   59  43.5
  12 scs-64x8-run1-550000    :    2875     37   116.5     239  48.7      78   81   71   87  29.7
  13 192x10-se-net58         :    2853     41    98.0     189  51.9      97   68   60   61  31.7
  14 ID9149                  :    2745    104    13.0      34  38.2      51    9    8   17  23.5
  15 ID11248-256x12-se       :    2744     39    86.5     246  35.2      64   45   83  118  33.7
  16 winter                  :    2736     20    82.0     253  32.4     100   49   66  138  26.1
  17 ID11258                 :    2573     48    49.0     224  21.9      96   27   44  153  19.6
  18 crafty19.18             :    2526     20   108.0     479  22.5     100   69   78  332  16.3
  19 ID11258-16x2-se-4       :    2440     53    36.0     261  13.8      59   18   36  207  13.8
  20 ID11258-16x2-se-3       :    2431     54    31.5     226  13.9     ---   16   31  179  13.7

White advantage = 42.21 +/- 6.35
Draw rate (equal opponents) = 38.28 % +/- 1.18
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