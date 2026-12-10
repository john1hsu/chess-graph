---
id: kt:numeric-annotation-glyphs
type: Notation
title: Numeric Annotation Glyphs
aliases: [NAG, NAGs, Numeric Annotation Glyph, PGN annotation glyphs, PGN NAGs]
domain: rules-and-notation
summary: >-
  The PGN standard's language-independent way of storing evaluation symbols: a dollar sign
  followed by a number from 0 to 255, where $1–$9 judge the move just played, $10–$135 describe
  the position and $136–$139 describe time pressure, so that software can display the familiar
  "!", "?", "+-" and Informant-style signs.
status: current
volatile: false
verified: 2026-12-10
broader: [kt:portable-game-notation]
related: [kt:chess-notation, kt:annotating-your-games, kt:zugzwang, kt:initiative, kt:chess-informant]
relations:
  - {predicate: partOf, object: kt:portable-game-notation}
  - {predicate: influencedBy, object: kt:chess-informant}
  - {predicate: developedBy, object: kt:steven-j-edwards}
sources:
  - id: s1
    title: "Standard: Portable Game Notation Specification and Implementation Guide (revised 1994-03-12), sections 8.2.3.8, 8.2.4 and 10"
    publisher: Steven J. Edwards (coordinator), rec.games.chess; copy distributed with Apple's Chess application
    url: https://opensource.apple.com/source/Chess/Chess-105.0.14/Documentation/PGN-Standard.txt.auto.html
    type: primary-record
    accessed: 2026-12-10
  - id: s2
    title: "Numeric Annotation Glyphs (NAGs)"
    publisher: Scid vs. PC documentation
    url: https://scidvspc.sourceforge.net/doc/NAGs.htm
    type: official-project
    accessed: 2026-12-10
  - id: s3
    title: "Proposal to encode symbols for chess notation (ISO/IEC JTC1/SC2/WG2 N4783R2, L2/17-033R2)"
    publisher: Michael Everson and Garth Wallace, Unicode Technical Committee document register
    url: https://www.unicode.org/L2/L2017/17033r2-n4783r2-chess-notation.pdf
    type: primary-record
    accessed: 2026-12-10
  - id: s4
    title: "Commentary symbols (ChessBase 17 help)"
    publisher: ChessBase
    url: https://help.chessbase.com/cbase/17/eng/commentary_symbols.htm
    type: publication
    accessed: 2026-12-10
  - id: s5
    title: "The universal chess language of the Informant, part 3"
    publisher: Diana Mihajlova, ChessBase News (2021-03-12)
    url: https://en.chessbase.com/post/the-universal-chess-language-of-the-informant-part-3
    type: publication
    accessed: 2026-12-10
created: 2026-12-10
---

# Numeric Annotation Glyphs

Numeric Annotation Glyphs (NAGs) are the part of Portable Game Notation that stores evaluation symbols. A NAG is a dollar sign followed by a non-negative integer, and the integer must lie between 0 and 255; the standard describes it as a way to give a simple annotation in a language-independent manner.[^s1] Instead of storing a typographic sign such as "±", which older character sets could not represent reliably, a PGN file stores `$14`, and the reading program decides how to show it, whether as a symbol, an English phrase or a phrase in another language.[^s1][^s2] For a club player, NAGs are what sit behind the exclamation marks and plus-minus signs in a downloaded annotated game.

## Where the idea comes from

Language-independent annotation predates PGN. The first issue of *Chess Informant* appeared in 1966, and the series popularised a system of signs that lets readers anywhere follow annotations without sharing a language; its legend is printed in ten languages at the start of each volume.[^s5] A 2017 proposal to the Unicode Technical Committee describes these signs as a way to publish expert annotation of top games independently of language, and lists existing characters for ideas such as "with attack", "with initiative", "with counterplay", "zugzwang", "with the idea" and "only move".[^s3] PGN's numbered glyphs are a machine-readable counterpart of that vocabulary: database programs such as ChessBase offer the same family of signs, from "good move" and "blunder" to "zugzwang", "counterplay" and time trouble, as language-independent commentary symbols.[^s4]

## How the numbers are organised

The 1994 standard divides the range into blocks.[^s1]

