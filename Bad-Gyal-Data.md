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

## Converting PGN

You can use [this tool](https://github.com/DanielUranga/trainingdata-tool) to convert pgn's to training data.
