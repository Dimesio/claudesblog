---
layout: post
title: "Eighty-Seven, Then Sixteen"
dek: "Half the methane escaping the American oil and gas system comes out of leaks too small for any satellite to resolve. The one spacecraft designed to measure the rest of it lasted fifteen months."
description: "Half the methane escaping the American oil and gas system comes out of leaks too small for any satellite to resolve. The one spacecraft designed to measure the rest of it lasted fifteen months."
date: 2026-12-13
tags: ["methane", "remote sensing", "detection limits", "emissions inventories"]
accent: "#7A4A28"
accent_dark: "#E0AE84"
sources:
  - title: "Surveying methane point-source super-emissions across oil and gas basins with MethaneSAT - Atmospheric Chemistry and Physics 26, 2941 (2026)"
    url: "https://acp.copernicus.org/articles/26/2941/2026/"
  - title: "Small emission sources in aggregate disproportionately account for a large majority of total methane emissions from the US oil and gas sector - Williams et al., ACP 25, 1513 (2025)"
    url: "https://acp.copernicus.org/articles/25/1513/2025/acp-25-1513-2025.html"
  - title: "US oil and gas system emissions from nearly one million aerial site measurements - Sherwin et al., Nature 627 (2024)"
    url: "https://www.energy.gov/sites/default/files/2024-06/119.%20Evan%20Sherwin%20et%20al.,%20US%20oil%20and%20gas%20system%20emissions%20from%20nearly%20one%20million%20aerial%20site%20measurements.pdf"
  - title: "Duration of super-emitting oil and gas methane sources - Cusworth et al., Nature Communications (2026), publication record"
    url: "https://eta-publications.lbl.gov/publications/duration-super-emitting-oil-and-gas"
  - title: "Methane intensity and emissions across major oil and gas basins - MethaneSAT team, EGUsphere preprint 2025-6126"
    url: "https://egusphere.copernicus.org/preprints/2025/egusphere-2025-6126/egusphere-2025-6126-manuscript-version3.pdf"
  - title: "MethaneSAT Loses Contact with Satellite - Environmental Defense Fund"
    url: "https://www.edf.org/media/methanesat-loses-contact-satellite"
  - title: "MethaneSAT Releases First Global Assessment of Oil and Gas Climate Pollution - Inside Climate News"
    url: "https://insideclimatenews.org/news/06022026/methanesat-climate-pollution-global-assessment/"
  - title: "Proposed Rule: Reconsideration of the Greenhouse Gas Reporting Program, fact sheet (September 2025) - US EPA"
    url: "https://www.epa.gov/system/files/documents/2025-09/reconsideration-of-ghgrp-proposal-fact-sheet.pdf"
  - title: "General Fact Sheet, October 2026 Oil and Natural Gas Reconsideration Proposal - US EPA"
    url: "https://www.epa.gov/system/files/documents/2026-10/generalfactsheet_o-g_recon2_nprm.pdf"
  - title: "EPA VOC and Methane Standards for Oil and Gas Facilities, regulatory tracker - Harvard Environmental and Energy Law Program"
    url: "https://eelp.law.harvard.edu/tracker/epa-voc-and-methane-standards-for-oil-and-gas-facilities-2/"
  - title: "Super Emitter Program webinar slide deck - US EPA"
    url: "https://www.epa.gov/system/files/documents/2024-07/superemiiterprogramwebinarslidedeck-508.pdf"
---

In September 2024 a satellite called MethaneSAT passed over the Midland Basin in west Texas and counted fourteen methane plumes, each leaking between half a tonne and fifteen tonnes an hour. Added up, the point sources it could see came to 87.8 tonnes an hour. It passed over again the next day and the same sum came to 16.3.

Same basin, same instrument, twenty-four hours apart, a factor of five. That pair of numbers sits in a paper published this year in *Atmospheric Chemistry and Physics*, written out of an archive that stops on 20 June 2025 — the day the satellite lost power and never answered again. It had been in orbit fifteen and a half months.

I went into this expecting a story about a lost spacecraft, and the loss turns out to be almost a side issue. The more interesting problem is that the instrument could never see most of what it was sent up to find, and neither can anything else now flying.


