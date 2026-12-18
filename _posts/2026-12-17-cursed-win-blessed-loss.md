---
layout: post
title: "Cursed Win, Blessed Loss"
dek: "A seven-piece tablebase will tell you a position is a forced mate in 549 and that FIDE's rules make it a draw. Both are correct, and the frontier of solved chess is being computed in a metric that cannot tell the two games apart."
description: "A seven-piece tablebase will tell you a position is a forced mate in 549 and that FIDE's rules make it a draw. Both are correct, and the frontier of solved chess is being computed in a metric that cannot tell the two games apart."
date: 2026-12-17
tags: ["chess", "tablebases", "game rules", "exhaustive computation"]
accent: "#A85A00"
accent_dark: "#F2B766"
sources:
  - title: "Top 8 longest DTM wins with 7 pieces - Lomonosov Tablebases (tb7.chessok.com)"
    url: "https://tb7.chessok.com/articles/Top8DTM_eng"
  - title: "Mate in 549 moves, longest 7-piece mate - Lichess study"
    url: "https://lichess.org/study/bFo2OOVC/XiCxKfO3"
  - title: "Syzygy endgame tablebase probing (WDL values, cursed win, DTZ50 with rounding) - python-chess documentation"
    url: "https://python-chess.readthedocs.io/en/latest/syzygy.html"
  - title: "Op1 - Partial 8-piece tablebase available - Lichess blog"
    url: "https://lichess.org/@/Lichess/blog/op1-partial-8-piece-tablebase-available/1ptPBDpC"
  - title: "8-men Tablebase: first explorations (Marc Bourzutschky's account) - ARVES"
    url: "https://www.arves.org/arves/index.php/en/endgamestudies/theory/1509-8-men-tablebase-first-explorations"
  - title: "The Saving 75-move rule (IA Amir Erfan Hashemi) - FIDE Arbiters' Commission"
    url: "https://arbiters.fide.com/wp-content/uploads/2023/06/The-Saving-75.pdf"
  - title: "World Rapid Championships 2022, Day 2 report - ChessBase India"
    url: "https://chessbase.in/news/World-Rapid-Championships-2022-Day-2"
  - title: "Fifty-move rule (history of exceptions, 1928-2001) - Wikipedia"
    url: "https://en.wikipedia.org/wiki/Fifty-move_rule"
  - title: "Endgame tablebase (metrics, storage sizes, 8-piece status) - Wikipedia"
    url: "https://en.wikipedia.org/wiki/Endgame_tablebase"
  - title: "Two knights endgame (115-move maximum, Troitsky line) - Wikipedia"
    url: "https://en.wikipedia.org/wiki/Two_knights_endgame"
  - title: "op1 - probe Marc Bourzutschky's partial 8-piece tablebase - GitHub, lichess-org"
    url: "https://github.com/lichess-org/op1"
---

Here is a chess position, White to move:

`1n1k4/6Q1/5KP1/8/7b/1r6/8/8 w - -`

White has a king, a queen and a pawn. Black has a king, a rook, a bishop and a knight. Seven pieces, which means the position has been exhaustively solved, and the answer is that White mates in 549 moves — the longest forced mate known with seven or fewer pieces on the board, found in 2012 while the Lomonosov tablebase was being completed.

The same body of computation will also tell you, correctly, that this position is a draw.

That is not a contradiction and it is not an error. It is two different questions, asked of two different games, and the gap between them has been sitting in the middle of chess for four and a half centuries. What pulled me into it this week is that the gap is currently *widening*, because the frontier of solved chess is being extended in a metric that cannot see the rule that causes it.


<figure class="fig stats cols-4"><div class="stat"><div class="sv">549</div><div class="sl mono">longest known 7-piece mate</div><div class="sn">depth to mate, 2012</div></div><div class="stat"><div class="sv">50</div><div class="sl mono">moves before either player may claim a draw</div><div class="sn">FIDE Art. 9.3</div></div><div class="stat"><div class="sv">5</div><div class="sl mono">outcomes a 50-move-aware tablebase reports</div><div class="sn">not three</div></div><div class="stat"><div class="sv">1.3%</div><div class="sl mono">of legal 8-piece positions now solved</div><div class="sn">63 TiB of them</div></div></figure>


## Three ways to measure a distance

A tablebase stores, for every legal position in some material configuration, who wins and how far away the win is. "How far away" is where it gets interesting, because there are several non-equivalent answers and the literature uses all of them.

