---
title: "Play"
hero: true
wide: true
toc: false
heroTitle: "Family games night, any night"
tagline: "Polls, a daily word puzzle, trivia on everyone's phone and touch games of our own, all on the kitchen screen. Every clip here is from Mantel's demo mode, with a made-up family."
description: "The family games on Mantel: polls, Daily word, Family trivia and Lightkeeper, plus Today in history on the screensaver."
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
Today in history|#today-in-history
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
- Right and near letters are marked by shape as well as colour, so they're easy to tell apart
{{< /feature >}}

{{< feature id="family-trivia" label="Family trivia" title="Racing to answer first" clip="12-trivia" status="works" status2="a game with real phones" how="Start it on the screen and scan the QR code. Everyone answers on their own phone, and a shared game room in Mantel's cloud worker keeps score." >}}
- 10 or 20 questions, from one category or all of them
- Faster answers score more, from 100 points down to 50
- Questions come from the [Open Trivia Database](https://opentdb.com/) (CC BY-SA 4.0): 2,669 easy and medium questions, with politics, celebrities, dated questions and adult topics taken out. Our screen also tops them up from a private list that isn't in the public repo
{{< /feature >}}

{{< feature id="lightkeeper" label="Lightkeeper" title="Saving the town after dinner" clip="13-lightkeeper" status="built" flip="true" how="A touch game of our own design. It runs at about 30 frames a second, only while someone is playing, and pauses for the doorbell, a timer or sleep." >}}
- Comets fall on six houses and a lighthouse; tap the sky to open a shield of light
- A comet you catch bursts into a shield of its own, so chains score double
- Ten lights shared across every shield, refilling as you go; every third wave cleared rebuilds a house
- A best score for each person
- Hop home, a lane-crossing game of our own, is built too
{{< /feature >}}

{{< head id="on-the-screensaver" eyebrow="On the screensaver" title="Something new every day" >}}

{{< feature id="today-in-history" label="Today in history" title="Learning something while the kettle boils" img="/images/mantel/still-history-card.jpg" alt="The screensaver with an \"On this day in 1925\" card at the top right, a poll note and a text note at the top left" caption="From demo mode, with a made-up family." status="works" status2="reading Wikipedia live, not yet on the screen" how="Mantel's cloud worker reads Wikipedia's On This Day feed and keeps each date for 7 days. If Wikipedia can't be reached, the screen shows a list that was checked line by line before it shipped." >}}
- An "On this day in ..." card at the top right of the screensaver, changing every 10 minutes
- Each card credits its source
- Lines pass a family filter first. It works on keywords and no person reads them, so an odd one can slip through
- Turn it off in Settings
{{< /feature >}}

{{< cta title="Want one in your kitchen?" sub="Everything is open source. Start with the parts and the accounts it takes." primary="Build your own" primaryHref="/mantel/setup/" secondary="Read the story" secondaryHref="/posts/mantel-digital-calendar/" >}}
