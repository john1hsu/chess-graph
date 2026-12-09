---
id: kt:knight-versus-pawn
type: EndgameType
title: Knight versus pawn
aliases: [Knight against pawn, Knight vs pawn, Knight vs. pawn, Knight versus one pawn, Knight against a lone pawn, Knight vs. one pawn]
domain: endgames
summary: >-
  The endgame of king and knight against king and a single pawn. A lone knight can usually stop the
  pawn if it reaches a square on the pawn's path or has a forking check ready for the new queen, but a
  rook's pawn near the corner is its hardest opponent; the knight's side almost never wins, except by a
  rare mate when the defending king is shut in front of its own rook's pawn.
fen: "8/8/8/8/8/8/p1K5/k1N5 w - - 0 1"
status: current
volatile: false
verified: 2026-12-09
broader: [kt:chess-endgame]
related: [kt:queen-versus-pawn, kt:rook-versus-pawn, kt:two-knights-versus-pawn, kt:knight-versus-bishop, kt:passed-pawn, kt:stalemate]
relations:
  - {predicate: usesTechnique, object: kt:fork}
  - {predicate: usesTechnique, object: kt:domination}
sources:
  - id: s1
    title: "The 100 Endgames You Must Know Workbook (excerpt: contents and solutions to chapter 2, Knight vs. pawn)"
    publisher: Jesús de la Villa, New In Chess (2019)
    url: https://www.newinchess.com/media/wysiwyg/product_pdf/9076.pdf
    type: book
    accessed: 2026-12-09
  - id: s2
    title: "Dvoretsky's Endgame Manual, fourth edition (excerpt: contents and chapter 3)"
    publisher: Mark Dvoretsky, Russell Enterprises (2014); excerpt hosted by New In Chess
    url: https://www.newinchess.com/media/wysiwyg/product_pdf/2703.pdf
    type: book
    accessed: 2026-12-09
  - id: s3
    title: "Knight Endgames (excerpt: contents and sample pages)"
    publisher: Vlado Kovačević, Chess Fortress (2024); excerpt hosted by De Beste Zet
    url: https://www.debestezet.nl/catalog/images/PDF/Knight%20Endgames.pdf
    type: book
    accessed: 2026-12-09
  - id: s4
    title: "Pandolfini's Puzzler #59: A Knight Can Stop a Pawn"
    publisher: Chess.com
    url: https://www.chess.com/article/view/pandolfinis-puzzler-59-a-knight-can-stop-a-pawn
    type: publication
    accessed: 2026-12-09
  - id: s5
    title: "Knight vs Pawn (Endgame Column)"
    publisher: Charlotte Chess Center
    url: https://www.charlottechesscenter.org/post/knight-vs-pawn
    type: community
    accessed: 2026-12-09
created: 2026-12-09
---

# Knight versus pawn

Knight versus pawn is the ending in which one side has king and knight and the other king and a single pawn. It usually arises when a knight has been given up, or has been left alone, to stop a passed pawn while the kings are busy elsewhere. Endgame manuals treat it as a basic ending in its own right: Mark Dvoretsky's manual gives it a chapter of its own, with sections on the king trapped in the corner, the knight against a rook's pawn, and the knight defending its own pawn,[^s2] and Vlado Kovačević's monograph on knight endings opens its second part with "knight versus one pawn" before moving on to knights against two and three pawns.[^s3] Jesús de la Villa includes it among the endings every player must know and devotes a chapter of exercises to it in his workbook.[^s1]

## When the knight holds

