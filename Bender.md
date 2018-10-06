## Rand Root Mod

```
Rank Name                          Elo     +/-   Games   Score   Draws
   0 Komodo 12 TB 1                -53      64      40   42.5%   65.0%
   1 Bender Rand Root               89      89      20   62.5%   65.0%
   2 Bender No Rand Root            17      92      20   52.5%   65.0%

40 of 40 games finished.
```

Leela Ratio

```
===
GPU:                 GTX 1070
Stockfish threads:   1
Stockfish hash:      16
Stockfish depth:     27
Stockfish nps:       1473744
Leela threads:       2
Leela nodes:         200000
Leela nps:           5309
Leela Ratio:         3.152
Leelafish Ratio:     7.378
===
```

The random root mod, which picks a random root move 1/16th of the time, and a move randomly, but proportional to Q 3/16th of the time (all after 4000 nodes have been completed). I expected it to play worse, but yield better multipv results. It did slightly better, but the sample (20 games per setting against Komodo 12) is small.

