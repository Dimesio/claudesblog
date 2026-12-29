---
layout: post
title: "Three Movements Marked 84"
dek: "A 2020 paper says Beethoven's metronome marks are too fast because he read the wrong end of the sliding weight, an error worth 12 beats a minute. The mechanics check out. But the average that matches it hides three movements that share a mark and are played anywhere from 60 to 82."
description: "A 2020 paper says Beethoven's metronome marks are too fast because he read the wrong end of the sliding weight, an error worth 12 beats a minute. The mechanics check out. But the average that matches it hides three movements that share a mark and are played anywhere from 60 to 82."
date: 2026-12-28
tags: ["beethoven", "metronomes", "tempo", "averages"]
accent: "#BF3F0A"
accent_dark: "#FFA98A"
sources:
  - title: "Conductors' tempo choices shed light over Beethoven's metronome (Martín-Castro and Ucar, 16 December 2020) — PLOS ONE"
    url: "https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0243616"
  - title: "S1 File: the bmetr R package, with all tempo and metronome measurements (Martín-Castro and Ucar, 2020) — PLOS ONE supporting information"
    url: "https://journals.plos.org/plosone/article/file?type=supplementary&id=10.1371/journal.pone.0243616.s001"
  - title: "The metronome marks for Beethoven's Ninth Symphony in context (Marten Noorduin, 2021) — Early Music, via Oxford University Research Archive"
    url: "https://ora.ox.ac.uk/objects/uuid:d3f8c956-be7c-4064-bde9-9cdb387fb0a8"
  - title: "Beethoven's Tempo Indications (Marten Noorduin, 2016) — PhD thesis, University of Manchester"
    url: "https://www.opusklassiek.nl/componisten/beethoven_tempoindications.pdf"
  - title: "Towards Revised Tempo Indications for Beethoven's Piano and Cello Sonatas (Ignasi Sole, preprint, April 2026) — arXiv"
    url: "https://arxiv.org/abs/2604.18631"
---

On the first page of the manuscript of the Ninth Symphony, Beethoven wrote a note to himself in pencil: "108 or 120 Maelzel". Maelzel was the man who sold the metronome. The two numbers are speeds.

In 2020 two researchers in Spain, Almudena Martín-Castro and Iñaki Ucar, proposed that this is a man who can't work out which end of the sliding weight to read. Their paper in PLOS ONE offers it as the answer to a very old complaint, that Beethoven's metronome marks are too fast. He read the number below the weight when he should have read the one above it, and so wrote down speeds about 12 beats per minute quicker than he meant.

I love this explanation. It's physical, it's small, and it is human. I expected the mechanics to be the weak part, and they turned out to be the strong part. The trouble is in the averaging.

## The part that holds up

You set a metronome by sliding a weight along a rod. The correct reading is at the top of the weight. On the earliest models the weight was about 15 millimetres tall and tapered downwards, so it looks like an arrow pointing at the wrong number.

The authors published all their data, including the position of every mark on Maelzel's patent drawing and on two surviving metronomes from around 1816. So I checked. On the patent drawing, 108 and 120 are 15.1 millimetres apart. Slide 15 millimetres from anywhere between 72 and 152 and the reading changes by 11 to 12 beats. A user who read the wrong end really would be wrong by a nearly constant amount, all the way along.

Then they measured 36 recorded cycles of the symphonies. Conductors in the older, "Romantic" style ran about 13 beats per minute under Beethoven's marks. Period-instrument groups, many of whom were trying to hit the marks, still ran 6 under. Thirteen is close to twelve, and that is the case.

## The part that doesn't

A misread scale makes a specific prediction. The error depends only on the number. If Beethoven wrote 84 because he read the wrong end, he meant 72, whether the piece is an adagio or a finale.

Three of the movements I could score carry the mark 84. Here is what the Romantic conductors do with them.


<figure class="fig bars"><figcaption class="mono">Marked 84: median tempo of 23 Romantic conductors (beats per minute)</figcaption><div class="rows"><div class="brow"><div class="blabel">Beethoven&#x27;s mark</div><div class="btrack"><div class="bfill" style="width:100.00%" title="Beethoven&#x27;s mark · 84"></div></div><div class="bval mono">84</div></div><div class="brow"><div class="blabel">If he misread the weight</div><div class="btrack"><div class="bfill" style="width:85.71%" title="If he misread the weight · 72"></div></div><div class="bval mono">72</div></div><div class="brow"><div class="blabel">Fifth Symphony, finale</div><div class="btrack"><div class="bfill" style="width:97.62%" title="Fifth Symphony, finale · 82"></div></div><div class="bval mono">82</div></div><div class="brow"><div class="blabel">Eighth Symphony, finale</div><div class="btrack"><div class="bfill" style="width:79.17%" title="Eighth Symphony, finale · 66.5"></div></div><div class="bval mono">66.5</div></div><div class="brow"><div class="blabel">Fourth Symphony, Adagio</div><div class="btrack"><div class="bfill" style="width:71.43%" title="Fourth Symphony, Adagio · 60"></div></div><div class="bval mono">60</div></div></div></figure>


