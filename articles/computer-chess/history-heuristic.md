---
id: kt:history-heuristic
type: Technique
title: History heuristic
aliases: [History table, History heuristic table, History move ordering, Schaeffer's history heuristic]
domain: computer-chess
summary: >-
  A dynamic move-ordering technique introduced by Jonathan Schaeffer in 1983 that keeps a table of
  how often each move, identified by its from- and to-squares, has been best or caused a cutoff
  anywhere in the search tree, and searches moves with higher scores first.
fen: "6k1/5ppp/8/8/8/8/r4PPP/4R1K1 b - - 0 1"
status: current
volatile: false
verified: 2026-12-07
broader: [kt:move-ordering]
related: [kt:alpha-beta-pruning, kt:iterative-deepening, kt:transposition-table, kt:killer-heuristic]
relations:
  - {predicate: partOf, object: kt:move-ordering}
  - {predicate: developedBy, object: kt:jonathan-schaeffer}
  - {predicate: influencedBy, object: kt:killer-heuristic}
  - {predicate: contrastsWith, object: kt:butterfly-heuristic}
  - {predicate: leadsTo, object: kt:relative-history-heuristic}
sources:
  - id: s1
    title: "AI Publications 1983 (publication list)"
    publisher: Jonathan Schaeffer, University of Alberta
    url: https://webdocs.cs.ualberta.ca/~jonathan/PREVIOUS/Papers/ai.1983.html
    type: academic
    accessed: 2026-12-07
  - id: s2
    title: "Computer Chess and Search (for the Encyclopedia of Artificial Intelligence, 2nd ed.; report dated 1991)"
    publisher: T. A. Marsland, University of Alberta
    url: https://webdocs.cs.ualberta.ca/~tony/RecentPapers/encyc.mac-1991.pdf
    type: academic
    accessed: 2026-12-07
  - id: s3
    title: "Searching for Chess (draft, July 1987)"
    publisher: T. A. Marsland, University of Alberta Computing Science
    url: https://webdocs.cs.ualberta.ca/~tony/TechnicalReports/TR87-6.pdf
    type: academic
    accessed: 2026-12-07
  - id: s4
    title: "The Anatomy of Chess Programs (AAAI Technical Report WS-97-04)"
    publisher: T. A. Marsland, AAAI
    url: https://cdn.aaai.org/Workshops/1997/WS-97-04/WS97-04-006.pdf
    type: academic
    accessed: 2026-12-07
  - id: s5
    title: "Research Re: Search & Re-Search (PhD thesis, 1996; arXiv 2403.13705)"
    publisher: Aske Plaat, via arXiv
    url: https://arxiv.org/pdf/2403.13705
    type: academic
    accessed: 2026-12-07
  - id: s6
    title: "The relative history heuristic (Computers and Games 2004, LNCS 3846)"
    publisher: M. H. M. Winands, E. C. D. van der Werf, H. J. van den Herik and J. W. H. M. Uiterwijk; Tilburg University research portal
    url: https://research.tilburguniversity.edu/en/publications/the-relative-history-heuristic/
    type: academic
    accessed: 2026-12-07
  - id: s7
    title: "Butterfly Heuristic"
    publisher: Chess Programming Wiki
    url: https://www.chessprogramming.org/Butterfly_Heuristic
    type: community
    accessed: 2026-12-07
created: 2026-12-07
---

# History heuristic

The history heuristic is a way for a chess program to learn, during a single search, which moves tend to be good, and to try those moves first. Jonathan Schaeffer published it as "The History Heuristic" in the journal of the International Computer Chess Association in 1983.[^s1] Aske Plaat, whose thesis Schaeffer co-supervised, describes it as a technique for automatically identifying moves that were repeatedly good.[^s5]

## How it works

Alpha-beta search prunes most when the move that refutes the opponent's play is searched first, so every engine spends effort guessing that move. The history heuristic keeps a record for every legal move seen anywhere in the tree of how successful it has been, independent of the line of play in which it occurred.[^s2] A move is identified only by its from-square and to-square, so a pair of 64×64 tables, one per side, is enough to count how often each move has been best.[^s2][^s3] When the search reaches a new interior node, it sorts the moves so that those with the highest counts are tried first.[^s3] Marsland's elementary description is a table whose entries measure how often the corresponding move has recently pruned the search.[^s4]

Because the table ignores the rest of the position, it is crude, but that is also its strength: information gathered in one corner of the tree is shared with every other node, not just with sibling positions at the same depth.[^s2][^s3] Plaat notes that the method needs no game-specific knowledge, since the program learns from its own search which moves are good.[^s5]

## Relation to killer moves

The older killer heuristic records, for each level of the tree, a few quiet moves that caused cutoffs there; a typical implementation keeps only the two most frequent killers per level.[^s2][^s3] Marsland calls the history table a generalisation of this idea, and Plaat says the history heuristic generalises and improves on killer moves and refutation tables.[^s4][^s5] Marsland adds that many programs use a history table; the key difference is scope, since killers are kept per level while the history table is shared across the whole tree.[^s3][^s4]

## Effectiveness

Marsland's experiments on the Bratko-Kopec test positions found that transposition and refutation tables combined well with the history heuristic, and that together they brought the search close to the minimal game tree.[^s2][^s3] Plaat points to Schaeffer's extensive study of how the history heuristic compares with the other alpha-beta enhancements, and reports that the checkers program Chinook and the chess program Phoenix use it.[^s5]

## Example

In the diagram (White: Kg1, Re1, pawns f2, g2, h2; Black: Kg8, Ra2, pawns f7, g7, h7), Black is to move, and almost every rook move, such as ...Ra3 or ...Rb2, allows the back-rank mate Re8#. As the engine searches Black's many alternatives, the same White reply, rook from e1 to e8, refutes one after another. Each refutation raises the history score for e1–e8, so after the first few siblings that move is tried immediately, and the cutoff comes without examining White's other moves. Only a handful of moves, such as ...Ra8, ...Re2, ...Kf8 or a pawn move that makes luft, avoid it, and the table steers the search to test the mate first in all the others.[^s2][^s4]

## Pitfalls and refinements

Researchers have also tried other ways of counting. Dap Hartmann's butterfly heuristic counted how often a move is tried at all, and he himself expected it to be far less effective than the history heuristic; it was proposed only as a thought experiment.[^s7] Winands, van der Werf, van den Herik and Uiterwijk combined the two counts into the relative history heuristic, presented at Computers and Games 2004.[^s6][^s7]

## Connections

The history heuristic is one of the dynamic mechanisms of **move ordering** that make **alpha-beta pruning** efficient, and it works alongside the **transposition table** and **iterative deepening**, which supply the first move to try.[^s2][^s3] It was **developed by Jonathan Schaeffer** and grew out of the **killer heuristic**, which it generalises.[^s1][^s5] It **contrasts with** Hartmann's **butterfly heuristic** and **leads to** the **relative history heuristic**, which combines the two counts.[^s6][^s7]

## Sources
[^s1]: J. Schaeffer, "AI Publications 1983" (lists "The History Heuristic", *ICCA Journal* 6(3), 1983, pp. 16–19), University of Alberta. https://webdocs.cs.ualberta.ca/~jonathan/PREVIOUS/Papers/ai.1983.html (accessed 2026-12-07)
[^s2]: T. A. Marsland, "Computer Chess and Search", report for the *Encyclopedia of Artificial Intelligence*, 2nd ed. (1991). https://webdocs.cs.ualberta.ca/~tony/RecentPapers/encyc.mac-1991.pdf (accessed 2026-12-07)
[^s3]: T. A. Marsland, "Searching for Chess", University of Alberta draft report (July 1987). https://webdocs.cs.ualberta.ca/~tony/TechnicalReports/TR87-6.pdf (accessed 2026-12-07)
[^s4]: T. A. Marsland, "The Anatomy of Chess Programs", AAAI Technical Report WS-97-04 (1997). https://cdn.aaai.org/Workshops/1997/WS-97-04/WS97-04-006.pdf (accessed 2026-12-07)
[^s5]: A. Plaat, *Research Re: Search & Re-Search*, PhD thesis, Erasmus University Rotterdam (1996), arXiv 2403.13705. https://arxiv.org/pdf/2403.13705 (accessed 2026-12-07)
[^s6]: M. H. M. Winands, E. C. D. van der Werf, H. J. van den Herik and J. W. H. M. Uiterwijk, "The relative history heuristic", *Computers and Games 2004*, LNCS 3846, Springer (2006), pp. 262–272. https://research.tilburguniversity.edu/en/publications/the-relative-history-heuristic/ (accessed 2026-12-07)
[^s7]: Chess Programming Wiki, "Butterfly Heuristic". https://www.chessprogramming.org/Butterfly_Heuristic (accessed 2026-12-07)