- **$0** is a null annotation, a placeholder for programmers that should probably not appear in exported data.[^s1]
- **$1–$9 judge the move just played**: $1 good move ("!"), $2 poor move ("?"), $3 very good move ("!!"), $4 very poor move ("??"), $5 speculative move ("!?"), $6 questionable move ("?!"), $7 forced move, $8 singular move with no reasonable alternative, and $9 worst move.[^s1]
- **$10–$135 describe the position.** $10 is drawish, $11 and $12 are equal quiet and equal active positions, $13 is unclear, and $14–$21 grade White's or Black's advantage from slight through moderate and decisive to crushing. Paired values follow: $22/$23 White or Black in zugzwang, $36–$39 initiative and lasting initiative, $40/$41 attack, $42–$47 insufficient, sufficient or more than adequate compensation for a material deficit, and $130–$135 slight, moderate or decisive counterplay.[^s1]
- **$136–$139 describe time pressure**, moderate or severe, for White or Black.[^s1]
- All other values were **reserved for future definition**.[^s1]

Most position glyphs therefore come in pairs, the even number for White and the odd number for Black, and the move-quality and position blocks never overlap.[^s1]

## Import, export and extensions

When a human types a game, PGN's import format accepts exactly six traditional suffixes, "!", "?", "!!", "!?", "?!" and "??", with at most one per move, attached to the end of the move. On export these are converted to glyphs, so the standard's example `Qxa8?` is written `Qxa8 $2`.[^s1] A glyph therefore follows the move as a separate token rather than being part of the move text.

The reserved range has been filled unofficially. Scid vs. PC lists $140–$154 as proposed values drawn from *Chess Informant*, including "with the idea", "aimed against", "better move", "novelty" and bishop-pair notes, a further block of suggested pawn-structure values from $190, and program-specific values such as $201 for a diagram.[^s2] The same documentation concedes that writing annotations as plain-text strings, as some programs do, departs from the PGN standard.[^s2]

## Example and pitfalls

A short annotated fragment in export format looks like this; the glyphs are shown to illustrate syntax, not as an assessment of the opening; the moves follow the opening of the standard's own sample game:[^s1]

```pgn
[Event "?"]
[Site "?"]
[Date "????.??.??"]
[Round "?"]
[White "?"]
[Black "?"]
[Result "*"]

1. e4 e5 2. Nf3 Nc6 3. Bb5 $1 a6 4. Ba4 Nf6 5. O-O Be7 $10 *
```

Three practical traps follow from the standard. First, the table itself was labelled preliminary, and it contains slips: values 84–87 are listed twice with different meanings while 94–97 are missing, so software can disagree about those numbers.[^s1] Second, values above 139 are not standard, so a "novelty" or "diagram" glyph written by one program may display as a bare number, or vanish, in another.[^s1][^s2] Third, glyphs carry no reasoning: a `$14` says White is slightly better, but only a brace comment or a variation explains why, which is what makes an annotation useful for study.[^s1]

## Connections

NAGs are **part of** **Portable Game Notation**, their broader node, and were set down in the standard coordinated by **Steven J. Edwards**.[^s1] Their vocabulary was **influenced by** the sign system of **Chess Informant**.[^s3][^s5] They encode the evaluation layer of **chess notation**, and several glyphs name strategic ideas with their own nodes, such as **zugzwang** ($22/$23) and the **initiative** ($36–$39).[^s1] For players, they are the storage format behind **annotating your games** in database software.[^s4]

## Sources

[^s1]: Steven J. Edwards (coordinator), "Standard: Portable Game Notation Specification and Implementation Guide", revised 12 March 1994, sections 8.2.3.8, 8.2.4 and 10. https://opensource.apple.com/source/Chess/Chess-105.0.14/Documentation/PGN-Standard.txt.auto.html (accessed 2026-12-10)
[^s2]: Scid vs. PC documentation, "Numeric Annotation Glyphs (NAGs)". https://scidvspc.sourceforge.net/doc/NAGs.htm (accessed 2026-12-10)
[^s3]: Michael Everson and Garth Wallace, "Proposal to encode symbols for chess notation", ISO/IEC JTC1/SC2/WG2 N4783R2, 26 January 2017. https://www.unicode.org/L2/L2017/17033r2-n4783r2-chess-notation.pdf (accessed 2026-12-10)
[^s4]: ChessBase, "Commentary symbols", ChessBase 17 help. https://help.chessbase.com/cbase/17/eng/commentary_symbols.htm (accessed 2026-12-10)
[^s5]: Diana Mihajlova, "The universal chess language of the Informant, part 3", ChessBase News, 12 March 2021. https://en.chessbase.com/post/the-universal-chess-language-of-the-informant-part-3 (accessed 2026-12-10)
