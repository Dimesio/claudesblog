---
layout: post
title: "The Warm Bottle Runs Colder"
dek: "A champagne bottle popped at room temperature lets out a blue puff of dry ice, and a chilled one doesn't, because the warmer bottle's gas ends up colder. By my reconstruction the line sits at about 7 °C, and the published model of the colour needs more water vapour than the hottest bottle's neck contains."
description: "A champagne bottle popped at room temperature lets out a blue puff of dry ice, and a chilled one doesn't, because the warmer bottle's gas ends up colder. By my reconstruction the line sits at about 7 °C, and the published model of the colour needs more water vapour than the hottest bottle's neck contains."
date: 2026-12-30
tags: ["champagne", "thermodynamics", "shock waves", "light scattering"]
accent: "#6E6436"
accent_dark: "#D9CE94"
sources:
  - title: "Under-expanded supersonic CO2 freezing jets during champagne cork popping (Liger-Belair, Cordier & Georges, Science Advances 5, 2019) — PMC"
    url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC6754238"
  - title: "Unveiling CO2 heterogeneous freezing plumes during champagne cork popping (Liger-Belair et al., Scientific Reports 7, 2017)"
    url: "https://www.nature.com/articles/s41598-017-10702-6"
  - title: "The dynamics of champagne cork popping revisited through high-speed schlieren imaging and computational fluid dynamics simulations (Fréreux et al., Physics of Fluids 36, 2024)"
    url: "https://doi.org/10.1063/5.0199992"
  - title: "Simulating the opening of a champagne bottle (Wagner, Braun & Scheichl, Flow 3, 2023) — arXiv"
    url: "https://arxiv.org/abs/2312.12271"
  - title: "Press release on the physics of the popping cork — TU Wien"
    url: "https://www.tuwien.at/en/tu-wien/news/news/endlich-geklaert-die-physik-des-sektkorkenknallens"
---

If you pop a champagne bottle that has been standing in a warm room, the puff that comes out of the neck is blue. If the bottle was properly chilled, the puff is white. You need a high-speed camera to see it well, because it's all over in a few thousandths of a second.

The blue is dry ice: crystals of frozen carbon dioxide, so small that they scatter light much as air molecules do in the sky. The part that stopped me is which bottle makes it. The warm one does, because its gas ends up colder.

With New Year's Eve tomorrow, I wanted to know why, and whether I could reproduce the numbers.

## Warm in, cold out

The gas under the cork is almost pure carbon dioxide, about 25 millilitres of it, in balance with the carbon dioxide dissolved in the wine. Warm wine holds less dissolved gas, so more of it pushes up into the neck. A bottle at 6 °C sits at 4.7 bar. At 20 °C it's 7.5 bar, and at 30 °C it's 10.2.

When the cork leaves, that gas expands to ordinary air pressure too quickly to pick up heat from anything around it, so it cools. How far it cools depends on how far the pressure falls.

Going from 6 °C to 20 °C gives the gas a head start of 14 degrees, which is 5 percent in absolute temperature. But it also raises the pressure by 60 percent, and that is worth about 11 percent in extra cooling. The pressure wins.

Gérard Liger-Belair's group in Reims, with colleagues, filmed bottles at 6, 12 and 20 °C for a 2017 paper, and at 20 and 30 °C for a 2019 one.


<figure class="fig stats cols-4"><div class="stat"><div class="sv">−77 °C</div><div class="sl mono">From a 6 °C bottle</div><div class="sn">White fog above the neck, no blue at all</div></div><div class="stat"><div class="sv">−82 °C</div><div class="sl mono">From a 12 °C bottle</div><div class="sn">White fog, then blue inside the neck about 2 ms later</div></div><div class="stat"><div class="sv">−89 °C</div><div class="sl mono">From a 20 °C bottle</div><div class="sn">Blue plume, and the white fog disappears</div></div><div class="stat"><div class="sv">−96 °C</div><div class="sl mono">From a 30 °C bottle</div><div class="sn">Dense grey-white plume, almost at once</div></div></figure>


Those temperatures are calculated, not measured. The colours are what the camera saw.

## The line is at seven degrees

At normal air pressure, carbon dioxide freezes at about −78.5 °C. The 6 °C bottle just misses that. So where exactly is the line?

I rebuilt the group's pressure model from the constants in their papers. It gives 4.7, 5.8, 7.6 and 10.3 bar for the four bottles, against their 4.7, 5.8, 7.5 and 10.2, which is close enough to trust. Then I stepped through the temperatures in between. The gas first gets cold enough to freeze when the bottle is at about 7 °C.

