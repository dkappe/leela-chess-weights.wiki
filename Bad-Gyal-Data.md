**The data has finished uploading. Mega.nz lowered their free storage from 50GB to 15GB, so I had to relocate to Drop Box. **

These are Bad Gyal V4 training files.

**Note: the data has Q and Policy, but the data for WDL is zeroed out. It isn't useful for training a WDL head, just classical.**

```
model:
  filters: 128
  residual_blocks: 10
  se_ratio: 4
  value: classical
...
```

The data, 2182167 lichess games played out to terminal and augmented with Q and policy data from Stockfish 10, can be found [here](https://www.dropbox.com/sh/ub4km22ear5q5d6/AADPkvqN3ilCzk2qfN3ZeVzoa?dl=0).

More info as I have time.

## Other Data

CCRL can be found [here](https://blog.lczero.org/2018/09/a-standard-dataset.html). Regular leela data can be found [here](http://data.lczero.org/files/).

## PGN to Terminal

One of the issues with human and recent engine games is that they end too early, through resignation or agreed upon draws. You can end up with a net that doesn’t play well with an extra queen or gets lost in the endgame. To that end, I’ve taken all the kingbase 2300+ games and the ccrl and cegt files and played them to terminal with sf10 100k nodes with 6 man TB. You can find them [here](https://www.dropbox.com/sh/1ja6p2zno0wenia/AADIrxeVnKUVMXxKkIhH0K4aa?dl=0)
## Converting PGN

You can use [this tool](https://github.com/DanielUranga/trainingdata-tool) to convert pgn's to training data.
