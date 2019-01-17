In an attempt to find the dimensions that work best on CPU, I've been distilling the test 10 network, ID11258 down to various sized se networks.

- [11258-16x2-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-16x2-se)
- [11258-96x8-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-96x8-se)
- [11258-112x9-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-112x9-se)

Other distilled networks:

- [11248-128x10-se](http://hforsten.com/leelaz/128x10-se-distill-ccrl-11248.pb.gz)
- [11248-256x12-se](http://hforsten.com/leelaz/256x12-se-distill-ccrl-11248.pb.gz)

And scs-ben’s other [small networks](http://webphactory.net/lczero/).

## Incomplete and Imperfect CPU Tournament

For a sense of strength, here a tournament, 2+2, Noomen 3, played twice, no tb. (Used ccrl loose anchors for ab engines.)

```
   # PLAYER                  :  RATING  ERROR  POINTS  PLAYED   (%)  CFS(%)    W    D    L  D(%)
   1 ethereal                :    3270     42   321.5     358  89.8     100  294   55    9  15.4
   2 ID11258-112x9-se        :    2954     37   149.5     258  57.9      52  101   97   60  37.6
   3 crafty25.2              :    2953     28   251.5     398  63.2      71  207   89  102  22.4
   4 ID36092                 :    2939     43   107.5     183  58.7      55   69   77   37  42.1
   5 ID35689                 :    2935     40   129.0     211  61.1      54   89   80   42  37.9
   6 ID11258-96x8-se-5       :    2932     31   191.5     340  56.3      60  135  113   92  33.2
   7 ID11248-128x10-se       :    2927     31   241.0     417  57.8      55  181  120  116  28.8
   8 cheng4                  :    2924     35    75.5     143  52.8      53   55   41   47  28.7
   9 ID36089                 :    2922     42    93.0     173  53.8      51   56   74   43  42.8
  10 ID35975                 :    2921     38   161.5     288  56.1      76  109  105   74  36.5
  11 amoeba                  :    2902     36    88.0     182  48.4      81   56   64   62  35.2
  12 scs-64x8-run1-550000    :    2876     43    72.5     157  46.2      78   48   49   60  31.2
  13 192x10-se-net58         :    2850     52    53.0     105  50.5     100   36   34   35  32.4
  14 winter                  :    2739     37    52.5     171  30.7      50   33   39   99  22.8
  15 ID11248-256x12-se       :    2739     47    53.0     162  32.7     100   26   54   82  33.3
  16 ID11258                 :    2578     57    29.0     142  20.4      56   16   26  100  18.3
  17 crafty19.18             :    2573     31    85.5     397  21.5     100   56   59  282  14.9
  18 ID11258-16x2-se-3       :    2476     67    24.0     144  16.7      73   13   22  109  15.3
  19 ID11258-16x2-se-4       :    2451     65    24.0     177  13.6     ---   12   24  141  13.6

White advantage = 45.97 +/- 7.26
Draw rate (equal opponents) = 38.00 % +/- 1.33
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