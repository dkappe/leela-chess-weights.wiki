## What You Will be Able to do

After reading this article, you should be able to take a collection of PGN's and train a net using [lczero-training](https://github.com/LeelaChessZero/lczero-training).

## Getting Ready

[Note: this article assumes you are using Linux. Performing the same on Windows is possible, but as I don't use Windows, documenting the details will have to be left to someone else.]

You will need the following software:

1. `pgn-extract` - the supervised learning pgn parser is very brittle. As a starting point, I would run your pgn file through `pgn-extract` with `pgn-extract -7 -C < input.pgn > output.pgn`. See here for [details](https://www.cs.kent.ac.uk/people/staff/djb/pgn-extract/).
2. The "supervise" branch of my fork of [lczero](https://github.com/dkappe/lczero/tree/supervise). Yes `lczero` is the old engine for the nets, but it also has the supervised training code in it, which I fixed and reenabled. This should also be merged into the master branch of the original repo. I don't control that, so can only be confident that my fork has the right code.
3. The master branch of [lczero-training](https://github.com/LeelaChessZero/lczero-training). There's a fair bit of fiddling with setup here. You'll need CUDA-9.0 for tensorflow, et al, which is different than the CUDA-9.2, et al you got for lc0. I'll eventually add a section on configuration of this beast.

## The Process


