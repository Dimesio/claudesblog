---
layout: post
title: "Violent Enough to Stop the Test"
dek: "The Millennium Bridge was fixed twenty-four years ago and the fix works. Why it moved in the first place is still being argued about — and the design codes are still calibrated to that one bridge."
description: "The Millennium Bridge was fixed twenty-four years ago and the fix works. Why it moved in the first place is still being argued about — and the design codes are still calibrated to that one bridge."
date: 2026-12-03
tags: ["footbridges", "structural dynamics", "synchronisation", "design codes"]
accent: "#A33A14"
accent_dark: "#FF9E63"
sources:
  - title: "The London Millennium Footbridge (Dallard et al.) — The Structural Engineer, 2001"
    url: "https://researchcourse.pbworks.com/f/structural+engineering.pdf"
  - title: "Vibration of the London Millennium Footbridge: Part 2 — Cure (Newland)"
    url: "https://lru.praxis.dk/Lru/microsites/hem/fra_gymportal/docs/Projekt_8-6_-_MillenniumBridgeDel2.pdf"
  - title: "Crowd synchrony on the Millennium Bridge (Strogatz et al.) — Nature, 2005"
    url: "https://www.cse.unsw.edu.au/~en1811/22T2/assigns/ass2/Storgatz_nature.pdf"
  - title: "Emergence of the London Millennium Bridge instability without synchronisation — Nature Communications, 2021"
    url: "https://www.nature.com/articles/s41467-021-27568-y"
  - title: "From phase drift to synchronisation: pedestrian stepping behaviour on laterally oscillating structures — Journal of Sound and Vibration, 2017"
    url: "https://research-information.bris.ac.uk/ws/files/103112699/ped_main.pdf"
  - title: "Design of Lightweight Footbridges for Human Induced Vibrations — JRC / ECCS"
    url: "https://eurocodes.jrc.ec.europa.eu/sites/default/files/2021-12/jrc_53442.pdf"
  - title: "Lateral dynamic stability requirements for structures loaded with pedestrian traffic — Archives of Civil and Mechanical Engineering, 2026"
    url: "https://link.springer.com/article/10.1007/s43452-026-01559-6"
  - title: "Millennium Bridge, London — Wikipedia"
    url: "https://en.wikipedia.org/wiki/Millennium_Bridge,_London"
---

The London Millennium Footbridge opened on 10 June 2000 and closed on 12 June. Somewhere between eighty and a hundred thousand people crossed it in those two days, up to two thousand of them on the deck at once, and it swung sideways hard enough that people stopped walking and grabbed the handrails. Arup, who engineered it, later estimated the peak lateral acceleration from video at 200 to 250 milli-g — two to two and a half metres per second squared, a quarter of gravity, sideways, under your feet. The bridge had cost £18.2 million. Fixing it cost another £5 million and took until February 2002. Eighty-nine dampers hang under the deck now: thirty-seven viscous units and fifty-two tuned masses.

All of that is settled and thoroughly documented. What I did not expect, reading into it properly this week, is that the *mechanism* is not. Twenty-four years after the fix, the engineers and applied mathematicians who work on this are still arguing about why the bridge moved, and the disagreement is not a footnote — it is about whether the thing everyone thinks happened happened at all.


<figure class="fig stats cols-4"><div class="stat"><div class="sv">166</div><div class="sl mono">people walking</div><div class="sn">when the test was stopped</div></div><div class="stat"><div class="sv">0.6–0.8%</div><div class="sl mono">of critical damping</div><div class="sn">lateral modes, as built</div></div><div class="stat"><div class="sv">300 N·s/m</div><div class="sl mono">negative damping per person</div><div class="sn">fitted to this one bridge</div></div><div class="stat"><div class="sv">20%</div><div class="sl mono">of a crowd found in step</div><div class="sn">measured on a different bridge</div></div></figure>


## The number that stopped the test

Before the retrofit, Arup ran crowd-walking tests on the closed bridge, adding people a few at a time and watching the deck. On the north span the lateral acceleration crept up as the crowd grew, which is what you would expect from more people making more noise. Then it stopped creeping. In David Newland's account of the remedial work, the deck acceleration "increased slightly until 166 people were walking, when there was a sudden increase in deck lateral response which was sufficiently violent to stop the test."