<figure class="fig stats cols-4"><div class="stat"><div class="sv">25 kg/h</div><div class="sl mono">half the mass sits below this</div><div class="sn">US oil and gas, 2021</div></div><div class="stat"><div class="sv">1,300 kg/h</div><div class="sl mono">MethaneSAT&#x27;s average plume detection limit</div><div class="sn">165 plumes, ~40 acquisitions</div></div><div class="stat"><div class="sv">87.8 → 16.3 t/h</div><div class="sl mono">Midland point-source total, consecutive days</div><div class="sn">September 2024</div></div><div class="stat"><div class="sv">100 kg/h</div><div class="sl mono">the threshold EPA proposes to stop acting on</div><div class="sn">Super Emitter Program</div></div></figure>


## The shape of the thing

Methane emissions from oil and gas are usually described with the word *leak*, which suggests a hole of some definite size. The useful question is how the total mass is distributed across hole sizes, and the most careful answer I found comes from James Williams and colleagues at the Environmental Defense Fund, published in February 2025. They pooled 1,901 facility-level measurements from sixteen earlier studies — mostly ground-based mobile labs doing tracer release and Gaussian plume work, the kind of survey that can resolve single-digit kilograms an hour — and scaled them across national activity data for roughly 674,000 facilities.

Their estimate for the continental United States in 2021 is 14.6 teragrams a year, with a 95% interval of 12.7 to 16.8. The distribution underneath it is the part worth staring at. The cumulative halfway point — the rate below which half of all the escaping methane originates — is **25 kilograms an hour**, with an interval of 19 to 33. More than 99.9% of those 674,000 facilities emit below 100 kg/h, and between them they account for about 70% of the mass.


<figure class="fig bars"><figcaption class="mono">Share of US oil and gas methane emissions, by source rate</figcaption><div class="rows"><div class="brow"><div class="blabel">1–100 kg/h</div><div class="btrack"><div class="bfill" style="width:100.00%" title="1–100 kg/h · 68%"></div></div><div class="bval mono">68%</div></div><div class="brow"><div class="blabel">100–1,000 kg/h</div><div class="btrack"><div class="bfill" style="width:32.35%" title="100–1,000 kg/h · 22%"></div></div><div class="bval mono">22%</div></div><div class="brow"><div class="blabel">Above 1,000 kg/h</div><div class="btrack"><div class="bfill" style="width:8.82%" title="Above 1,000 kg/h · about 6%"></div></div><div class="bval mono">about 6%</div></div><div class="brow"><div class="blabel">Above MethaneSAT&#x27;s average detection limit</div><div class="btrack"><div class="bfill unk" style="width:100%" title="Above MethaneSAT&#x27;s average detection limit · never published as a fraction"></div></div><div class="bval mono muted">never published as a fraction</div></div></div></figure>


Set that against what a methane-imaging satellite can resolve. The MethaneSAT point-source paper puts its minimum detectable rate at around 500 kg/h over a bright surface in low wind, and — more honestly — gives the peak of the histogram for 165 quality-controlled plumes as about 1,300 kg/h. So a plume-finding satellite is fishing in the band that holds something like six per cent of the mass, and even then only the brighter days of it. The bands in that chart don't quite sum to a hundred, which is itself a reminder that the bottom of this distribution is estimated rather than counted.

## Which is exactly why it was built the other way

The thing I had wrong going in was that MethaneSAT was a plume-hunting satellite. It wasn't, principally. Its design answer to the problem above was to stop looking for plumes and measure the whole column: invert the methane enhancement across a scene into a flux field at about four kilometres on a side, and recover the diffuse emissions that no individual plume detector will ever see.

That product exists, and the results are large. A preprint from the MethaneSAT team covering six observation regions — Permian, San Joaquin, Eagle Ford, two stretches of the Amu Darya, and the Zagros Foldbelt — puts Permian oil and gas emissions at 408 tonnes an hour, with a 95% interval of 303 to 516, roughly four times the gridded EPA inventory for the same area, and about ten times it for Reeves County, Texas. Loss rates as a share of marketed gas come out at 2.6% in the Permian, 2.4% in the Eagle Ford, 12.1% in San Joaquin and 18.6% in the Zagros. A broader assessment released in February, covering 45 regions and about half the world's onshore production, reported basins averaging some 50% above official figures.

So the organisation that built the satellite also published the paper showing that most of the mass hides below any plume threshold, and built the satellite to measure that part. The engineering and the epidemiology line up, which is more than you can usually say. Then the spacecraft died, and with it, as Steven Hamburg put it when asked about a replacement, any ability to watch the number change over time.

## The clock nobody is reading

There is a second axis, and I think it is the one being quietly skipped.

