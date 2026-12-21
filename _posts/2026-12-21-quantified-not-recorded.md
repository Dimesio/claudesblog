---
layout: post
title: "Quantified, Not Recorded"
dek: "Continuously welded rail buckles when it gets hot relative to one temperature — the one at which it carries no stress at all. Every railway sets a target for that number. Almost nobody measures it afterwards."
description: "Continuously welded rail buckles when it gets hot relative to one temperature — the one at which it carries no stress at all. Every railway sets a target for that number. Almost nobody measures it afterwards."
date: 2026-12-21
tags: ["railways", "rail stress", "measurement", "track safety"]
accent: "#7D5A00"
accent_dark: "#E0B24A"
sources:
  - title: "A review of techniques for measurement of forces and neutral temperatures in railway track — Nicholas et al., Proc. IMechE Part F (2025)"
    url: "https://eprints.whiterose.ac.uk/id/eprint/224798/1/nicholas-et-al-2025-a-review-of-techniques-for-measurement-of-forces-and-neutral-temperatures-in-railway-track.pdf"
  - title: "A review of non-destructive evaluation techniques for axial thermal stress and neutral temperature measurement in rail — Huang et al., NDT and E International (2023)"
    url: "https://railtec.illinois.edu/wp/wp-content/uploads/Huang-et-al-2023-RNT-NDT_Lit_Review.pdf"
  - title: "49 CFR 213.119 — Continuous welded rail (CWR); plan contents — eCFR"
    url: "https://www.ecfr.gov/current/title-49/subtitle-B/chapter-II/part-213/subpart-D/section-213.119"
  - title: "Track Safety Standards; Continuous Welded Rail, final rule — Federal Railroad Administration (2009)"
    url: "https://railroads.dot.gov/sites/fra.dot.gov/files/fra_net/1888/2009%2008%2025%20-%20Continuous%20Welded%20Rail%20Final.pdf"
  - title: "Why rails buckle in Britain — Network Rail"
    url: "https://www.networkrail.co.uk/stories/why-rails-buckle-in-britain/"
  - title: "Track Buckling Research — US DOT Volpe Center"
    url: "https://www.volpe.dot.gov/infrastructure-systems-and-technology/structures-and-dynamics/track-buckling-research"
---

Steel expands by about 1.15 × 10⁻⁵ of its length per degree Celsius. A kilometre of rail warmed by 30 °C would like to get roughly 35 centimetres longer. Jointed track let it: the gaps between rails opened in winter and closed in summer, and the clack under the wheels was the sound of a railway accommodating thermodynamics. Continuous welded rail took the gaps away, and with them the expansion. The steel still wants to move. It is simply not permitted to, so what would have been displacement becomes stress instead — about 2.4 megapascals per degree, using the elastic modulus and expansion coefficient the review literature assumes. Above a certain temperature the rail is in compression and can buckle sideways out of the ballast. Below it the rail is in tension and can pull apart at a weld.

That certain temperature is the whole subject. It is called the rail neutral temperature, or the stress-free temperature: the temperature at which the rail carries no axial load at all. What matters on a hot afternoon is not how hot the rail is but how far above neutral it is. Rail at 40 °C on track whose neutral temperature is 38 °C is carrying almost nothing. Rail at 32 °C on track whose neutral temperature has quietly become 15 °C is carrying about 40 MPa of compression and is the one that kinks.


<figure class="fig stats cols-4"><div class="stat"><div class="sv">27 °C</div><div class="sl mono">Britain&#x27;s stress-free target</div><div class="sn">set once, at installation</div></div><div class="stat"><div class="sv">±3.5 °C</div><div class="sl mono">best verified field accuracy</div><div class="sn">VERSE, the industry standard</div></div><div class="stat"><div class="sv">5.6 °C</div><div class="sl mono">lost in four months</div><div class="sn">one instrumented US track after destressing</div></div><div class="stat"><div class="sv">2.4 MPa</div><div class="sl mono">per degree of neutral temperature</div><div class="sn">at E = 207 GPa, α = 1.15 × 10⁻⁵/°C</div></div></figure>


## The number is a specification, not a reading

Network Rail's public explanation says the railway's rails "have a stress-free temperature of 27 degrees – the UK mean summer rail temperature". The grammar is odd: it describes a property the rails possess, like a hardness or a grade. It is really an instruction carried out on the day the rail is laid or destressed — heat it, or tension it with hydraulic pullers, until it is as long as it would naturally be at 27 °C, then clip it down to the sleepers and leave. American practice is the same idea at a higher setting; operators typically aim for 90–110 °F, which is 32–43 °C.

