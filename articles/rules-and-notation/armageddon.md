---
id: kt:armageddon
type: TimeControl
title: Armageddon
aliases: [Armageddon game, Armageddon chess, Armageddon tie-break, Armageddon tiebreak, Armageddon playoff, Sudden-death game with draw odds]
domain: rules-and-notation
summary: >-
  A single decisive game used to break a tie, in which White receives more clock time but must win,
  while Black, with less time, is awarded the victory if the game is drawn; organisers set the exact
  times, increments and colour allocation (by choice, lots or time bidding) in their regulations.
status: current
volatile: true
verified: 2026-11-30
broader: [kt:tie-break, kt:blitz-chess]
related: [kt:norway-chess, kt:fide-world-cup, kt:chess-clock, kt:draw, kt:rapid-chess, kt:us-chess-championship]
relations:
  - {predicate: alternativeTo, object: kt:play-off}
  - {predicate: exemplifiedBy, object: kt:norway-chess}
  - {predicate: governedBy, object: kt:fide-laws-of-chess}
sources:
  - id: s1
    title: "Reglement 2026: Regulations of the International Chess Tournament, Norway Chess & Norway Chess Women's Tournament (Oslo, 25 May – 5 June 2026)"
    publisher: Norway Chess
    url: https://norwaychess.no/reglement-2026/
    type: official-project
    accessed: 2026-11-30
  - id: s2
    title: "Regulations for the FIDE World Cup 2025 (Goa, 30 October – 27 November 2025)"
    publisher: FIDE Handbook
    url: https://handbook.fide.com/files/handbook/WorldCup2025Regulations.pdf
    type: governing-body
    accessed: 2026-11-30
  - id: s3
    title: "Total Chess World Championship Tour Regulations"
    publisher: Norway Chess and FIDE
    url: https://norwaychess.no/regulations
    type: official-project
    accessed: 2026-11-30
  - id: s4
    title: "AI-powered mechanisms as judges: Breaking ties in chess (Nejat Anbarci and Mehmet S. Ismail, PLOS ONE 19(11): e0305905, 2024)"
    publisher: Durham University Research Repository
    url: https://durham-repository.worktribe.com/OutputFile/3083631
    type: peer-reviewed
    accessed: 2026-11-30
  - id: s5
    title: "Researchers offer biblical solution to ties in chess"
    publisher: King's College London
    url: https://www.kcl.ac.uk/news/researchers-offer-biblical-solution-to-ties-in-chess
    type: academic
    accessed: 2026-11-30
  - id: s6
    title: "Carry on up the Armageddon (John Saunders, 7 September 2008)"
    publisher: ChessBase
    url: https://en.chessbase.com/post/carry-on-up-the-armageddon
    type: publication
    accessed: 2026-11-30
  - id: s7
    title: "FIDE Introduces Armageddon Rule, Changes World Blitz Championship Format Again (Tarjei J. Svensen)"
    publisher: Chess.com
    url: https://www.chess.com/news/view/fide-makes-another-format-change-for-world-blitz-championship?page=3
    type: publication
    accessed: 2026-11-30
created: 2026-11-30
---

# Armageddon

An Armageddon game is a one-game tie-break designed so that it cannot end without a winner. White is given more time on the clock, but a draw counts as a win for Black, so White has to win outright while Black only needs to avoid losing.[^s6][^s4] Classic settings are lopsided blitz controls such as five minutes against four or six against five, with no increment.[^s6][^s4] The FIDE Laws of Chess contain no Armageddon article: each event's regulations define the time allocation, increment and method of choosing colours, and the game is otherwise played under the ordinary blitz or rapid rules.[^s2][^s1]

## Why it exists

Tie-breaks by calculation (Buchholz, direct encounter and so on) can rank players but cannot settle a two-player match, and repeated rapid or blitz games can stay level. Armageddon is the guaranteed last step. A King's College London release dates its spread to the 1990s, recalling that a 1983 Candidates tie had once been decided by a roulette wheel.[^s5] By 2008 it was written into the Anand–Kramnik world title match regulations as a 6-versus-5-minute decider, and the same year it decided the US Women's Championship, which Anna Zatonskih won over Irina Krush at the last moment on the clock.[^s6]

## How organisers set it up

Regulations differ in three main choices, as current examples show.

- **Time and increment.** Norway Chess 2026 gave White 10 minutes and Black 7, with a 1-second increment only from move 41.[^s1] The FIDE World Cup 2025 used a final sudden-death game in which White had 4 minutes plus 2 seconds per move from move one and Black received the amount of time won in bidding, also with the 2-second increment.[^s2]
- **Colours.** At Norway Chess the player who had White in the drawn classical game also takes White in the Armageddon.[^s1] The World Cup instead had each player bid how little time they would accept as Black, capped at 4 minutes; the lower bid took Black, and equal bids were resolved by lot.[^s2] The jointly approved FIDE and Norway Chess Total Chess tour regulations let the player with more points over the match choose colour, with bidding only if points are equal.[^s3]
- **Draw consequence.** In every case a drawn game sends Black through.[^s1][^s2][^s3]