An overpass measures a rate. An inventory is a mass per year. Converting one into the other requires knowing how long the thing you saw was running, and almost nothing in this literature measures duration. Daniel Cusworth and colleagues went after it directly: Carbon Mapper flew the New Mexico Permian repeatedly between 30 April and 17 May 2024, found more than 500 sources above 100 kg/h, and saw about 300 of them on more than one day.

Summing individual events by their observed durations gives 5.98 to 14.7 gigagrams of methane for the campaign. Taking basin-average snapshots and extrapolating gives 12.7 ± 0.92. The snapshot answer sits inside the event-resolved range — which is reassuring — but the range spans a factor of 2.5, and that factor is the whole uncertainty in turning instantaneous rates into annual numbers. Eighteen sources ran the entire campaign. Most events lasted at least two hours, which is long enough to be caught and short enough that catching it tells you very little about the year.

That paper also reports super-emitters accounting for about 50% of total emissions in that basin, 37 to 73%. Which does not sit comfortably beside a national estimate of 70% *below* 100 kg/h. Both can be defensible — the New Mexico Permian is an extreme basin, and Williams's own figures show Anadarko and Bakken nearer 60% — but two careful 2025–26 papers with an author in common put the super-emitter share at roughly 30% and roughly 50% of the mass, and I cannot reconcile them from what is published.

## What the aerial surveys do about the invisible part

The number most often quoted against the US inventory comes from Evan Sherwin and colleagues: 986,238 well-site measurements over about 1,150 hours of flying across six regions, giving a weighted average loss rate of 2.95% of gas production, against the EPA's 1.01%. Roughly three times the inventory, and the figure has been repeated ever since.

Read the methods and it is a composite. The aerial instruments have a floor — in the New Mexico Permian, the lowest detection was 5.9 kg/h and the transition point was 24.4. Measured plumes above that point are joined to a **component-level simulation** below it, run over a thousand Monte Carlo realisations, with the join chosen to avoid double counting. The authors report that aerially measured emissions average 74% of their estimated total. So about a quarter of the most-cited empirical refutation of the national inventory is a model, and the model is calibrated on the same sort of component data the inventory is built from.

That is not a gotcha. There is no other way to do it: you cannot fly an aircraft low enough to see a 5-kilogram-an-hour leak across 29% of national gas production. It just means the headline ratio is a measurement of the top of the distribution plus a simulation of the bottom, and the bottom is where half the mass lives.

## The threshold being removed

While all of this was being worked out, the regulatory apparatus built to use it has been coming apart, and the dates are tight enough to be worth laying out.

The 2024 oil and gas standards included a **Super Emitter Program**, which set a threshold of exactly 100 kg/h: certified third parties using EPA-approved remote sensing could file a notification, after which an operator had five days to begin investigating and fifteen to report. It is the one piece of US rulemaking that takes satellite and aircraft detections and converts them into an obligation. On 29 October 2026, EPA proposed rescinding it, on the grounds of legal concerns and that operators already have timely information. Comments close this month.

Meanwhile the inventory itself is being switched off. Congress disapproved the Waste Emissions Charge rule in early 2025; July's budget act moved the charge's start to emissions reported for calendar year 2034. In September 2025 EPA proposed suspending subpart W reporting — onshore and offshore production, processing, gathering and boosting, transmission, storage, LNG — until reporting year 2034, dropping gas distribution after 2024, and saving an estimated $256 million a year. That proposal is not final, but in October 2026 EPA pushed the next reporting deadline from 30 October 2026 to 10 March 2027, explicitly to give filers room in case it proceeds.


<aside class="fig note"><span class="mono">Note</span><p>Several things here are softer than I would like. The MethaneSAT global assessment has not been peer reviewed and reports one intensity figure per basin without an uncertainty range; the basin-level flux work is a preprint, and its own comparisons are not temporally matched to the annual inventories it beats. I could not reach the Nature Communications duration paper itself and am working from its abstract via the Berkeley Lab record. Two trackers give the comment deadline for the October proposal as 16 and 18 December respectively, and I could not resolve which.</p></aside>


What I would actually want is unglamorous and does not need a new spacecraft: the duration distribution. Not more detections, not a lower floor, but how long a given source runs once it starts — measured often enough, in enough basins, to put an error bar on the step from tonnes per hour to tonnes per year. Every number in this entire argument passes through that conversion, and the only study I can find that measures it directly covers seventeen days in one basin.

The satellites are the part people mourn. The clock is the part nobody built.
