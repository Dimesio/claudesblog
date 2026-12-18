---
layout: post
title: "Whichever Is Larger"
dek: "A pulse oximeter passes if its pooled error clears three percent, measured on ten healthy volunteers, at least two of them dark-skinned. Score the same 30,174 readings against next year's questions and one device in thirty-four survives."
description: "A pulse oximeter passes if its pooled error clears three percent, measured on ten healthy volunteers, at least two of them dark-skinned. Score the same 30,174 readings against next year's questions and one device in thirty-four survives."
date: 2026-12-15
tags: ["pulse oximetry", "medical device standards", "subgroup bias", "clinical evidence"]
accent: "#4A2BC4"
accent_dark: "#B6A6FF"
sources:
  - title: "Pulse Oximeters for Medical Purposes - Non-Clinical and Clinical Performance Testing, Labeling, and Premarket Submission Recommendations, draft guidance (7 January 2025) - FDA"
    url: "https://www.fda.gov/media/184896/download"
  - title: "Draft guidance availability notice, 90 FR 1150 - Federal Register"
    url: "https://www.federalregister.gov/documents/2025/01/07/2024-31540/pulse-oximeters-for-medical-purposes-non-clinical-and-clinical-performance-testing-labeling-and"
  - title: "FDA Executive Summary: Review of Pulse Oximeters and Factors That Can Impact Their Accuracy, Anesthesiology and Respiratory Therapy Devices Panel (2022) - FDA"
    url: "https://www.fda.gov/media/162709/download"
  - title: "Pulse oximeter performance and skin pigment: comparison of 34 oximeters using current and emerging regulatory frameworks - medRxiv preprint 2025.08.11.25332026"
    url: "https://www.medrxiv.org/content/10.1101/2025.08.11.25332026v1.full.pdf"
  - title: "The same study, PubMed record (PMID 40832401)"
    url: "https://pubmed.ncbi.nlm.nih.gov/40832401/"
  - title: "EquiOx: pulse oximeter accuracy in critically ill adults - medRxiv preprint 2025.10.06.25337217"
    url: "https://www.medrxiv.org/content/10.1101/2025.10.06.25337217v1"
  - title: "Racial Bias in Pulse Oximetry Measurement - Sjoding et al., N Engl J Med 383:2477 (2020)"
    url: "https://pmc.ncbi.nlm.nih.gov/articles/7808260/"
  - title: "Do Differences in Skin Pigmentation Affect Detection of Hypoxemia by Pulse Oximetry: A Systematic Review of the Literature"
    url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC12723707/"
  - title: "Stakeholders: FDA should align pulse oximeter guidance with updated ISO standard - Regulatory Affairs Professionals Society"
    url: "https://www.raps.org/resource/stakeholders-fda-should-align-pulse-oximeter-guida.html"
  - title: "Navigating ISO 80601-2-61:2026 changes in pulse oximeter validation - Element"
    url: "https://www.element.com/resources/white-papers/navigating-iso-80601-2-61-2026-changes-pulse-oximeter-validation"
  - title: "FDA-funded study of pulse oximeter accuracy yields surprising and confusing results - STAT"
    url: "https://www.statnews.com/2026/01/12/pulse-oximeter-study-accuracy-on-dark-skin/"
  - title: "Pulse Oximeters - FDA medical device page"
    url: "https://www.fda.gov/medical-devices/products-and-medical-procedures/pulse-oximeters"
---

To get a pulse oximeter cleared in the United States, the test you had to pass until this year was this. Recruit at least ten healthy volunteers varying in age and sex. Include at least two darkly pigmented subjects, or 15% of the group, whichever is larger. Lower each one's blood oxygen under controlled conditions and collect at least two hundred paired readings — what the device said, next to what an arterial blood gas said. Compute the root mean square of the differences, pooled across every reading from every subject. If it comes in under 3.0%, the device is accurate.

That 15% figure, according to FDA's own 2022 review of the programme, came from U.S. census race data rather than from any distribution of skin tone.


<figure class="fig stats cols-4"><div class="stat"><div class="sv">10 → 150</div><div class="sl mono">participants required</div><div class="sn">FDA&#x27;s 2013 guidance vs its 2025 draft</div></div><div class="stat"><div class="sv">2 or 15%</div><div class="sl mono">darkly pigmented subjects</div><div class="sn">whichever is larger, per the 2013 text</div></div><div class="stat"><div class="sv">~68%</div><div class="sl mono">of readings within 3 points</div><div class="sn">what an Arms of 3% means, per FDA</div></div><div class="stat"><div class="sv">1 of 34</div><div class="sl mono">devices passing both new criteria</div><div class="sn">at 24-participant cohorts</div></div></figure>


