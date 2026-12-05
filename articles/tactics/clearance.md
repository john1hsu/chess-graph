---
id: kt:clearance
type: TacticalMotif
title: Clearance
aliases: [Clearance sacrifice, Line clearance, Square clearance, Square vacation, Vacating a square, Clearing a line]
domain: tactics
summary: >-
  A tactic in which a player moves one of their own pieces, usually with tempo and often as a sacrifice,
  off a square or line that it is blocking, so that another of their own pieces can use that square or
  line to deliver mate or win material.
fen: "2r2r1k/pp4R1/5P2/8/8/6Q1/PPPq4/1K6 w - - 0 1"
status: current
volatile: false
verified: 2026-12-05
broader: [kt:chess-tactics, kt:sacrifice]
related: [kt:decoy, kt:interference, kt:combination, kt:open-file]
relations:
  - {predicate: contrastsWith, object: kt:deflection}
  - {predicate: contrastsWith, object: kt:discovered-attack}
  - {predicate: enables, object: kt:checkmate}
  - {predicate: exemplifiedBy, object: kt:bristol-theme}
  - {predicate: exemplifiedBy, object: kt:chess-problems}
sources:
  - id: s1
    title: "Winning Chess Tactics (sample: contents, introduction and Chapter 10, Clearance Sacrifice)"
    publisher: Yasser Seirawan (via New In Chess)
    url: https://www.newinchess.com/media/wysiwyg/product_pdf/82202.pdf
    type: book
    accessed: 2026-12-05
  - id: s2
    title: "Attacking Manual 2 (excerpt: contents and Chapter 1)"
    publisher: Jacob Aagaard, Quality Chess
    url: https://qualitychess.co.uk/wp-content/uploads/2024/02/attacking_manual_2.pdf
    type: book
    accessed: 2026-12-05
  - id: s3
    title: "Square and Line Clearance in chess problems"
    publisher: Satanick Mukhuty, ChessBase India
    url: https://chessbase.in/news/square-and-line-clearances-in-chess-problems
    type: publication
    accessed: 2026-12-05
  - id: s4
    title: "Clearance Tactics Trainer: Examples, Replays & Practice"
    publisher: Tryfon Gavriel, ChessWorld.net
    url: https://www.chessworld.net/chess-clearance.asp
    type: community
    accessed: 2026-12-05
  - id: s5
    title: "Champion Tactics with GM Wolff - Clearance Sacrifice"
    publisher: Chess.com
    url: https://www.chess.com/lessons/theme/clearance-sacrifice
    type: publication
    accessed: 2026-12-05
  - id: s6
    title: "Line Clearing Tactics to Win!"
    publisher: ChessKid.com
    url: https://www.chesskid.com/learn/articles/line-clearing-tactics-to-win
    type: publication
    accessed: 2026-12-05
created: 2026-12-05
---

# Clearance

**Clearance** is the tactic of getting one of your own pieces out of the way. Often a player has a winning move, such as a mate or a big material gain, but one of their own pieces stands on the square or line it needs. A quiet retreat of that blocker would give the opponent a free move to defend. So the blocker is moved by force instead, often as a sacrifice that the opponent has to accept.[^s1] Chess.com's lesson series describes the clearance sacrifice the same way: a piece is given up so that its square becomes free for another of the player's pieces.[^s5]

## Line clearance and square clearance

Teaching sources split the idea into two shapes. In **square clearance** (square vacation) a piece leaves a square so that a different piece can land there. In **line clearance** a piece leaves a file, rank or diagonal so that a long-range piece behind it can use the whole line.[^s3][^s4] ChessWorld's trainer lists square, file, diagonal and rank clearance as separate patterns. It calls clearance a blocker-and-beneficiary tactic, and notes that it need not always involve a sacrifice.[^s4] ChessKid's line-clearing lesson for younger players boils it down to moving one of your own pieces aside so another piece can use the line.[^s6] Jacob Aagaard's *Attacking Manual 2* gives "Vacating Squares" and "Line clearance" their own sections, the second inside its chapter on king safety. That placement shows how often clearance serves an attack on the king.[^s2]

## How to make it work

Yasser Seirawan's *Winning Chess Tactics* gives a chapter to the clearance sacrifice and stresses that the blocker must move with force.[^s1]

- **Clear with check.** This is the best method, because the opponent must answer the check and has no time to cover the key square.[^s1]
- **Clear with a capture.** This is the next best method. If the opponent declines to recapture, the clearing side has simply won material.[^s1]
- **Keep the checks coming.** A string of forcing moves stops the defender from making the single move that would hold.[^s1]