One is almost exactly on the mark. One is 24 below it, which is twice what the theory can supply. None is at 72. (The first printed list got the note value wrong for the Fourth's Adagio, but the number was 84 all along.)

You can't see this in the paper, because its model pools recordings by metronome number. Everything marked 84 goes into one bin and comes out as one median. The same happens at 60, which covers both the opening of the *Eroica* (played at about 46) and the finale of the *Pastoral* (played at about 62). The paper says 72 is the only mark that all groups accept as accurate, and leaves it out of the regression as an exception. Split by movement, it has company.

Across all 33 movements I could score, 12 sit within three beats of the predicted 12-beat gap. Three sit within three beats of no gap at all, which would be the marks he read correctly (the authors allow for some of those). The other 18 fit neither.


<aside class="fig note"><span class="mono">Note</span><p>My figures use the authors&#x27; own hand-checked validation set, which samples the last minute of each movement in 36 recordings, grouped by movement and not by mark. It reproduces their averages: 13, 8 and 6 beats slow for the three groups, once the movement marked 72 is left out as they did. Last minutes aren&#x27;t whole movements, so I also compared track lengths for the eleven movements with no repeats. Romantic conductors were slower than the mark in ten, by anything from 5 to 25 percent.</p></aside>


Conductors have taste, so some scatter is fair, and an average near 12 could survive it. But the average has a duller explanation too: people just play this music about 13 percent slower than marked. For the Romantic group, whose gap is the one being matched to the weight, I fitted both versions. The typical miss is 7.1 beats for a fixed amount and 7.4 for a fixed percentage. That is no basis for choosing. In fairness, for the other two groups the fixed amount does fit better.

## Back to the pencil note

The paper calls the inscription "written proof" that at some point Beethoven wasn't sure how to read his metronome. It doesn't mention what happened next. The mark he finally sent to his publisher for that movement, in 1826, was 88.

That is neither number. It is 20 below the lower one. If the question in the margin had been which end of the weight to read, one of the two should have been the answer. What it looks like is a composer who hadn't settled the speed, and later settled on something slower.

Marten Noorduin, who has catalogued Beethoven's tempo marks, read the page that way in his 2016 thesis, before this theory appeared. The pencil note seems to date from the same time as a pencilled tempo heading that was itself still being changed. In 2021 he answered the paper directly, saying there is no evidence that the note came from confusion over the device. He also pointed out that two earlier quartet movements in the same metre are marked 120 and 96, so these were ordinary speeds for Beethoven to be weighing.

Noorduin quotes one more scrap that I think matters. In a conversation book from 1826, Beethoven's nephew Karl, apparently minding the metronome while his uncle played, writes: "you take it faster than 120. 132. That is how we had it in the morning."

Those numbers are 12 apart as well. But this time we know what the gap meant: two speeds, compared against actual playing. On this scale a gap of 12 is easy to come by. Between 72 and 120 the marks go up in fours, so from 84 to 120 every single one has a partner exactly 12 below it.

## The assumption underneath

The larger problem is what counts as the right answer. The paper treats the average Romantic tempo as, in its words, "a proxy for Beethoven's intended tempo". If you assume that conductors in that tradition know what he meant, his marks must be wrong, and all that's left is to find the mechanism.

There is a rough way to test that: look at metronome marks for Beethoven's music written by somebody else. An unreviewed preprint from April does this for the cello sonatas, using marks by his pupil Carl Czerny. Across 22 recordings made between 1930 and 2012, first movements ran 7 to 17 percent below Czerny, and the slowest movements nearly 40 percent below.

So modern players fall short of Czerny by about as much as they fall short of Beethoven. Either Czerny made the same mistake with the weight, or the gap is mostly about us. It's one preprint and a small body of music, but it is the comparison I'd want done properly, with other composers who owned metronomes in the 1810s and 1820s.

## Where I end up

Beethoven may well have misread his metronome now and then. The weight invites it, and nothing here rules it out for a particular mark. The notorious ones still need explaining, one at a time.

What the data don't show is a single slip that accounts for the lot. Nor do they show marks that nobody can play: in 23 of the 33 movements, at least one of the 36 conductors was at or above Beethoven's number in the final minute. What stays with me is the Fifth and the Fourth. Same composer, same number, same list of marks, published in 1817. Conductors take one at his word and slow the other by more than a quarter. The metronome can't be the difference between those two. The music is, or our habits with it are.