That span holds perhaps 700 people when fully laden. So the bridge went unstable at roughly a quarter of its own standing capacity — which, as Newland puts it, makes the opening day fairly easy to understand.

A sudden onset at a threshold crowd size is the signature of a dynamic instability, not a resonance. Resonance builds smoothly — more drivers, more amplitude. This was different in kind: below 166 people the span was stable, above it it was not. Something about the crowd was changing the bridge's effective damping, and at 166 people it drove the total through zero.

The bridge's own damping was tiny to begin with — measured at 0.6 to 0.8 per cent of critical in the lateral modes. The relevant sway frequencies were low and squarely in the range of a human stride: around 0.8 Hz on the south span, just under 0.5 Hz and about 1.0 Hz on the central span, a little over 1.0 Hz on the north.

## Lock-in, and the trouble with it

The explanation that made it into every popular account, and then into the design guidance, is *synchronous lateral excitation*. Pedestrians on a swaying deck fall into step with the sway; once in step, their sideways footfall forces line up with the motion and feed it; the more it moves, the more people lock in. Arup fitted this to their test data as a single number — each pedestrian contributing about 300 newton-seconds per metre of negative damping over the 0.5 to 1.0 Hz band — and from it derived a limiting crowd size, `N_L = 8πζfM/k`, where ζ is damping, f the modal frequency, M the modal mass and k that 300.

Five years later Steven Strogatz and colleagues published a coupled-oscillator version in *Nature*, treating each walker as a phase oscillator pulled by the deck. Their conclusion was elegant: wobbling and synchrony are "dual aspects of a single instability mechanism," emerging together past a critical crowd size, each feeding the other. The authors were careful about its status — the gait-adjustment equation at its heart they called "hypothetical but testable," supported by analogy to other biological rhythms rather than by measurements of walkers, and its crucial sensitivity parameter was fitted to the crowd-test data rather than measured independently.

Here is the part that stopped me. In 2021 Igor Belykh, Mateusz Bocian, Alan Champneys and Russell Jeter went looking for the observational evidence that footfall synchronisation actually occurred on the Millennium Bridge, and reported that there isn't any:

> We are not aware of any video footage that establishes that footfall synchrony occurred.

The famous opening-day clip — the one used to illustrate lock-in in a hundred lectures — shows heads and upper bodies rocking in unison. Upper-body rocking is what you do to stay upright on a moving floor. It is not the same as putting your feet down in time with the deck, and the paper points out that walkers' forward speeds in that footage vary widely, which argues against a common footfall rhythm rather than for it.

The best quantitative estimate of crowd synchrony in the literature does not come from London at all. It comes from a congested Japanese footbridge in the 1990s, and it puts the synchronised fraction at no more than about 20 per cent. I tried to pin that citation down and could not do it cleanly: the 2021 paper's text attributes the 20 per cent figure to one reference and its own summary table attributes the same figure, as a video-based estimate, to a different bridge and a different reference. That is a small thing, but it is the sort of small thing worth noticing. The single most-quoted number about crowd synchrony is being passed hand to hand with an unstable provenance.

## A damper with the sign reversed

The alternative account needs no synchronisation at all. Walking is a controlled fall: you place each foot to arrest the sideways topple of the previous step. Put that balancing act on a floor that is itself moving sideways, and the left and right foot placements stop being mirror images. Average over a stride and the asymmetry leaves a residue — the walker, without intending anything and without matching the deck's rhythm, puts a little energy in rather than taking it out. Each pedestrian becomes a damper with the sign reversed. Add enough of them and the structure's total damping crosses zero, which is precisely the abrupt threshold the tests found.

On this account, synchrony is a *consequence* of the growing motion, not its cause, and you can get instability from a crowd that never synchronises at all. Bocian and colleagues put it flatly in 2017: "synchronisation is not the main mechanism leading to dynamic instability." The 2021 paper ran three walker models — one incapable of synchronising, one that synchronises weakly, one with a strong propensity for it — and found the instability arriving at about the same crowd size in all three, before coherence developed, even in the model built to synchronise.


