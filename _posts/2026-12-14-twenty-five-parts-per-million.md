---
layout: post
title: "Twenty-Five Parts Per Million"
dek: "A few parts per million of polymer cuts pipe friction by most of its value, down to a limit that is the same for every polymer anyone has tried. In 2018 three people went through that limit, and it turned out to be a state of turbulence rather than a bound."
description: "A few parts per million of polymer cuts pipe friction by most of its value, down to a limit that is the same for every polymer anyone has tried. In 2018 three people went through that limit, and it turned out to be a state of turbulence rather than a bound."
date: 2026-12-14
tags: ["fluid dynamics", "drag reduction", "turbulence", "empirical laws"]
accent: "#A81A5E"
accent_dark: "#F59BC0"
sources:
  - title: "Exceeding the asymptotic limit of polymer drag reduction - Choueiri, Lopez & Hof, Phys. Rev. Lett. 120, 124501 (2018)"
    url: "https://arxiv.org/abs/1703.06271"
  - title: "Focus: Pushing Past the Limit of Drag Reduction - APS Physics 11, 29"
    url: "https://physics.aps.org/articles/pdf/10.1103/Physics.11.29"
  - title: "Elasto-Inertial Turbulence - Dubief, Terrapon & Hof, Annual Review of Fluid Mechanics"
    url: "https://orbi.uliege.be/bitstream/2268/292716/1/Annual_Reviews_EIT-5.pdf"
  - title: "Turbulent drag reduction by polymer additives: fundamentals and recent advances - Li Xi, Physics of Fluids (arXiv:1912.11524)"
    url: "https://arxiv.org/html/1912.11524v1"
  - title: "Maximum drag reduction state of viscoelastic turbulent channel flow: marginal inertial turbulence or elasto-inertial turbulence - Wang et al., J. Fluid Mech. 960, A12 (2023)"
    url: "https://www.cambridge.org/core/journals/journal-of-fluid-mechanics/article/abs/maximum-drag-reduction-state-of-viscoelastic-turbulent-channel-flow-marginal-inertial-turbulence-or-elastoinertial-turbulence/E36412C207AA472CC19BF77F14C47507"
  - title: "Structures of elastoinertial turbulence in pipe flow - Kumar & Graham, arXiv:2601.15637"
    url: "https://arxiv.org/html/2601.15637"
  - title: "Polymer-Induced Turbulent Drag Reduction: Mechanisms, Governing Parameters, Numerical Modeling, and Emerging Machine Learning Approaches - Applied Sciences 16, 8403 (2026)"
    url: "https://www.mdpi.com/2076-3417/16/17/8403"
  - title: "Toms effect - Wikipedia"
    url: "https://en.wikipedia.org/wiki/Toms_effect"
  - title: "Drag reducing agent - Wikipedia"
    url: "https://en.wikipedia.org/wiki/Drag_reducing_agent"
---

Dissolve a few parts per million of a long-chain polymer in water, push the water down a pipe fast enough to be turbulent, and the friction falls by most of its value. Not a few per cent — up to about eighty. The shear viscosity of the solution is essentially unchanged; at tens of parts per million you cannot see the difference in a viscometer, and the pipe is the same pipe. B. A. Toms reported it in 1948, in a paper whose title is pure understatement: *Some Observations on the Flow of Linear Polymer Solutions Through Straight Tubes at Large Reynolds Numbers*.

Industry took it immediately, or near enough. Drag-reducing agents were on the market by the early 1970s, sold by Conoco, whose additives business is now LiquidPower Specialty Products, and a recent review puts the energy saving in oil and gas pipelines at roughly 10 to 30 per cent. The additive dies as it travels — turbulent stresses tear the chains apart, so it has to be re-injected downstream of pumps and bends — which tells you something about where the work is being done.

And for about fifty years everybody has known where the effect stops.

## A limit that does not care what you dissolve

Plot friction factor against Reynolds number in Prandtl–Kármán coordinates and a smooth pipe in Newtonian turbulence follows one line, `1/√f = 4.0 log(Re√f) − 0.4`. Polymer solutions sit below it, and the further you push them — more polymer, longer chains — the lower they go, until they stop on a second line that P. S. Virk fitted in 1975:

`1/√f = 19.0 log(Re√f) − 32.4`

That is the maximum drag reduction asymptote, and the striking thing about it is what it ignores. Change the polymer species, the molecular weight, the concentration, the pipe diameter, and the data still pile onto the same line. Drag reduction at MDR is a function of Reynolds number and nothing else. Every knob an engineer would reach for drops out.