In Seirawan's main example, Lisitsin–Zagoriansky (USSR 1936), White's rook on g7 stands in the way of a queen mate on that square. Two tempting tries fail: 1.Rg8+? runs into 1...Rxg8, and 1.Rxf7? into 1...Qxf7. The clearance 1.Rh7+! wins, because after 1...Kxh7 the queen mates on g7.[^s1] A second example in the same chapter has a white queen on f5 occupying the square a knight needs for a check. The line 1.Qxg5+! Nxg5 2.Nf5+ Kg6 3.h5# frees f5 with a capture-check.[^s1]

## Example position

The diagram position was made for this article on the pattern of Seirawan's Lisitsin–Zagoriansky example (White to move).[^s1] Black threatens 1...Qxc2+ 2.Ka1 Qc1#, so White has no time for slow play. A queen on g7, protected by the f6-pawn, would be mate, but White's own rook is on that square. A quiet move such as 1.Rg4 lets Black defend with 1...Rg8. 1.Rg8+? fails because Black can answer 1...Rxg8. The clearance **1.Rh7+!** leaves the g-file with check. Black's only legal reply is 1...Kxh7, since the queen now covers g8 and the pawn covers g7, and **2.Qg7#** follows. The rook was not lost for nothing; it was simply in the way.[^s1][^s5]

## Clearance in problems

Composers have long used clearance as a theme in their own right. ChessBase India's problem series defines clearance as giving up material on purpose to clear a square or a line.[^s3] One named form is the **Bristol** theme. A line piece travels along a line so that a second line piece can later use it in the same direction. The article illustrates it with Frank Healey's prize-winning problem from the Bristol tournament of 1861, whose key is 1.Rh1!.[^s3] The same article shows more extreme cases. In a mate-in-five by Milan Vukcevich (6th WCCT, 1996), White clears five units off the d-file. In a mate-in-ten by Vyacheslav Andreyev (Russian Team Championship 1986), White makes one clearing move after another before the final mate.[^s3]

## Pitfalls

- **Clearing without force.** A slow clearing move gives the defender the tempo to cover the square, which is the whole reason the sacrifice exists.[^s1]
- **Mixing it up with its neighbours.** Deflection and decoy move an *enemy* piece; clearance moves one of your *own* pieces.[^s4] In a discovered attack the line behind the moving piece already carries a threat, while clearance often aims at a square that only becomes useful once it is empty.[^s4]
- **Missing the follow-up.** Clearance often sets up a second motif. ChessWorld's practice examples pair it with a knight fork, a decoy or a mating attack.[^s4]

## Connections

Clearance is one of the **chess tactics** and is usually carried out as a **sacrifice**.[^s1][^s5] It **contrasts with** **deflection**, which drives away an enemy defender, and with the **discovered attack**, which uncovers a threat that already exists.[^s4] It is related to the **decoy**, which ChessWorld lists as a neighbouring motif, and to **interference**, its mirror image: interference blocks an enemy line, while clearance unblocks one of your own.[^s3][^s4] Clearance is a common link in a **combination** and often **enables** **checkmate**, as in Seirawan's examples.[^s1] Line clearance also opens files for rooks, much as an **open file** gives them room to work.[^s2][^s4] In **chess problems** it is **exemplified by** the **Bristol** theme and by long clearance chains.[^s3]

## Sources

[^s1]: Yasser Seirawan, *Winning Chess Tactics*, sample pages including Chapter 10 "Clearance Sacrifice". https://www.newinchess.com/media/wysiwyg/product_pdf/82202.pdf (accessed 2026-12-05)
[^s2]: Jacob Aagaard, *Attacking Manual 2*, Quality Chess, excerpt (contents and Chapter 1). https://qualitychess.co.uk/wp-content/uploads/2024/02/attacking_manual_2.pdf (accessed 2026-12-05)
[^s3]: Satanick Mukhuty, "Square and Line Clearance in chess problems", ChessBase India, 13 July 2019. https://chessbase.in/news/square-and-line-clearances-in-chess-problems (accessed 2026-12-05)
[^s4]: Tryfon Gavriel, "Clearance Tactics Trainer: Examples, Replays & Practice", ChessWorld.net. https://www.chessworld.net/chess-clearance.asp (accessed 2026-12-05)
[^s5]: Chess.com, "Champion Tactics with GM Wolff - Clearance Sacrifice". https://www.chess.com/lessons/theme/clearance-sacrifice (accessed 2026-12-05)
[^s6]: ChessKid.com, "Line Clearing Tactics to Win!". https://www.chesskid.com/learn/articles/line-clearing-tactics-to-win (accessed 2026-12-05)