The basic question is whether the knight, with or without help from its king, can stop the pawn. Pandolfini's Puzzler states the working rule: an unsupported knight stops a pawn if it can safely occupy a square in the pawn's path (the corner square of a rook's pawn possibly excepted) or if it has a forking check ready when the pawn promotes.[^s4] The Charlotte Chess Center's column frames the same ending as an exercise in counting knight moves, gaining tempi with checks, and keeping a fork in reserve against the new queen.[^s5]

Two practical consequences follow. First, the knight's best post is usually directly in front of the pawn. In Mednis–Fontaine, Cannes 1996, de la Villa shows that the knight standing on the pawn's path guarantees the draw, but that only one square does the job and which one depends on who is to move.[^s1] Second, the right knight route depends on where the enemy king stands: in Petraki–Papadimitriou, Nikea 2005, the natural check 66.Nc1+? lost, while 66.Nb4+ would have held, because the attacking king could then help its pawn forward.[^s1] Pandolfini's examples show the same tempo play with knight checks against a centre pawn, a bishop's pawn and a knight's pawn, finishing with a fork of the newly promoted queen.[^s4]

## The rook's pawn

The edge of the board is the knight's enemy. A knight near the corner has few squares, and Pandolfini's rule makes an exception for the corner square of a rook's pawn, and Dvoretsky gives the knight against a rook's pawn a section of its own.[^s4][^s2] Against a rook's pawn further back, the defence relies on finding the right circuit of squares from which the knight can keep returning to the pawn's path and fork after promotion.[^s4][^s1] De la Villa's exercise from Spain–Ker, Wanganui 2006/07, turns on choosing the correct knight route against a rook's pawn and shows how quickly a wrong square loses.[^s1]

## Can the knight win?

Normally the knight's side plays for a draw: the Charlotte column notes that the knight cannot win alone except in extreme cases, chiefly when the pawn is an advanced rook's pawn and the defending king is stuck in front of it.[^s5] Dvoretsky's chapter accordingly begins with the mating case of the king in the corner, alongside the drawn positions that look similar.[^s2] De la Villa's example from Dale–Devarajh, Sandy Bay 2010, shows the danger: the advance 63...a3?? allowed the knight to manoeuvre to a mating square while the white king held the black king on a1 and a2, and the game ended 69.Nc1 a2 70.Nb3#; 63...Ka3 would have drawn.[^s1]

## Example position

In the FEN above (White Kc2, Nc1; Black Ka1, Pa2), White to move plays Nb3, which is mate: the white king covers b1 and b2 and the black pawn blocks a2. This is the final pattern of the Dale–Devarajh exercise.[^s1] De la Villa observes that most of the squares from which the knight can deliver such a mate are dark squares, a useful guide when planning the knight's route.[^s1]

## Pitfalls

- Checking automatically. A check that drives the enemy king towards its pawn can lose, as in Petraki–Papadimitriou; first ask where the king wants to go.[^s1]
- Ignoring the fork. If the knight cannot reach the pawn's path, a square from which it forks king and new queen may still save the game.[^s4]
- Pushing a rook's pawn carelessly. The defender with the pawn must keep the king out of the corner box, or the "drawn" ending becomes a mate.[^s1][^s5]

## Connections

Knight versus pawn is a basic case of the **chess endgame** and one of a family of piece-against-pawn endings alongside **queen versus pawn**, **rook versus pawn** and **two knights versus pawn**, which Kovačević treats in the same part of his book.[^s3] The knight's chief weapons are the **fork** after promotion and **domination** of the pawn's path, and in Pandolfini's last example the knight's side even draws by building a barrier and then giving up the knight for a **stalemate** of the enemy king in the corner.[^s4] The ending often decides **knight versus bishop** and other minor-piece endings in which one side sacrifices for a **passed pawn**, as in de la Villa's exercises from practical games.[^s1][^s2]

## Sources
[^s1]: J. de la Villa, *The 100 Endgames You Must Know Workbook*, New In Chess (2019), excerpt including solutions to chapter 2 "Knight vs. pawn". https://www.newinchess.com/media/wysiwyg/product_pdf/9076.pdf (accessed 2026-12-09)
[^s2]: M. Dvoretsky, *Dvoretsky's Endgame Manual*, 4th edition, Russell Enterprises (2014), excerpt (contents, chapter 2 "Knights versus Pawns"; chapter 3). https://www.newinchess.com/media/wysiwyg/product_pdf/2703.pdf (accessed 2026-12-09)
[^s3]: V. Kovačević, *Knight Endgames*, Chess Fortress (2024), excerpt (contents, section 2 "Knight(s) versus Pawn"). https://www.debestezet.nl/catalog/images/PDF/Knight%20Endgames.pdf (accessed 2026-12-09)
[^s4]: "Pandolfini's Puzzler #59: A Knight Can Stop a Pawn", Chess.com. https://www.chess.com/article/view/pandolfinis-puzzler-59-a-knight-can-stop-a-pawn (accessed 2026-12-09)
[^s5]: Charlotte Chess Center, "Knight vs Pawn", Endgame Column. https://www.charlottechesscenter.org/post/knight-vs-pawn (accessed 2026-12-09)
