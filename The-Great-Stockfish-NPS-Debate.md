# Are Big Nets Hurting Stockfish?

With ever growing NNUE net sizes, the NPS of stockfish is going down. This has to be a bad thing, right? Well, before we try to answer that question, let’s put some actual numbers to this debate. Using the avx2 and generally fastest official Stockfish builds, we captured the nps result of bench on an idle system.

![SF NPS](https://raw.githubusercontent.com/dkappe/leela-chess-weights/master/604291B5-A832-4E3F-AC3C-6554A361C7A8.jpeg)

As you can see, while the NPS has gone down, it’s nowhere near the 40%-50% drop that some have been talking about. But is has gone down. Maybe not 40%, but from SF11 to SF14 a not inconsequential 20%. Won’t this have consequences that offset the increased strength of the net?

Well, one reason that might not be so is the nature of ab searches. The better the move ordering, the fewer nodes a search will visit to get to the same depth. It stands to reason that a better evaluation might yield a better move ordering. But without a doubt, it does take longer for SF14 to get to the same depth as SF11. Might there not be a horizon effect, where at some point the bigger net is missing moves that it’s weaker, quicker rivals see? Could the big nets be outsearched?