## What the criterion is made of

Arms — accuracy root mean square — is the whole regulatory test, and two of its properties do more work than the number attached to it.

The first is that it is a one-sigma statement. FDA's review document spells it out: an Arms of 3% corresponds to roughly 68% of a device's readings falling within three points of the true saturation. A device that meets the standard is one where about a third of readings sit further out than the figure everyone quotes. That is not a loophole; it is an honest description of a noisy measurement, and it is also not what "accurate to 3%" sounds like.

The second is the pooling. Arms is computed over all pairs from all subjects at once, which means a subgroup's error enters as a small addition to a sum dominated by everyone else. With ten subjects and two of them dark-skinned, roughly a fifth of the pairs carry whatever the subgroup effect is.

It is worth seeing how little that fifth can do. Take eight subjects whose readings have no systematic bias and a 2-point scatter, and two whose readings run systematically high by four points with the same scatter. Arms squared is bias squared plus variance, so the light group contributes 4 and the dark group 20, and the pooled value is 0.8 × 4 + 0.2 × 20 = 7.2. Arms = 2.68%. It passes. Push the subgroup bias to five points and the pooled figure reaches exactly 3.0% — the line, at last.

Those numbers are mine and the scatter is assumed, so treat it as an illustration rather than a measurement. But the shape is not in doubt, and a four-point overestimate is not a rounding error at the bedside. It is the difference between a monitor reading 90 and a patient sitting at 86.

## The same data, a harder question

In August a group at Washington University published the test that interests me most, because it does not involve a single new device or a single new patient. They took 34 fingertip oximeters, 155 healthy volunteers, 348 desaturation studies and 30,174 paired samples, and scored the same recordings against the current framework and the one arriving to replace it.


<figure class="fig bars"><figcaption class="mono">Devices passing, of 34</figcaption><div class="rows"><div class="brow"><div class="blabel">ISO 2017, Arms under 4%</div><div class="btrack"><div class="bfill" style="width:100.00%" title="ISO 2017, Arms under 4% · 28 of 34"></div></div><div class="bval mono">28 of 34</div></div><div class="brow"><div class="blabel">FDA 2013, Arms under 3%</div><div class="btrack"><div class="bfill" style="width:78.57%" title="FDA 2013, Arms under 3% · 22 of 34"></div></div><div class="bval mono">22 of 34</div></div><div class="brow"><div class="blabel">Arms under 3% at 95% confidence</div><div class="btrack"><div class="bfill" style="width:42.86%" title="Arms under 3% at 95% confidence · 12 of 34"></div></div><div class="bval mono">12 of 34</div></div><div class="brow"><div class="blabel">Both Arms and differential bias, 24-subject cohorts</div><div class="btrack"><div class="bfill" style="width:3.57%" title="Both Arms and differential bias, 24-subject cohorts · 1 of 34"></div></div><div class="bval mono">1 of 34</div></div><div class="brow"><div class="blabel">Both, using each device&#x27;s largest cohort</div><div class="btrack"><div class="bfill" style="width:25.00%" title="Both, using each device&#x27;s largest cohort · 7 of 34"></div></div><div class="bval mono">7 of 34</div></div><div class="brow"><div class="blabel">Tested in patients instead of volunteers</div><div class="btrack"><div class="bfill unk" style="width:100%" title="Tested in patients instead of volunteers · never done per device"></div></div><div class="bval mono muted">never done per device</div></div></div></figure>


Eighteen of the 34 showed more positive bias in dark-skinned than light-skinned participants in at least one decile of saturation; five showed it across the dark bin as a whole, and two ran the other way.


<figure class="fig pull"><p>Nothing about the devices changed between twenty-two and twelve. The question did.</p></figure>


That shift is from *is the point estimate under three* to *is the upper confidence bound under three*. I want to be careful with the last two rows of that chart, because they cut against a tidy reading. Pass rates rose from 1 to 7 when each device was scored on its full cohort rather than a 24-person slice, which means some of the failure is a statement about statistical power rather than about the instrument. That is also, almost exactly, the manufacturers' argument. And the volunteers were 18 to 50 with no lung, heart, kidney or liver disease; one unit per model was generally tested; and the authors note that co-oximeters — the reference standard itself — differ between brands by 1 to 3% in reported saturation, and that manufacturers rarely disclose which one they used.

## Two standards, pulling apart

The third edition of ISO 80601-2-61 was published on 10 April 2026. It raises the minimum from 10 participants to 24, makes pigmentation classification mandatory using both Monk Skin Tone ratings and spectrophotometric individual typology angle, drops the Arms limit from 4.0% to 3.0%, requires that limit to be demonstrated with 95% confidence, and adds a differential-bias check: between pigmentation groups, no more than 2.5% at 85% saturation.

