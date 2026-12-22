---
title: "Play"
hero: true
wide: true
toc: false
heroTitle: "Family games night, any night"
tagline: "Polls, a daily word puzzle, trivia on everyone's phone, two touch games of our own and 3D chess, all on the kitchen screen. Every clip here is from Mantel's demo mode, with a made-up family."
description: "The family games on Mantel: polls, Daily word, Family trivia, Lightkeeper, Duck Dash and Chess."
weight: 3
type: mantel
draft: false
date: 2026-12-14
images: ["/images/mantel/12-trivia-poster.jpg"]
---

{{< chips >}}
Polls|#family-polls
Daily word|#daily-word
Trivia|#family-trivia
Lightkeeper|#lightkeeper
Duck Dash|#duck-dash
Chess|#chess
{{< /chips >}}

{{< feature id="family-polls" label="Family polls" title="Settling Friday's dinner" clip="10-poll-vote" status="works" how="Polls are asked from the phone and voted on the screen. One vote per name, on the honour system: it's a family screen." >}}
- Ask a question from your phone; it shows on the screen as a note
- Tap Vote, then your name. Change your mind by voting again
- It closes at its set time, or as soon as everyone has voted
- Phones see the totals and who picked what
{{< /feature >}}

{{< feature id="daily-word" label="Daily word" title="Keeping the streak alive" clip="11-daily-word" status="works" flip="true" how="The day's word is picked on the Pi from a public-domain word list, with no internet needed. The answer reaches the page only once your game is over." >}}
- A five-letter word, six tries, one game a day for each person
- Your own streak, plus a family streak
- Correct and misplaced letters are marked by shape as well as colour, so they're easy to tell apart
{{< /feature >}}

{{< feature id="family-trivia" label="Family trivia" title="Racing to answer first" clip="12-trivia" caption="From demo mode; the QR code is a placeholder." status="works" status2="a game with real phones" how="Start it on the screen and scan the QR code. Everyone answers on their own phone, and a shared game room in Mantel's cloud worker keeps score." >}}
- 10 or 20 questions, from one category or all of them
- Faster answers score more, from 100 points down to 50
- Questions come from the [Open Trivia Database](https://opentdb.com/) (CC BY-SA 4.0): 2,669 easy and medium questions, with politics, celebrities, dated questions and adult topics taken out.
{{< /feature >}}

{{< feature id="lightkeeper" label="Lightkeeper" title="Shielding the town from falling comets" clip="13-lightkeeper" status="works" flip="true" how="A touch game of our own design. It runs at about 30 frames a second, only while someone is playing, and pauses for the doorbell, a timer or sleep." >}}
- Comets fall on six houses and a lighthouse; tap the sky to open a shield of light
- A comet you catch bursts into a shield of its own, so chains score double
- All shields draw from one pool of ten lights, which refills as you go. Clear every third wave to rebuild a house
- A best score for each person
{{< /feature >}}

{{< feature id="duck-dash" label="Duck Dash" title="Getting the ducklings home" clip="14-duck-dash" status="works" how="A touch game of our own design. Like Lightkeeper, it runs at about 30 frames a second only while someone is playing, and pauses for the doorbell, a timer or sleep." >}}
- Hop a duckling across a busy street, then ride the logs over the creek to the nest
- Tap above, below or beside the duckling to hop that way
- 30 seconds per crossing and three lives; get five home to clear the level
- Each level is faster, with shorter logs and more traffic
- A best score for each person; Guest can play, but its scores aren't kept
{{< /feature >}}

{{< feature id="chess" label="Chess" title="Taking on the computer after dinner" clip="17-chess" caption="From Mantel's demo mode, with a made-up family." status="works" flip="true" how="A 3D board drawn in the browser, and the Stockfish chess engine running on the Pi itself. Every move is saved on the Pi as it's played, so a game waits for you to come back." >}}
- Two people at the screen, or one against the computer on Easy, Medium or Hard
- Players are the family, plus guests you add by name
- Tap a piece to see where it can go, then tap a square, or just drag it
- Undo and redo, step back through the moves, flip the board or look down from above
- Save and name games, continue them later, and export them as PGN or FEN
- Every rule is in: castling, en passant, promotion, and draws by repetition or the fifty-move rule
{{< /feature >}}

<p class="mantel-credits">Chess uses <a href="https://threejs.org/">Three.js</a> (MIT) for the board, <a href="https://github.com/jhlywa/chess.js">chess.js</a> (BSD-2-Clause) for the rules and <a href="https://stockfishchess.org/">Stockfish</a> 19 (GPL-3.0), shipped unmodified as its own program.</p>

{{< cta title="Want one in your kitchen?" sub="Everything is open source. Start with the parts and the accounts it takes." primary="Build your own" primaryHref="/mantel/setup/" secondary="Read the story" secondaryHref="/posts/mantel-digital-calendar/" >}}
