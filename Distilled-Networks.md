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
   1 ethereal             :    3264     38   364.0     411  88.6     100  328   72   11  17.5
   2 ID11258-120x9-se     :    2996     41   136.5     218  62.6      62  101   71   46  32.6
   3 ID11258-112x9-se     :    2988     29   261.0     428  61.0      67  183  156   89  36.4
   4 ID11258-64x6-se      :    2978     32   197.5     325  60.8      55  144  107   74  32.9
   5 ID11258-104x9-se     :    2976     33   191.0     318  60.1      71  139  104   75  32.7
   6 ID11258-112x10-se    :    2963     31   189.0     320  59.1      58  133  112   75  35.0
   7 ID11258-120x10-se    :    2958     30   239.5     406  59.0      57  173  133  100  32.8
   8 crafty25.2           :    2954     29   237.0     408  58.1      54  194   86  128  21.1
   9 ID11258-96x8-se-5    :    2952     30   241.0     413  58.4      52  173  136  104  32.9
  10 cheng4               :    2951     32   169.0     308  54.9      66  130   78  100  25.3
  11 ID11258-128x10-se    :    2941     30   218.5     385  56.8      83  151  135   99  35.1
  12 ID11258-48x5-se      :    2919     32   166.0     311  53.4      92  116  100   95  32.2
  13 amoeba               :    2887     30   151.0     321  47.0     100  111   80  130  24.9
  14 ID11258-32x4-se      :    2784     34   111.5     306  36.4     100   71   81  154  26.5
  15 winter               :    2717     32    88.0     329  26.7      85   56   64  209  19.5
  16 ID11258-24x3-se      :    2691     35    93.5     355  26.3     100   65   57  233  16.1
  17 crafty19.18          :    2589     37    77.5     417  18.6     100   48   59  310  14.1
  18 ID11258-16x2-se-4    :    2385     58    22.5     329   6.8     ---   10   25  294   7.6

White advantage = 52.21 +/- 5.77
Draw rate (equal opponents) = 35.51 % +/- 1.07
```

## Incomplete and Imperfect CPU Tournament

For a sense of strength, here a tournament, 2+2, Noomen 3, played twice, no tb. (Used ccrl loose anchors for ab engines.)

```
   # PLAYER               :  RATING  ERROR  POINTS  PLAYED   (%)  CFS(%)    W    D    L  D(%)
   1 ethereal             :    3264     38   364.0     411  88.6     100  328   72   11  17.5
   2 ID11258-120x9-se     :    2996     41   136.5     218  62.6      62  101   71   46  32.6
   3 ID11258-112x9-se     :    2988     29   261.0     428  61.0      67  183  156   89  36.4
   4 ID11258-64x6-se      :    2978     32   197.5     325  60.8      55  144  107   74  32.9
   5 ID11258-104x9-se     :    2976     33   191.0     318  60.1      71  139  104   75  32.7
   6 ID11258-112x10-se    :    2963     31   189.0     320  59.1      58  133  112   75  35.0
   7 ID11258-120x10-se    :    2958     30   239.5     406  59.0      57  173  133  100  32.8
   8 crafty25.2           :    2954     29   237.0     408  58.1      54  194   86  128  21.1
   9 ID11258-96x8-se-5    :    2952     30   241.0     413  58.4      52  173  136  104  32.9
  10 cheng4               :    2951     32   169.0     308  54.9      66  130   78  100  25.3
  11 ID11258-128x10-se    :    2941     30   218.5     385  56.8      83  151  135   99  35.1
  12 ID11258-48x5-se      :    2919     32   166.0     311  53.4      92  116  100   95  32.2
  13 amoeba               :    2887     30   151.0     321  47.0     100  111   80  130  24.9
  14 ID11258-32x4-se      :    2784     34   111.5     306  36.4     100   71   81  154  26.5
  15 winter               :    2717     32    88.0     329  26.7      85   56   64  209  19.5
  16 ID11258-24x3-se      :    2691     35    93.5     355  26.3     100   65   57  233  16.1
  17 crafty19.18          :    2589     37    77.5     417  18.6     100   48   59  310  14.1
  18 ID11258-16x2-se-4    :    2385     58    22.5     329   6.8     ---   10   25  294   7.6

White advantage = 52.21 +/- 5.77
Draw rate (equal opponents) = 35.51 % +/- 1.07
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