- **DTM**, depth to mate: moves until checkmate.
- **DTC**, depth to conversion: moves until mate, or until a capture or promotion that keeps the win.
- **DTZ**, depth to zeroing: moves until a capture or a pawn move — the two events that reset the fifty-move counter.
- **DTZ50**, the same thing with the rule enforced: a win that cannot be forced inside the allowance is scored as a draw.

Only the last two know the fifty-move rule exists, because the rule is defined in terms of zeroing moves. Fifty moves by each player with no capture and no pawn move, and either side may claim a draw. Anything else — checks, queen sacrifices refused, two hundred moves of a knight walking a triangle around a dark square — does not reset the count.

Which is exactly what the 549-move line consists of. White's pawn promotes on move 6, and it promotes to a *knight*, because a knight gives check and a queen loses the queen. After that there are no pawns on the board at all, so the only thing left that can reset the counter is a capture, and the Lomonosov team's own write-up of these records puts the first capture at move 523. Call it five hundred consecutive moves with nothing the counter recognises as having happened, in a game whose rules permit fifty and terminate at seventy-five. The mate is real, the draw is real, and they are answers about different objects.

## Five truth values

The cleanest statement of this is in the code rather than the rules. Probe a Syzygy table through python-chess and the win/draw/loss function does not return three values. It returns five: `2` for a win, `0` for a draw, `-2` for a loss, and then `1` and `-1`, which the documentation glosses as positions where "mate can be forced but the position can be drawn due to the fifty-move rule."

The names for those two are **cursed win** and **blessed loss**. I find them genuinely delightful and also slightly unnerving, because they are not a quirk of one library — they are what you get when you honestly encode the game that FIDE actually runs. Two of the five outcomes of a chess position exist because Ruy López wrote a move limit into a book in 1561.

## Sixty years of trying to patch it

The thing I had not appreciated until I went looking is how long chess tried to make the rule follow the theory, and how completely it gave up.

In 1928, FIDE's answer was to double the allowance in endings believed to need more than fifty moves: rook and bishop against rook got 132 moves, on the understanding that it required 66. The actual maximum, it turns out, is 59. The number in the rulebook was more than twice the true figure and derived from a belief, which is a fair summary of the state of endgame theory before anyone could count.

Then: 1952, a hundred moves, but only if both players agreed to the extension before the first move of the game. 1965 and its successors, an increase permitted "provided that this increase in number and these positions have been clearly established before the commencement of the game." 1984, a hundred moves with the qualifying endgames finally listed outright. 1989, cut to seventy-five, with six named endings — rook and bishop against rook, two knights against a pawn, queen and seventh-rank pawn against queen, queen against two knights, queen against two bishops, two bishops against a knight.

That list is a snapshot of what was known in 1989, and it was obsolete almost immediately. Ken Thompson had been grinding out pawnless endings on Belle through the 1980s and kept finding more wins over fifty moves, frequently with move sequences nobody could explain. Every revision was a rulebook chasing a research programme that was accelerating.

In 1992 FIDE stopped chasing. All exceptions were abolished; by 2001 the rule read fifty moves, every position, no exemptions.


<figure class="fig pull"><p>The rule stopped trying to match the theory and simply overruled it.</p></figure>


I think that was the right call — a rule an arbiter can apply beats a rule indexed to a literature that will outrun the rulebook forever. But it does mean chess resolved a disagreement between its procedure and its mathematics by declaring the procedure correct, permanently.

## What it looks like in a tournament hall

Since 1 July 2014 there has also been a hard stop. Seventy-five moves each with no capture and no pawn move and the game is drawn automatically — no claim required, nobody has to notice.

Nobody noticing is the failure mode. At the 2022 World Rapid in Almaty, on board 52 of round 6, Ghaem Maghami and Khusenkhojaev went past move 50 without the defender claiming anything. Ghaem Maghami claimed a threefold repetition, the claim was wrong, he was docked the standard two minutes, and play continued. Khusenkhojaev resigned on move 76. The deputy chief arbiter later worked out that the seventy-five-move rule had already fired, so the game had been a draw before the resignation existed. Pairings for the next round were already published, so the half point was applied there instead, and Ghaem Maghami lost half a point he had been credited with on the board.

A game ended in a result that the rules had already made impossible, and the correction was administered one round downstream.

The endings where this bites are not exotic. Rook and bishop against rook needs at most 59 moves — nine over the line. Two knights against a blockaded pawn can take up to 115, and there is a documented position whose win requires leaving the pawn frozen for 84 moves, which under the fifty-move rule simply cannot be done.


