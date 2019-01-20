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
   1 ethereal                :    3262     35   370.0     414  89.4     100  337   66   11  15.9
   2 ID11258-112x9-se        :    2965     33   186.0     310  60.0      80  130  112   68  36.1
   3 crafty25.2              :    2948     26   282.0     450  62.7      67  230  104  116  23.1
   4 ID36092                 :    2937     37   142.0     241  58.9      53   94   96   51  39.8
   5 ID11248-128x10-se       :    2935     28   280.5     475  59.1      63  209  143  123  30.1
   6 cheng4                  :    2927     33   110.5     199  55.5      50   81   59   59  29.6
   7 ID11258-96x8-se-5       :    2927     29   222.0     394  56.3      52  154  136  104  34.5
   8 ID35689                 :    2926     36   161.0     269  59.9      55  111  100   58  37.2
   9 ID35975                 :    2923     32   196.5     344  57.1      73  134  125   85  36.3
  10 amoeba                  :    2908     31   123.0     238  51.7      54   83   80   75  33.6
  11 ID36089                 :    2906     38   122.0     229  53.3      83   72  100   57  43.7
  12 scs-64x8-run1-550000    :    2880     39   103.0     211  48.8      87   72   62   77  29.4
  13 192x10-se-net58         :    2846     44    82.0     161  50.9     100   55   54   52  33.5
  14 winter                  :    2739     35    73.5     227  32.4      53   45   57  125  25.1
  15 ID11248-256x12-se       :    2737     39    74.0     218  33.9     100   37   74  107  33.9
  16 ID11258                 :    2580     54    41.0     196  20.9      53   22   38  136  19.4
  17 crafty19.18             :    2578     30    98.5     451  21.8     100   62   73  316  16.2
  18 ID11258-16x2-se-4       :    2469     53    33.0     233  14.2      61   15   36  182  15.5
  19 ID11258-16x2-se-3       :    2457     63    28.5     198  14.4     ---   14   29  155  14.6

White advantage = 39.53 +/- 6.71
Draw rate (equal opponents) = 38.71 % +/- 1.17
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