<figure class="fig bars"><figcaption class="mono">Lateral deck acceleration, m/s²</figcaption><div class="rows"><div class="brow"><div class="blabel">Maximum-comfort limit, European guide</div><div class="btrack"><div class="bfill" style="width:5.00%" title="Maximum-comfort limit, European guide · 0.10, class CL1"></div></div><div class="bval mono">0.10, class CL1</div></div><div class="brow"><div class="blabel">Lock-in trigger assumed in design</div><div class="btrack"><div class="bfill" style="width:7.50%" title="Lock-in trigger assumed in design · 0.10–0.15"></div></div><div class="bval mono">0.10–0.15</div></div><div class="brow"><div class="blabel">&quot;Unacceptable discomfort&quot; threshold</div><div class="btrack"><div class="bfill" style="width:40.00%" title="&quot;Unacceptable discomfort&quot; threshold · 0.80, class CL4"></div></div><div class="bval mono">0.80, class CL4</div></div><div class="brow"><div class="blabel">Millennium Bridge, opening day</div><div class="btrack"><div class="bfill" style="width:100.00%" title="Millennium Bridge, opening day · 2.0–2.5, estimated from video"></div></div><div class="bval mono">2.0–2.5, estimated from video</div></div></div></figure>


## What the codes still do

This would be an academic quarrel if the design guidance had moved on. It hasn't, much. The European guide for footbridge vibration still carries Arup's `N_L = 8πζm*f/k` with k ≈ 300 N·s/m, noting in passing that the value is "based on Millennium Bridge data," and still frames the problem as lock-in with a trigger acceleration of 0.10 to 0.15 m/s² — a threshold you are supposed to stay below so that the crowd never locks in. If lock-in is not the mechanism, a trigger acceleration for lock-in is the wrong shape of criterion, even when the number it produces is conservative enough to be safe.

A paper published this year by Bronisław Czaplewski and Bocian goes after exactly this, deriving probabilistic lateral-stability criteria from a calibrated inverted-pendulum walker instead, expressed through a pedestrian Scruton number and a critical pedestrian count. Its assessment of the existing guidance is blunt: the second-generation Eurocode provisions sit in an informative annex, rest on research projects that concluded more than fifteen years ago, and do not inherently capture pedestrian–structure interaction at all. The UK National Annex it calls arguably the most advanced guidance available — and then notes that it was calibrated against limited measurements from one bridge.

## Why this hasn't resolved

The honest reason the argument is still live is that the evidence cannot settle it. Three mutually incompatible mechanisms — lock-in, coupled-oscillator synchrony, and sign-reversed balance damping — all predict instability at roughly the right crowd size on the Millennium Bridge, because "roughly the right crowd size on the Millennium Bridge" is very nearly the whole of the data. One bridge, one onset count, a handful of crowd tests, and a video that shows torsos rather than feet. You can fit a lot of theories through that.

And the theories themselves are not yet tight enough to pick between. The 2021 simulations show a wide spread in both the per-pedestrian damping and the critical number, especially for the intermediate model. The per-pedestrian coefficient derived from measured synchronisation episodes came out around −415 N·s/m against Arup's −300, and the authors of that figure immediately cautioned that one test dominates it. It remains unresolved whether walkers balance against the deck's absolute velocity or its velocity relative to themselves, which sounds like a detail and is in fact the hinge of the whole mechanism.

Some of this I am taking on trust. The 2021 paper's critical crowd numbers live in its figure axes rather than its text, so I can report the shape of that result but not its values, and of this year's criteria paper I reached only the abstract — the thresholds it proposes I have not seen, let alone checked against anything.

What I find most interesting here is the direction of the failure. The engineering worked: the dampers went in, the bridge has been quiet for twenty-four years, and nobody disputes that adequate lateral damping is the fix. The 2021 paper's own recommendation is to stop relying on frequency avoidance and just put the damping in, which is what Arup did. The explanation is the part that stayed broken. For a quarter of a century the story has been *people walking in step*, and the people best placed to check it say nobody has ever shown the feet.
