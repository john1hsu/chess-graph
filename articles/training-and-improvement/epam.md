---
id: kt:epam
type: CognitiveConcept
title: EPAM
aliases: [Elementary Perceiver and Memorizer, Elementary Perceiver and Memoriser, Elementary Perceiving and Memorizing Machine, EPAM model, EPAM theory, EPAM discrimination net]
domain: training-and-improvement
summary: >-
  A computer model of human perception, learning and memory, built by Edward Feigenbaum with
  Herbert Simon from the late 1950s, that stores knowledge in a discrimination net; through
  Simon and Gilmartin's MAPP program it became the first running simulation of chess memory and
  the ancestor of CHREST.
status: historical
volatile: false
verified: 2026-12-06
broader: [kt:cognitive-psychology-of-chess, kt:chess-expertise]
related: [kt:chunking-theory, kt:chrest, kt:template-theory, kt:long-term-working-memory, kt:william-chase]
relations:
  - {predicate: developedBy, object: kt:edward-feigenbaum}
  - {predicate: developedBy, object: kt:herbert-simon}
  - {predicate: influencedBy, object: kt:allen-newell}
  - {predicate: enables, object: kt:chunking-theory}
  - {predicate: leadsTo, object: kt:chrest}
sources:
  - id: s1
    title: "A computer model of chess memory (Proceedings of the 15th Annual Meeting of the Cognitive Science Society, 1993, 463-468)"
    publisher: Fernand Gobet, Brunel University Research Archive
    url: https://bura.brunel.ac.uk/bitstream/2438/2129/1/cogsci-1993.pdf
    type: peer-reviewed
    accessed: 2026-12-06
  - id: s2
    title: "Memory for the Meaningless: How Chunks Help (Proceedings of the 20th Meeting of the Cognitive Science Society, 1998, 398-403)"
    publisher: Fernand Gobet, via CORE
    url: https://core.ac.uk/download/334683.pdf
    type: peer-reviewed
    accessed: 2026-12-06
  - id: s3
    title: "Generalization of an Elementary Perceiving and Memorizing Machine (RAND Paper P-2555, 1962)"
    publisher: Edward A. Feigenbaum and Herbert A. Simon, RAND Corporation
    url: https://www.rand.org/pubs/papers/P2555.html
    type: academic
    accessed: 2026-12-06
  - id: s4
    title: "A Simulation of Memory for Chess Positions (working paper, 1972)"
    publisher: Herbert Simon and Kevin Gilmartin, Edward A. Feigenbaum papers, Stanford University Libraries Special Collections
    url: https://purl.stanford.edu/qh968xx1510
    type: archive
    accessed: 2026-12-06
  - id: s5
    title: "Edward Feigenbaum Programs One of the First Computer Models of How People Learn"
    publisher: Jeremy Norman, HistoryofInformation.com
    url: https://www.historyofinformation.com/detail.php?id=3869
    type: publication
    accessed: 2026-12-06
  - id: s6
    title: "EPAM"
    publisher: Chess Programming Wiki
    url: https://www.chessprogramming.org/EPAM
    type: community
    accessed: 2026-12-06
created: 2026-12-06
---

# EPAM

EPAM, the Elementary Perceiver and Memorizer, is one of the oldest computer models of human learning. Edward Feigenbaum built it for his 1960 doctoral thesis at the Carnegie Institute of Technology, supervised by Herbert Simon; an early version appeared as a RAND report in October 1959.[^s5] The idea grew out of Simon and Allen Newell's 1950s work on simulating thought, and the first program was written in the list-processing language IPL-V.[^s6] EPAM began as a theory of verbal rote learning, but its later uses in chess memory make it the starting point of the computational study of chess skill.[^s2][^s6]

## How the discrimination net works

EPAM stores what it knows in long-term memory as a **discrimination net**: a tree whose inner nodes hold tests on features of a stimulus and whose end nodes hold stored "images" of things already learned.[^s6] To recognise something, the program sorts it down the tree, test by test, until it reaches an image.[^s1] Two learning steps grow the net. **Discrimination** adds a new test and node when the object turns out to differ from the image it was sorted to; **familiarisation** adds missing detail to an image that the object matches.[^s1][^s2] Nodes are never erased and sorting never backtracks, and the net grows only as large as needed to tell apart the stimuli it has met.[^s1][^s6]

