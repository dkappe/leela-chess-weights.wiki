# What if you distilled a leela net to a NNUE?

You’d get Night Nurse. Well, almost. The leela-style net in question is [Bad Gyal](https://github.com/dkappe/leela-chess-weights/wiki/Bad-Gyal), which was developed independently without any leela data. It runs on lc0, Allie, Scorpio and a0lite.

But before we get into exactly how Night Nurse was developed, maybe a little bit of background on NNUE’s.

## What’s an NNUE?

Without getting too far into the technical details of NNUE, the acronym stands for “Efficiently Updateable Neural Network.” It’s essentially a shallow, fully connected net with the neat trick that between positions only a small number of inputs change and a limited part of the net needs to be recomputed. As a result, it can run efficiently on a CPU and doesn’t require a GPU to run.

This network takes chess board features and produces an evaluation which is used instead of a hand crafted Evaluation. Depending on the size of the net, it will run at 50%-80% of the speed of a hand crafted eval.

## Training a NNUE

All the code and know-how we have for nnue comes from Shogi. The first thing you do when you train a network is generate a billion positions worth of training data using Stockfish’s native eval at some shallow depth (folklore says 8). Let’s take a look at a text representation of such a training record:

```
fen 8/8/4k3/p7/1bK5/1P6/P7/8 b - - 4 1
move e6e5
score 152
ply 51
result 0
e
```