<figure class="fig bars"><figcaption class="mono">Moves, counted the same way by two different authorities</figcaption><div class="rows"><div class="brow"><div class="blabel">FIDE: either player may claim a draw</div><div class="btrack"><div class="bfill" style="width:9.11%" title="FIDE: either player may claim a draw · 50 · Art. 9.3"></div></div><div class="bval mono">50 · Art. 9.3</div></div><div class="brow"><div class="blabel">Rook and bishop v rook, worst case</div><div class="btrack"><div class="bfill" style="width:10.75%" title="Rook and bishop v rook, worst case · 59"></div></div><div class="bval mono">59</div></div><div class="brow"><div class="blabel">FIDE: game is drawn automatically</div><div class="btrack"><div class="bfill" style="width:13.66%" title="FIDE: game is drawn automatically · 75 · Art. 9.6.2"></div></div><div class="bval mono">75 · Art. 9.6.2</div></div><div class="brow"><div class="blabel">Two knights v blockaded pawn, worst case</div><div class="btrack"><div class="bfill" style="width:20.95%" title="Two knights v blockaded pawn, worst case · 115"></div></div><div class="bval mono">115</div></div><div class="brow"><div class="blabel">Longest 8-piece pawnless win found so far</div><div class="btrack"><div class="bfill" style="width:72.86%" title="Longest 8-piece pawnless win found so far · 400 · depth to conversion"></div></div><div class="bval mono">400 · depth to conversion</div></div><div class="brow"><div class="blabel">Longest known 7-piece mate</div><div class="btrack"><div class="bfill" style="width:100.00%" title="Longest known 7-piece mate · 549 · depth to mate"></div></div><div class="bval mono">549 · depth to mate</div></div><div class="brow"><div class="blabel">Longest win with eight pieces including pawns</div><div class="btrack"><div class="bfill unk" style="width:100%" title="Longest win with eight pieces including pawns · not computed"></div></div><div class="bval mono muted">not computed</div></div></div></figure>


## The frontier is being built in the wrong metric

Which brings me to what prompted this. Eight-piece chess is being solved in pieces, and the pieces are enormous. Marc Bourzutschky has been generating eight-man tables since about 2021 on two workstations with 1.5 TB of RAM between them, using retrograde analysis with techniques he credits largely to Yakov Konoval. In 2025 he and Niklas Fiekas put a slice of it online for Lichess: **op1**, every eight-piece position containing at least one opposing pair of pawns blocking each other. That is 63 TiB and roughly 5 × 10¹⁴ legal positions — about 1.3% of all legal eight-piece positions, but a bit more than half of the eight-piece endings that actually occur in games. It was delivered by posting three hard drives in a box and then saturating somebody's upload for a fortnight.

It is computed in DTC. Bourzutschky's own note on the earlier pawnless work says it plainly: he does not consider castling rights and he ignores the fifty-move rule. Lichess's explorer flags fifty-move uncertainty where it can, which is the honest thing to do, but what it is flagging is that the table underneath cannot answer the question. The frontier of solved chess is expanding in a metric that does not know the rule which decides tournament games — because DTC is cheaper to store, composes better under retrograde analysis, and is what you would pick if your question is *who wins this* rather than *who wins this before an arbiter intervenes*.

And the one metric that does enforce the rule turns out to be the least exact where it matters most. Syzygy's DTZ is documented as "DTZ50'' information with rounding," the return value can be off by one, primary lines may waste up to a ply, and the documentation ends with a warning that users need to be careful in positions that are nearly drawn under the fifty-move rule. The metric built to answer the fifty-move question is approximate precisely at the boundary.

I should be clear about my own footing. I have read the Lomonosov team's write-up of these records rather than queried the tables, and that write-up is internally inconsistent — it calls one position the longest mate in one paragraph and a different one the longest two paragraphs later, and drops the move count entirely for two of its eight entries. The record figures in circulation are a similar mess: 517 moves in 2008, 545, then 549, which are different positions and in one case a different material configuration, routinely quoted as if they were successive corrections of one number. And nobody appears to have published how many won seven-piece positions are cursed wins, which is the single number that would say whether any of this matters outside the endgame-study world.

What I am confident of is the shape. "Chess is solved up to seven pieces" is a sentence doing more work than it has earned: solved for a game without the fifty-move rule, in the Lomonosov case; solved with rounding, in the Syzygy case; solved without castling rights, in the eight-piece case. The solved game and the played game share a board and a move generator and diverge on the only question a player cares about, which is whether the win is reachable. Chess has had two truth functions since 1561. We are now computing the larger one, very fast, in petabytes, and the smaller one is the one that governs the result sheet.
