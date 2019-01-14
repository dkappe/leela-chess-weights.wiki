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
   1 ethereal                :    3360     51   290.5     320  90.8     100  267   47    6  14.7
   2 ID11258-112x9-se        :    3098     58    67.0     104  64.4      91   49   36   19  34.6
   3 crafty25.2              :    3051     32   230.5     363  63.5      69  189   83   91  22.9
   4 ID36092                 :    3036     49    88.0     146  60.3      59   58   60   28  41.1
   5 ID11258-96x8-se-5       :    3029     34   169.0     296  57.1      55  124   90   82  30.4
   6 ID35975                 :    3026     39   145.5     252  57.7      66  103   85   64  33.7
   7 ID11248-128x10-se       :    3016     31   220.5     380  58.0      79  167  107  106  28.2
   8 ID35689                 :    2995     44   103.5     175  59.1      52   70   67   38  38.3
   9 cheng4                  :    2993     65    37.0      73  50.7      85   27   20   26  27.4
  10 amoeba                  :    2949     50    68.0     144  47.2      61   45   46   53  31.9
  11 scs-64x8-run1-550000    :    2938     60    42.5      96  44.3     100   31   23   42  24.0
  12 ID11248-256x12-se       :    2808     54    41.0     126  32.5      62   22   38   66  30.2
  13 winter                  :    2796     54    34.5     129  26.7     100   21   27   81  20.9
  14 crafty19.18             :    2693     38    79.0     363  21.8      66   53   52  258  14.3
  15 ID11258                 :    2679     64    26.0     124  21.0      95   15   22   87  17.7
  16 ID11258-16x2-se-3       :    2592     73    21.5     126  17.1      58   11   21   94  16.7
  17 ID11258-16x2-se-4       :    2583     66    24.0     159  15.1     ---   12   24  123  15.1

White advantage = 45.21 +/- 8.08
Draw rate (equal opponents) = 36.60 % +/- 1.51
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
