## Goals

Once I have the sweet spot, I'll need to optimize the distillation process and then distill Ender as well.
I also have some search changes that will help on low nodes and cpu.
My goal is to beat Ethereal 1CPU. Still about 200-250 elo short.

## Info

In an attempt to find the dimensions that work best on CPU, I've been distilling the test 10 network, ID11258 down to various sized se networks. (The version of the training code I’m using for distillation can be found [here](https://github.com/Ttl/lczero-training/tree/distill).)

- [11258-16x2-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-16x2-se)
- [11258-96x8-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-96x8-se)
- [11258-112x9-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-112x9-se)
- [11258-128x10-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-128x10-se) - both the regular and swa nets

Other distilled networks:

- [11248-128x10-se](http://hforsten.com/leelaz/128x10-se-distill-ccrl-11248.pb.gz)
- [11248-256x12-se](http://hforsten.com/leelaz/256x12-se-distill-ccrl-11248.pb.gz)

And scs-ben’s other [small networks](http://webphactory.net/lczero/).

Also, the old "main line" nets are a bit hard to find. I have a pb.gz version of 598 [here](https://mega.nz/#!0JdUGa6Y!j2aYbmnHbVQvN9SJ4LFviWsEKDYMRYszeBPq7myirBs).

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
   # PLAYER                   :  RATING  ERROR  POINTS  PLAYED   (%)  CFS(%)    W    D    L  D(%)
   1 ethereal                 :    3262     38   450.0     500  90.0     100  411   78   11  15.6
   2 ID11258-112x9-se         :    2980     27   252.0     403  62.5      94  180  144   79  35.7
   3 crafty25.2               :    2951     25   337.5     538  62.7      64  272  131  135  24.3
   4 ID11248-128x10-se        :    2945     26   336.0     562  59.8      55  250  172  140  30.6
   5 ID36092                  :    2942     32   196.5     329  59.7      61  129  135   65  41.0
   6 ID35689                  :    2936     31   215.0     356  60.4      56  150  130   76  36.5
   7 ID11258-96x8-se-5        :    2932     26   278.5     486  57.3      73  196  165  125  34.0
   8 ID35975                  :    2922     27   248.5     432  57.5      55  169  159  104  36.8
   9 ID36089                  :    2919     32   180.0     317  56.8      56  111  138   68  43.5
  10 cheng4                   :    2915     32   161.5     289  55.9      51  122   79   88  27.3
  11 ID11258-128x10-se-swa    :    2914     79    29.5      52  56.7      59   21   17   14  32.7
  12 ID11258-128x10-se        :    2905     44    85.5     152  56.2      67   59   53   40  34.9
  13 amoeba                   :    2892     31   169.5     328  51.7      72  116  107  105  32.6
  14 scs-64x8-run1-550000     :    2878     32   152.5     303  50.3      84  104   97  102  32.0
  15 192x10-se-net58          :    2854     36   130.5     251  52.0     100   89   83   79  33.1
  16 ID11248-256x12-se        :    2743     31   105.5     303  34.8      58   54  103  146  34.0
  17 winter                   :    2738     33   104.0     314  33.1      58   64   80  170  25.5
  18 ID9149                   :    2733     36    98.5     263  37.5     100   61   75  127  28.5
  19 ID11258                  :    2615     39    68.5     282  24.3      67   39   59  184  20.9
  20 crafty19.18              :    2604     30   123.5     539  22.9     100   79   89  371  16.5
  21 ID11258-16x2-se-3        :    2454     48    38.0     284  13.4      53   19   38  227  13.4
  22 ID11258-16x2-se-4        :    2451     48    40.0     319  12.5     ---   18   44  257  13.8

White advantage = 43.28 +/- 5.39
Draw rate (equal opponents) = 38.98 % +/- 0.99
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