The 1962 version, EPAM III, generalised the program so that a stimulus could be any complex object built of sub-objects, and let earlier learning feed later learning through associations.[^s3] Because each learning step takes a fixed time, EPAM makes timing predictions: in the tradition its successors inherited, creating a new chunk costs about eight seconds, familiarisation is faster than that, and one test in the net costs about 10 milliseconds.[^s2]

## From verbal learning to chess

EPAM was first applied to verbal learning, then to chess memory, and later to letter perception and the memory of trained digit-span experts, the last in the EPAM IV model of 1995.[^s2] The chess step was MAPP, the Memory-aided Pattern Perceiver of Simon and Kevin Gilmartin, which used an EPAM net to simulate William Chase's task of reconstructing a briefly shown position.[^s6] A 1972 working paper on this program survives in Feigenbaum's archive, catalogued as notable for using EPAM as a chess pattern recogniser.[^s4]

MAPP modelled good amateur (Class A) players: it recognised chunks of pieces through a binary discrimination net and kept pointers to them in a short-term memory of fixed size.[^s1] It reproduced the far better recall of game positions than random ones, and the kinds of piece groups players tend to recognise.[^s1] The Chess Programming Wiki reports that it rebuilt positions with 73% accuracy.[^s6] Simon and Gilmartin also estimated that about 50,000 chunks are needed for expertise, a figure later models took as their learning target.[^s1]

## Limits and successors

MAPP's simple design soon met contrary data. Strong players recalled more chunks than a seven-item short-term memory allows, and studies by Charness and by Frey and Adesman in 1976 found that interfering tasks barely disturbed memory for positions, which a static short-term store cannot explain.[^s1] Fernand Gobet's CHREST answered these points by keeping EPAM's core assumptions while adding an n-ary net, a dynamic short-term memory, a retrieval structure and, later, templates.[^s1][^s2]

A concrete example shows what the EPAM tradition explains. In a review of 13 studies, masters kept a small edge in recalling random positions in 12 of them; a CHREST net of 100,000 chunks recalled 20.3% of such positions against 10.5% for a 1,000-chunk net, close to the human 23.7% for masters and 11.7% for Class A players.[^s2] A bigger store of patterns finds more chance chunks even in nonsense positions.[^s2]

For a club player the lesson is the model's central claim: recognition rests on a slowly built store of patterns, each costing seconds of attention to learn, so studying many real positions is what enlarges it.[^s2]

## Connections

EPAM belongs to the cognitive psychology of chess and the study of chess expertise.[^s2] It was developed by Edward Feigenbaum with Herbert Simon, building on Simon and Newell's early simulation work.[^s5][^s6] Through MAPP it gave chunking theory a working mechanism, and it leads directly to CHREST, which expanded MAPP, and from there to template theory.[^s1][^s2] It is related to William Chase, whose board-reconstruction experiments MAPP simulated,[^s6] and stands in contrast to long-term working memory theory, which Gobet found overestimates recall of random positions.[^s2]

## Sources

[^s1]: Gobet, F. (1993), "A computer model of chess memory", Proceedings of the 15th Annual Meeting of the Cognitive Science Society, 463-468. https://bura.brunel.ac.uk/bitstream/2438/2129/1/cogsci-1993.pdf (accessed 2026-12-06)
[^s2]: Gobet, F. (1998), "Memory for the Meaningless: How Chunks Help", Proceedings of the 20th Meeting of the Cognitive Science Society, 398-403. https://core.ac.uk/download/334683.pdf (accessed 2026-12-06)
[^s3]: Feigenbaum, E. A. & Simon, H. A. (1962), "Generalization of an Elementary Perceiving and Memorizing Machine", RAND Paper P-2555. https://www.rand.org/pubs/papers/P2555.html (accessed 2026-12-06)
[^s4]: Simon, H. & Gilmartin, K. (1972), "A Simulation of Memory for Chess Positions", working paper, Edward A. Feigenbaum papers, Stanford University Libraries. https://purl.stanford.edu/qh968xx1510 (accessed 2026-12-06)
[^s5]: Norman, J., "Edward Feigenbaum Programs One of the First Computer Models of How People Learn", HistoryofInformation.com. https://www.historyofinformation.com/detail.php?id=3869 (accessed 2026-12-06)
[^s6]: "EPAM", Chess Programming Wiki. https://www.chessprogramming.org/EPAM (accessed 2026-12-06)