Norway Chess is the best-known event to use Armageddon game by game rather than only at the end of a tournament.[^s4] Under its 2026 rules a classical win scored 3 points and a loss 0; after a drawn classical game, the Armageddon winner took 1½ points and the loser 1, and the usual ban on early draw agreements did not apply to the Armageddon itself.[^s1]

**Worked example.** Two players draw their classical game in Oslo. The player who had White sits down within 20 minutes with 10 minutes against 7. If the Armageddon is also drawn, Black wins it, so the final split is 1½ to Black and 1 to White.[^s1]

FIDE has extended the device to its own titles: after the 2024 World Blitz final ended with a shared title, it announced that a tied 2025 final would be settled by a single Armageddon game.[^s7]

## Fairness and alternatives

The format is often criticised for treating the two players unequally: the time and draw-odds trade-off may not be balanced for a given pair of players or position type.[^s4] Bidding is meant to let the players themselves price draw odds, but critics have called it a guessing game.[^s5] Researchers have proposed alternatives, including an engine-based tie-break that ranks players by how closely their moves matched Stockfish's choices, by Nejat Anbarci and Mehmet Ismail, and a divide-and-choose split of a shared 30-minute budget, by Ismail and Steven Brams.[^s4][^s5]

## Practical pitfalls

- **Clock handling decides games.** Armageddon is played at blitz speed, so flag falls and illegal moves under time pressure are common. In the 2022 US Women's Championship Armageddon, Krush made an illegal move in time trouble and lost the game to Jennifer Yu.[^s4]
- **Insufficient material matters for Black.** At the 2008 Women's World Championship a game between Monika Socko and Sabina Foisor reached knights against knights when Socko's flag fell; the arbiter first ruled a draw, but the appeals committee gave Socko the win because a mate was still possible.[^s6] Under blitz rules a flag fall loses unless the opponent cannot mate by any legal sequence, so bare material counts for less than the clock.[^s6]
- **Play for the result you need.** Because a draw is a loss for White, White has to keep winning chances alive, whereas Black can steer for safe, simplified positions despite having less time; with no increment before move 41 at Norway Chess, both sides must budget their clock from the first move.[^s1][^s4]

## Connections

Armageddon is the final stage of many a **tie-break** and an **alternative to** an open-ended **play-off** of further games; it is played at **blitz chess** or **rapid chess** speed on a **chess clock** and remains **governed by** the **FIDE Laws of Chess** apart from the event's own clauses.[^s2][^s1] It is **exemplified by** **Norway Chess**, which applies it to every drawn classical game, and it closes the knockout matches of the **FIDE World Cup**.[^s1][^s2] Its reversal of the meaning of a **draw** links it to the **US Chess Championship** and other national titles decided this way.[^s6][^s4]

## Sources

[^s1]: Norway Chess, "Reglement 2026: Regulations of the International Chess Tournament, Norway Chess & Norway Chess Women's Tournament". https://norwaychess.no/reglement-2026/ (accessed 2026-11-30)
[^s2]: FIDE Handbook, "Regulations for the FIDE World Cup 2025". https://handbook.fide.com/files/handbook/WorldCup2025Regulations.pdf (accessed 2026-11-30)
[^s3]: Norway Chess and FIDE, "Total Chess World Championship Tour Regulations". https://norwaychess.no/regulations (accessed 2026-11-30)
[^s4]: Nejat Anbarci and Mehmet S. Ismail, "AI-powered mechanisms as judges: Breaking ties in chess", PLOS ONE 19(11): e0305905 (2024). https://durham-repository.worktribe.com/OutputFile/3083631 (accessed 2026-11-30)
[^s5]: King's College London, "Researchers offer biblical solution to ties in chess" (15 September 2026). https://www.kcl.ac.uk/news/researchers-offer-biblical-solution-to-ties-in-chess (accessed 2026-11-30)
[^s6]: John Saunders, "Carry on up the Armageddon", ChessBase (7 September 2008). https://en.chessbase.com/post/carry-on-up-the-armageddon (accessed 2026-11-30)
[^s7]: Tarjei J. Svensen, "FIDE Introduces Armageddon Rule, Changes World Blitz Championship Format Again", Chess.com (May 2025). https://www.chess.com/news/view/fide-makes-another-format-change-for-world-blitz-championship?page=3 (accessed 2026-11-30)
