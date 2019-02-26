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
   1 ethereal             :    3269     40   361.0     405  89.1     100  327   68   10  16.8
   2 ID11258-112x9-se     :    2984     28   257.0     422  60.9      50  181  152   89  36.0
   3 ID11258-120x9-se     :    2984     53    75.5     122  61.9      57   56   39   27  32.0
   4 ID11258-64x6-se      :    2978     30   195.5     319  61.3      64  143  105   71  32.9
   5 ID11258-104x9-se     :    2970     35   187.0     312  59.9      68  136  102   74  32.7
   6 ID11258-112x10-se    :    2958     33   185.5     314  59.1      54  130  111   73  35.4
   7 ID11258-120x10-se    :    2956     28   237.0     400  59.2      51  171  132   97  33.0
   8 crafty25.2           :    2955     30   236.0     402  58.7      61  194   84  124  20.9
   9 cheng4               :    2949     29   167.0     302  55.3      51  128   78   96  25.8
  10 ID11258-96x8-se-5    :    2949     30   238.5     408  58.5      68  172  133  103  32.6
  11 ID11258-128x10-se    :    2939     29   216.0     379  57.0      82  150  132   97  34.8
  12 ID11258-48x5-se      :    2918     31   164.0     305  53.8      92  115   98   92  32.1
  13 amoeba               :    2885     31   150.0     317  47.3     100  111   78  128  24.6
  14 ID11258-32x4-se      :    2777     35   108.5     300  36.2      99   69   79  152  26.3
  15 winter               :    2714     34    87.0     325  26.8      83   56   62  207  19.1
  16 ID11258-24x3-se      :    2690     35    93.0     349  26.6     100   65   56  228  16.0
  17 crafty19.18          :    2589     37    77.5     411  18.9     100   48   59  304  14.4
  18 ID11258-16x2-se-4    :    2380     56    22.0     324   6.8     ---   10   24  290   7.4

White advantage = 50.46 +/- 6.13
Draw rate (equal opponents) = 35.37 % +/- 1.13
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