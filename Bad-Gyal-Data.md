**The data is still in process of being uploaded.**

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

The data, 2182167 lichess games played out to terminal and augmented with Q and policy data from Stockfish 10, can be found [here](https://www.dropbox.com/sh/ub4km22ear5q5d6/AADPkvqN3ilCzk2qfN3ZeVzoa?dl=0) under the directory 'Steinitz.'

More info as I have time.