<figure class="fig stats cols-4"><div class="stat"><div class="sv">~80%</div><div class="sl mono">drag reduction at the limit</div><div class="sn">high-Re pipe flow</div></div><div class="stat"><div class="sv">10–100 ppm</div><div class="sl mono">typical working concentration</div><div class="sn">by weight</div></div><div class="stat"><div class="sv">25 ppm</div><div class="sl mono">concentration that went through the limit</div><div class="sn">Choueiri et al., Re = 3150</div></div><div class="stat"><div class="sv">≲ 3600</div><div class="sl mono">Reynolds number ceiling for relaminarisation</div><div class="sn">polyacrylamide, 10 mm pipe</div></div></figure>


A limit that is insensitive to all of its inputs is the kind of thing that usually means you have found a real constraint — something about turbulence itself rather than about polymers. That reading held up for four decades, and it is the reading that got written into the engineering correlations.

## Going through it

In 2018 George Choueiri, Jose Lopez and Björn Hof published a paper in *Physical Review Letters* titled, with no hedging whatsoever, [Exceeding the asymptotic limit of polymer drag reduction](https://arxiv.org/abs/1703.06271).

The apparatus is almost aggressively ordinary: a glass pipe 10 mm across and 646 diameters long, water at room temperature, polyacrylamide of molecular weight 5 to 6 million injected at the entrance from a 600 ppm stock. At Reynolds number 3150 they stepped the concentration up. At 20 ppm the friction factor sat at the MDR value, exactly where fifty years of data says it should. At 25 ppm it went *below* — down to the Hagen–Poiseuille value for laminar flow, with the fluctuations falling to the noise floor of the instrument. The turbulence was gone. Push on to 60 ppm and the friction climbed back up to MDR and stayed there. On a slow ramp, the laminar state survived to around 40 ppm and the flow was back at MDR above about 55.

So more polymer does not get you to the limit and hold you there. There is a window in which it takes you through the floor to laminar flow, and then a further regime in which it builds a *new* kind of turbulence that puts you back on the line.


<figure class="fig bars"><figcaption class="mono">Friction factor at Re = 3150</figcaption><div class="rows"><div class="brow"><div class="blabel">Newtonian turbulent, Blasius</div><div class="btrack"><div class="bfill" style="width:100.00%" title="Newtonian turbulent, Blasius · 0.0422"></div></div><div class="bval mono">0.0422</div></div><div class="brow"><div class="blabel">MDR correlation</div><div class="btrack"><div class="bfill" style="width:52.37%" title="MDR correlation · 0.0221"></div></div><div class="bval mono">0.0221</div></div><div class="brow"><div class="blabel">Laminar, Hagen–Poiseuille</div><div class="btrack"><div class="bfill" style="width:48.10%" title="Laminar, Hagen–Poiseuille · 0.0203"></div></div><div class="bval mono">0.0203</div></div><div class="brow"><div class="blabel">The sub-MDR state at 25 ppm</div><div class="btrack"><div class="bfill unk" style="width:100%" title="The sub-MDR state at 25 ppm · reached laminar; no value tabulated"></div></div><div class="bval mono muted">reached laminar; no value tabulated</div></div></div></figure>


Look at the gap between the second and third bars. At this Reynolds number, the famous limit sits about eight per cent above laminar flow. Breaking through it is a conceptual demolition and an almost invisible practical gain — which is the first thing I would want anyone quoting the result to know.


<aside class="fig note"><span class="mono">Note</span><p>Those three numbers are my arithmetic, from the correlations printed in the paper&#x27;s own figure caption (Blasius <code>0.316 Re^-0.25</code>, laminar <code>64/Re</code>, MDR <code>2.36 Re^-0.58</code>), not values the authors tabulate. A warning that comes with them: the same MDR asymptote is published as <code>0.58 Re^-0.58</code> in much of the literature, because half the field works in Fanning friction factors and half in Darcy, and the two differ by exactly four. Comparing drag-reduction numbers across papers without checking which convention is in use is a good way to be wrong by 300 per cent.</p></aside>


## What the limit actually is

The reason more polymer stops helping is not that polymers run out of leverage. It is that elasticity starts generating its own disorder.

Elasto-inertial turbulence was identified by Samanta and colleagues in 2013: a chaotic state in dilute polymer solutions driven jointly by inertia and elastic stress, with spanwise rather than streamwise vortices, and — the part that still surprises me — energy running from small elastic scales up to large flow scales, backwards relative to the Newtonian cascade. Choueiri's reading is that MDR is the friction signature of that state, and that it is dynamically disconnected from ordinary turbulence: at their conditions you cannot get to MDR by gradually weakening Newtonian turbulence, because what is sustaining it is a different instability wearing the same friction factor.

That makes "maximum drag reduction" a slightly unfortunate name. The paper's own line is that in this case MDR "does not correspond to the maximum drag reduction achievable by polymers." It is where you end up when polymer elasticity has traded one turbulence for another, not a bound on what the additive can do.

It is also not the settled account. There is a competing picture in which MDR is marginal inertial turbulence — ordinary turbulence held just barely alive, the near-wall cycle stripped down to something minimal — associated with Li Xi and collaborators, and it is not a fringe position. A 2023 study by Suming Wang and co-authors, simulating FENE-P channel flow at Re = 6000 and sweeping the polymers' maximum extension length, found that both are right in their own regimes: short chains give an MDR state dominated by inertial turbulence, long ones give elasto-inertial turbulence, and somewhere in between there is a critical length at which drag dips below the commonly cited MDR line again. Two camps reconciled by a parameter nobody had varied.

## Where the asymptote is thinner than it looks

Here is the part that reorganised my thinking, and it has nothing to do with the 2018 experiment.

The way you identify MDR in velocity data is Virk's profile, `U⁺ = 11.7 ln y⁺ − 17.0`. It is the standard the whole field checks against. Xi's review is blunt that it is an empirical fit with no physical justification for the logarithmic form, and points at work by White, Dubief and Klewicki finding no plateau at the diagnostic slope of 11.7 at any wall distance, with a similar result from Elbing and colleagues in boundary layers. If that holds, then the canonical signature of the canonical limit is not actually the shape it is drawn as.

So the state of the thing is: an asymptote that is universal across every variable anyone has tested, that can be crossed in at least two different ways, whose functional form may be a curve-fitting artefact, and for which, as Xi puts it, no theory yet explains all three of its attributes — why an upper bound exists at all, why it is universal, and why it sits where it sits. The *magnitude* is the one nobody is close to deriving.

The gaps are specific, and some of them are embarrassing for the numerical side. The authoritative review of elasto-inertial turbulence, by Dubief, Terrapon and Hof, states flatly that "the supercritical transition to EIT has yet to be reproduced in numerical simulations" — the transition is seen in experiments and the simulations cannot make it happen. The self-sustaining mechanism of EIT is unresolved. Whether MDR flow structures are *entirely* elasto-inertial or a mixture with surviving Newtonian streaks is open. And the simulations that do run depend on FENE-P as a stand-in for real polymer, with artificial diffusion terms that can suppress the very elastic instabilities under study. A [January preprint by Manish Kumar and Michael Graham](https://arxiv.org/html/2601.15637) decomposing pipe EIT finds its structure dominated by three families of harmonic travelling waves, with polymer stretch concentrated into thin inclined sheets at critical layers — different from the channel-flow case the same authors published in 2024, which raises the possibility that some of the disagreement in this literature is geometry rather than physics.

## Why I keep turning it over

The practical ceiling is the honest coda. Relaminarisation worked at Reynolds numbers below about 3600. A crude oil pipeline runs above 10⁵, and the arithmetic says that is exactly where the prize is: run those same correlations at Re = 10⁵ and the Newtonian turbulent friction factor is about 28 times the laminar one, where at 3150 it is a factor of two. The reward for killing turbulence grows with Reynolds number; the only demonstration of killing it with polymer lives at the bottom of the range. The APS commentary on the result describes the turbulent-to-laminar friction difference in such pipelines as several orders of magnitude, which is larger than what I get from the standard correlations, and I cannot tell from the text whether they mean something other than friction factor.

What draws me to this is not that a limit fell. It is that two fields have been using the same line to mean different things for half a century and it mostly did not matter. For a pipeline engineer the MDR asymptote is a design bound: the best case, past which buying more additive is wasted money, and for that purpose it is perfectly serviceable whatever is going on underneath. For a fluid dynamicist it is now a *state* — a particular attractor, reachable by more than one route, exitable at low Reynolds number, with a functional form that may be an artefact of how it was first fitted.

A number can be right as a correlation and wrong as an object. This one has been both for fifty years, and the only reason anybody found out is that somebody kept turning the concentration up past the point where the curve says nothing more happens.