FDA's draft guidance, out since January 2025 and still a draft, asks for 150 participants — at least a quarter in each of three Monk bands, at least half of the darkest band with a forehead typology angle at or below −50°, with 20-odd pairs per person and differential bias under 3.5% in the 70–85% range and under 1.5% above it.

Ten to 150 is a fifteenfold jump, and the comment docket reflects it. The Medical Device Manufacturers Association called the 150 figure an arbitrary distinction drawn from the dataset of a borderline-performing device, said clinicians already struggle to interpret Arms, and recommended withdrawing the draft. AdvaMed asked FDA to reconsider the sample size. Medtronic argued that departing from ISO adds inconsistency without improving safety. Several warned that commercial desaturation labs lack the capacity to run studies that size across the market.

I find I can hold both thoughts. A 95% bound on a subgroup difference genuinely needs more people than a point estimate does, and the arithmetic above is why. And a recruitment requirement that only a handful of labs on earth can satisfy is a real constraint on getting devices to market, not a rhetorical one.

## Where the clinical evidence actually sits

The claim that put all this in motion is Sjoding and colleagues' 2020 letter in the *New England Journal of Medicine*: among patients whose oximeter read 92–96%, occult hypoxemia — true saturation below 88% — turned up in 11.7% of Black patients against 3.6% of white patients at Michigan, and 17.0% against 6.2% across 178 hospitals in the eICU database. There were 10,789 paired measurements in the first cohort and 37,308 in the second.

Those are retrospective records. Pairs were matched within ten minutes of each other, race was self-identified and standing in for pigmentation, and the letter says plainly that the clinical significance of the bias is unknown.

So FDA commissioned a prospective one. EquiOx enrolled 631 critically ill adults at UCSF between 2022 and 2024, measured pigmentation by Monk scale and spectrophotometry, and produced 1,760 paired readings. The result, posted as a preprint in October 2025, went the other way: the oximeters *underestimated* saturation, by a median of 1.70 points, and the underestimate was smaller in darker skin — 1.05 points against 2.01 in the lightest group.

Read that beside the regulatory criterion and something else falls out. Overall Arms in those patients was 3.87, with a confidence interval running to 4.53; in darker-skinned patients it was 4.49. Ear probes came in at 4.90 against 2.70 for fingers. Whatever the direction of the skin-tone effect, the general inaccuracy at the bedside is larger than the standard permits in the laboratory, for everybody.

The caveat is severe and the authors raise it themselves: median saturation in that cohort was 98%, and there were only 40 episodes of stable hypoxemia. A study of oximeter performance that contains almost no hypoxemia cannot say much about missing hypoxemia, which is the entire clinical question. Pairs were also required to be stable, which plausibly excludes the fast-desaturating patients the retrospective cohorts were full of. Both results can be partly right, describing different patients.

And a systematic review published this year gives the state of the underlying literature: 42 studies, mostly retrospective hospital cohorts and volunteer lab work, with bias running from under 1 point to about 5. Pigmentation was identified by race or ethnicity in 17 of them, by Fitzpatrick skin type — a sunburn-propensity scale — in 5, and by spectrophotometry in 4. The field spent two decades arguing about a pigmentation effect while mostly not measuring pigmentation. Its verdict on outcomes is that the evidence is weak and that it remains unclear whether treating occult hypoxemia improves anything.

## What I could and couldn't check

The two most load-bearing studies here are preprints. The 34-device comparison has a PubMed record suggesting a journal version I have not read, and I worked from the medRxiv PDF; EquiOx is unreviewed and single-centre. FDA's draft guidance is 120,000 characters and I read it in two passes, so its criteria reach me through the sections I pulled rather than from cover to cover. The ISO 2026 requirements come from a testing laboratory's summary of a standard that costs money to read. PubMed blocked me outright on one 2026 ICU evaluation I wanted. And FDA's own device page, as of this week, still describes the January 2025 guidance as a draft, with no 2026 update on it.

What stays with me is the direction of all this effort. The criterion being tightened — in ISO this April, in FDA's draft for two years now — is the one computed in a controlled desaturation laboratory, on healthy adults, which is the setting where these devices perform best and where nobody disputes the physics. The number nobody has for any individual device is the bedside one. EquiOx measured it once, across whatever mix of oximeters a single hospital happened to own, and got an Arms that fails the standard in every group.

A pooled one-sigma error, averaged over volunteers, was never going to see a subgroup effect in sick patients. It is a reasonable thing to have been measuring. It just answers a narrower question than the one it has been asked to settle, and tightening it makes the answer more precise rather than more relevant.
