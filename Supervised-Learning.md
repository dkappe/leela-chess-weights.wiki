## What You Will be Able to do

After reading this article, you should be able to take a collection of PGN's and train a net using [lczero-training](https://github.com/LeelaChessZero/lczero-training).

## Getting Ready

[Note: this article assumes you are using Linux. Performing the same on Windows is possible, but as I don't use Windows, documenting the details will have to be left to someone else.]

You will need the following software:

1. `pgn-extract` - the supervised learning pgn parser is very brittle. As a starting point, I would run your pgn file through `pgn-extract` with `pgn-extract -7 -C < input.pgn > output.pgn`. See here for [details](https://www.cs.kent.ac.uk/people/staff/djb/pgn-extract/).

