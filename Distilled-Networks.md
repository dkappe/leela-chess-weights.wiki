## Goals

Once I have the sweet spot, I'll need to optimize the distillation process and then distill Ender as well.
I also have some search changes that will help on low nodes and cpu.
My goal is to beat Ethereal 1CPU. Still about 200-250 elo short.

## Info

In an attempt to find the dimensions that work best on CPU, I've been distilling the test 10 network, ID11258 down to various sized se networks. (The version of the training code I’m using for distillation can be found [here](https://github.com/Ttl/lczero-training/tree/distill).)

- [11258-16x2-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-16x2-se)
- [11258-24x3-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-24x3-se)
- [11258-32x4-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-32x4-se)
- [11258-48x5-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-48x5-se)
- [11258-64x6-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-64x6-se)
- [11258-80x7-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-80x7-se)
- [11258-96x8-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-96x8-se)
- [11258-104x9-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-104x9-se)
- [11258-112x9-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-112x9-se)
- [11258-120x9-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-120x9-se)
- [11258-112x10-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-112x10-se)
- [11258-120x10-se](https://github.com/dkappe/leela-chess-weights/releases/tag/11258-120x10-se)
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

## 11258 Focused Tournament

To support my hunt for the best dimensions, I've narrowed the tournament to just 11258 derived nets and
anchor engines.

```
   # PLAYER               :  RATING  ERROR  POINTS  PLAYED   (%)  CFS(%)    W    D    L  D(%)
   1 ethereal             :    3257     36   382.0     435  87.8     100  341   82   12  18.9
   2 ID11258-120x9-se     :    2992     32   201.0     327  61.5      59  142  118   67  36.1
   3 ID11258-112x9-se     :    2987     27   273.5     453  60.4      57  187  173   93  38.2
   4 ID11258-80x7-se      :    2983     32   183.5     306  60.0      54  124  119   63  38.9
   5 ID36092              :    2979     61    50.0      85  58.8      56   34   32   19  37.6
   6 ID11258-104x9-se     :    2974     33   203.5     344  59.2      55  145  117   82  34.0
   7 ID11258-64x6-se      :    2971     31   210.5     357  59.0      64  151  119   87  33.3
   8 ID11258-112x10-se    :    2963     31   203.5     350  58.1      71  140  127   83  36.3
   9 cheng4               :    2951     28   180.5     332  54.4      51  134   93  105  28.0
  10 crafty25.2           :    2951     26   247.0     432  57.2      51  201   92  139  21.3
  11 ID11258-120x10-se    :    2950     27   248.5     434  57.3      50  177  143  114  32.9
  12 ID11258-96x8-se-5    :    2950     28   251.5     437  57.6      57  178  147  112  33.6
  13 ID11258-128x10-se    :    2946     28   232.0     409  56.7      89  157  150  102  36.7
  14 ID11258-48x5-se      :    2919     32   178.0     340  52.4      86  123  110  107  32.4
  15 amoeba               :    2895     29   164.0     345  47.5     100  119   90  136  26.1
  16 ID11258-32x4-se      :    2784     32   118.0     332  35.5     100   73   90  169  27.1
  17 winter               :    2724     31    95.0     353  26.9      91   61   68  224  19.3
  18 ID11258-24x3-se      :    2694     32    98.5     379  26.0     100   67   63  249  16.6
  19 crafty19.18          :    2585     37    79.0     441  17.9     100   48   62  331  14.1
  20 ID11258-16x2-se-4    :    2376     53    22.5     353   6.4     ---   10   25  318   7.1

White advantage = 51.16 +/- 5.27
Draw rate (equal opponents) = 37.08 % +/- 1.00
```

## Incomplete and Imperfect CPU Tournament

For a sense of strength, here a tournament, 2+2, Noomen 3, played twice, no tb. (Used ccrl loose anchors for ab engines.)

```
   # PLAYER                   :  RATING  ERROR  POINTS  PLAYED   (%)  CFS(%)    W    D    L  D(%)
   1 ethereal                 :    3260     40   451.0     502  89.8     100  412   78   12  15.5
   2 ID11258-112x9-se         :    2979     35   253.5     407  62.3      90  180  147   80  36.1
   3 crafty25.2               :    2952     31   339.0     540  62.8      64  273  132  135  24.4
   4 ID11248-128x10-se        :    2946     29   338.5     566  59.8      52  251  175  140  30.9
   5 ID36092                  :    2945     36   199.0     332  59.9      63  131  136   65  41.0
   6 ID35689                  :    2937     35   217.5     360  60.4      57  152  131   77  36.4
   7 ID11258-96x8-se-5        :    2934     31   281.0     490  57.3      72  197  168  125  34.3
   8 ID35975                  :    2923     32   251.0     436  57.6      57  171  160  105  36.7
   9 ID36089                  :    2919     36   182.0     321  56.7      54  111  142   68  44.2
  10 cheng4                   :    2917     37   164.0     293  56.0      67  124   80   89  27.3
  11 ID11258-128x10-se        :    2905     44   114.0     203  56.2      52   78   72   53  35.5
  12 ID11258-128x10-se-swa    :    2904     56    44.0      79  55.7      64   29   30   20  38.0
  13 amoeba                   :    2891     34   170.5     332  51.4      68  116  109  107  32.8
  14 scs-64x8-run1-550000     :    2881     36   155.0     307  50.5      83  106   98  103  31.9
  15 192x10-se-net58          :    2857     39   133.0     255  52.2     100   90   86   79  33.7
  16 ID11248-256x12-se        :    2743     39   106.5     307  34.7      60   54  105  148  34.2
  17 winter                   :    2737     35   104.5     318  32.9      53   64   81  173  25.5
  18 ID9149                   :    2735     41   100.0     267  37.5      57   62   76  129  28.5
  19 ID11258-24x3-se          :    2712    250     0.5       2  25.0      51    0    1    1  50.0
  20 ID11258-24x3-se-swa      :    2706    259     0.5       2  25.0      74    0    1    1  50.0
  21 ID11258                  :    2615     43    68.5     284  24.1      65   39   59  186  20.8
  22 crafty19.18              :    2605     36   123.5     539  22.9     100   79   89  371  16.5
  23 ID11258-16x2-se-3        :    2453     53    38.0     287  13.2      52   19   38  230  13.2
  24 ID11258-16x2-se-4        :    2451     50    40.0     321  12.5     ---   18   44  259  13.7

White advantage = 42.08 +/- 5.20
Draw rate (equal opponents) = 39.19 % +/- 0.97
```

## What is Knowledge Distillation?

First, let me point you at a decent [article](https://medium.com/neural-machines/knowledge-distillation-dc241d7c2322).

A brief discription:

When you train a network, you feed it the history and position info and the value (game outcome) and policy from the move made (supervised learning) or the policy values from the 800 node search. In distilling, you use regular training data for history and position info, but value and policy comes from the teacher network. And yes, you could distill to a bigger network.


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