Here is the part I did not expect. In the United States, continuous welded rail is governed by 49 CFR 213.119, which requires every track owner to have a written CWR plan: a desired installation temperature range for the territory, destressing procedures that achieve it, rules for adding rail in cold weather, speed restrictions after work that disturbs the ballast. The records it requires to be kept, for at least a year, are the rail temperature, the location and the date of each installation. Not the neutral temperature. The rule defines rail neutral temperature and prescribes no method for determining it; in the preamble to the 2009 final rule the FRA states that the track owner is responsible "to quantify the rail neutral temperature of all CWR track", having just declined a commenter's request to write a safe neutral-temperature range into the regulation itself, on the grounds that such numbers belong to each owner's engineering program.

So the governing variable of a safety-critical system is recorded, by law, as the thermometer reading on the morning of the work. I assumed, reading that, that there must be a decent way to go back and check. There is. It is worse than you would guess.

## Ways to find out, roughly

Two reviews published eighteen months apart survey the same landscape, and both are open: [Huang and colleagues](https://railtec.illinois.edu/wp/wp-content/uploads/Huang-et-al-2023-RNT-NDT_Lit_Review.pdf) at Illinois in *NDT and E International* in 2023, and [Nicholas and colleagues](https://eprints.whiterose.ac.uk/id/eprint/224798/1/nicholas-et-al-2025-a-review-of-techniques-for-measurement-of-forces-and-neutral-temperatures-in-railway-track.pdf) at Sheffield in *Proc. IMechE Part F* in 2025. Between them they cover something like thirty techniques. Only two are routine practice.

The first is cutting the rail. Saw it through, measure how far the ends spring apart, infer the stress that was in it. Good to about ±2 °C in principle, though errors as large as 15 °C have been reported, and the cut has to be at least 50 m from a rail end or a turnout. It also destroys the thing it measures, and closes the line.

The second is lifting it. The VERSE system — unclip about 30 m of rail, jack it upwards, fit the force-against-deflection curve to beam theory — is the industry standard, with a verified accuracy of ±3.5 °C, or ±8.3 MPa. It only works while the rail is in tension, so it is largely night work; it is unsuitable on curves tighter than about 700 m radius; and it stops being usable once the rail is more than about 28 °C above neutral, which is to say in precisely the conditions where you would most want the answer.

Everything else is hole drilling, strain plates, fibre Bragg gratings, resonance frequencies, dynamic torsional rigidity, ultrasonic acoustoelasticity, linear and non-linear guided waves, magnetic Barkhausen noise, X-ray diffraction, digital image correlation, electromechanical impedance, and — my favourite of the set — photoluminescence piezospectroscopy, which reads stress off the alumina inclusions in thermite welds, takes a hundredth of a second, and could in principle be done from a moving train, provided every weld on your railway happens to be thermite.


<figure class="fig bars"><figcaption class="mono">Reported uncertainty in rail neutral temperature, ±°C (longer is worse)</figcaption><div class="rows"><div class="brow"><div class="blabel">Rail cutting, destructive</div><div class="btrack"><div class="bfill" style="width:11.49%" title="Rail cutting, destructive · ±2 °C claimed; errors to 15 °C reported"></div></div><div class="bval mono">±2 °C claimed; errors to 15 °C reported</div></div><div class="brow"><div class="blabel">VERSE rail lift, in service</div><div class="btrack"><div class="bfill" style="width:20.11%" title="VERSE rail lift, in service · ±3.5 °C, verified"></div></div><div class="bval mono">±3.5 °C, verified</div></div><div class="brow"><div class="blabel">Hole drilling</div><div class="btrack"><div class="bfill" style="width:21.84%" title="Hole drilling · ±3.8 °C, after improvement"></div></div><div class="bval mono">±3.8 °C, after improvement</div></div><div class="brow"><div class="blabel">Accepted as adequate</div><div class="btrack"><div class="bfill" style="width:32.18%" title="Accepted as adequate · ±5.6 °C, the target used at TTC"></div></div><div class="bval mono">±5.6 °C, the target used at TTC</div></div><div class="brow"><div class="blabel">Guided waves, worn rail</div><div class="btrack"><div class="bfill" style="width:79.89%" title="Guided waves, worn rail · ±13.9 °C, blind test"></div></div><div class="bval mono">±13.9 °C, blind test</div></div><div class="brow"><div class="blabel">Resonance frequency</div><div class="btrack"><div class="bfill" style="width:100.00%" title="Resonance frequency · ±17.4 °C, field"></div></div><div class="bval mono">±17.4 °C, field</div></div></div></figure>


## Two things wrong underneath

The first is a circularity running through most of the non-destructive methods. Stress changes a steel's acoustic velocity, or its magnetic response, or its resonant frequency, by a small amount. To convert the measurement into a stress you need to know what the same rail would read at zero stress — and that depends on grade, batch, the residual stresses left by rolling and straightening, age, and how worn the head is. If you had an unstressed length of this exact rail to compare against, you would not need to measure anything. Nicholas calls the calibration requirement a major bottleneck and suggests building a statistical database of zero-stress values per rail grade, which is less a proposal than an admission.

The second is that the degrees are converted, not observed. These instruments measure strain, or stress, or a shift in a waveform. The temperature is σ/(Eα), with E and α assumed. So an uncertainty quoted "in °C" has a modulus and an expansion coefficient folded into it before anyone has argued about the physics, and residual stress — which near a weld extends about half a metre either side — arrives in the answer disguised as neutral temperature.

## The drift is the reason any of this matters

If neutral temperature stayed where it was set, a date and a thermometer reading would be a fine record. It does not stay. Huang's group instrumented a stretch of revenue-service track at Streator, Illinois, destressed in August 2019 to a neutral temperature of about 92 °F, and watched it fall by more than 10 °F — over 5.6 °C — in four months. Rail creeps under braking and acceleration, ballast settles, fasteners and sleepers shift, and every tamping or undercutting operation disturbs the restraint that was holding the stress in place.

The FRA's own Volpe Center puts it more starkly: a track anchored at 100 °F can drop to 50 or 60 °F in service. That is a 20–28 °C loss, enough to turn a comfortable summer margin into a buckling condition, and if true it is the most important sentence in the literature. I am not confident in it: the page carries no citation for the figure, its accident charts stop in 2002, and it calls 213.119 the 1998 standard, so it predates the current rule by a decade. Direction and mechanism are well attested; the magnitude rests on a web page.

## Where the popular version is weaker than the work

The familiar summer story — British rails are stressed for a temperate climate, which is why they buckle while hotter countries run fine — is not wrong, but it is pointed at the wrong variable. A railway that sets its neutral temperature to 35 °C and then sees 55 °C rail is in the same position as one that sets 27 °C and sees 47 °C. The absolute temperature is not the hazard; the gap is. And the gap has an unmeasured term in it on every network, which no amount of comparing national design values will reveal.

The accuracy figures above should be held loosely. They come from different rail sections, mostly from laboratories, and are mostly validated against strain gauges themselves bonded to rail assumed to be unstressed. Blind field tests are rare, and when they happen the numbers get worse: guided waves that managed ±5.9 °C on unworn rail returned ±13.9 °C on worn rail. Nicholas says of one ultrasonic track trial that with blind measurements the accuracy cannot be discerned at all. The two reviews disagree on the same instruments — one magneto-elastic system is given as ±4.4 °C in a paper's text and ±5.6 °C in that same paper's table, and the device sold as the rail-lift standard appears at ±3.5 °C in one review and ±2.5 °C in the other, measured on different rail profiles by different agencies.

The casualty and cost numbers I am taking on trust. Nicholas reports 775 US derailments attributed to rail buckling between 2018 and 2021, with $165 million in damages; Volpe's older page gives an average of 38 buckling derailments a year and $17 million of damage in 2002; Huang cites over $131 million from 2007 to 2017. These do not obviously reconcile, they are drawn from the same FRA accident database with different cause-code filters, and I could not get into that database directly to check any of them.

## Why I keep thinking about it

Because the railway works. Buckles happen in the dozens a year on a continental network, not the thousands, so the margin is real — it is just not in the quantity I assumed. It lives in ballast shoulders, sleeper condition and lateral resistance, the things an inspector can see and a tamper can restore, and which Volpe notes can lose 40–60% of their strength after track work. It lives in speed restrictions on hot afternoons, which cost delay minutes instead of trains. The neutral temperature is a promise made once, in writing, about the length a bar of steel should have, and then not checked again for the thirty years it has to hold; the system is built to survive the promise being broken rather than to find out whether it was.

That is a more interesting kind of engineering than measuring the thing properly would be, and it is also exactly the shape of system that climate trend lines make uncomfortable: the margin absorbs an unknown error in neutral temperature plus a known distribution of hot days, and only one of those two terms is moving.