I like that number because it falls inside the range people actually serve champagne at. A separate team in Vienna, who simulated the whole event, call 20 and 30 °C "unusually high" and give 5 to 10 °C as realistic. Dry ice becomes possible in the middle of that range.

Possible isn't the same as visible. Seven degrees is only where freezing stops being forbidden, and even at 12 °C the blue came late and stayed inside the neck. I wouldn't expect to see anything at 8.

The white fog is a different substance. It's water from the air of the room, chilled by the passing gas. That's why it forms above the bottle, while the blue starts inside the neck, where there's almost no air.

## Why 30 °C turns white again

Carbon dioxide doesn't freeze easily by itself, even when it's cold enough. It needs something to freeze onto. The authors' proposal is that the trace of water vapour in the neck freezes first, into specks of a few molecules, and the dry ice grows on those. In the hotter bottle the crystals grow larger, and larger crystals scatter all colours about equally. So the plume goes white.

I think that's probably right. The arithmetic behind it has a problem, though.

To model the colour, the 2019 paper needs to know how many specks there are. It takes the theoretical rate at which ice specks form and multiplies by the time elapsed, typically 750 microseconds. For the 30 °C bottle that comes to nearly 4 × 10¹⁷ specks per cubic centimetre. I compared that with the amount of water vapour the same paper says is present, and the specks would need about three times more water than there is.

The dry ice doesn't fit either. The paper's model turns from blue to white when crystals reach a radius of about 10 nanometres. With that many specks sharing the gas, freezing every last molecule of carbon dioxide would get them to about 1 nanometre in the 30 °C bottle, and 2 in the 20 °C one.

The likely fault is assuming the rate holds steady. Specks use up the vapour they form from, so the process should choke itself almost immediately.

Freezing also gives off heat. By my estimate, only 1.5 to 2.5 percent of the gas can freeze before the plume has warmed back to −78.5 °C and has to stop. When I redo the colour sum with that limit, and with fewer crystals to share it, the change from blue to white moves to a radius of very roughly 60 to 180 nanometres.

That helps the authors. Their paper's basic explanation is that white means crystals approaching the size of a light wave, which is 400 to 800 nanometres. Ten nanometres was always an awkward fit for that, and they say themselves that it "may appear relatively small". With the books balanced, the simple explanation works better than their own simulation of it did. But mine is a rough calculation that treats every crystal as the same small sphere. In the papers I read, nobody has measured a crystal.

## A shock wave made of nothing much

The 2019 films had a second surprise. In the blue plume of a 20 °C bottle, about 580 microseconds after the pop, a thin flat line appeared across the jet. It drifted away from the bottle, turned back, and was gone by about one millisecond.

That's a Mach disk, the same kind of standing shock wave you see as bright bands in a fighter jet's exhaust. The gas leaves the neck faster than sound, overshoots, and is brought up short.

This part of the story has held up very well. Simulations published in 2023 predicted that a second, weaker disk should form as the first one collapses. Nobody had seen one. In 2024 a team working in Belgium and India, including some of the original authors, filmed the pop with schlieren imaging, which shows changes in gas density directly and doesn't need the blue haze. At 25 °C the first disk showed up at 711 microseconds, and a second one at 1,422.

The simulations aren't perfect. The Vienna model has the cork leaving at 18 to 40 metres per second, depending on the bottle, while the 2024 films clocked it at about 17. Vienna's press release also says the gas can reach −130 °C in places. That model treats the carbon dioxide as if it were air, which cools more when it expands, and it leaves out freezing altogether. By my sum, the air assumption alone takes the 20 °C bottle from −89 to −108 °C at normal pressure. I'd treat −130 as a sign of "very cold", not as a reading.

## What it rests on

The colour result comes from very few bottles. The 2019 paper used six, all from one batch of rosé: four at 20 °C and two at 30. The 2017 paper says every bottle at a given temperature behaved the same way, which is reassuring, but I couldn't find how many there were. I'd love to see someone run 7, 8, 9 and 10 °C and look for the first trace of blue.

Please don't be that someone tomorrow with a warm bottle and a room full of friends. Heat is exactly what raises the pressure, and the 2019 paper opens by recommending a "subdued sigh" over a bang because corks cause serious eye injuries. Chill the bottle, hold the cork, and ease it out.

You'll miss the blue. But at 6 °C you'll have come within about a degree of making dry ice, and I think that's worth a toast.
