---
layout: post
title: "Equally Consistent With Ten"
dek: "A 2014 experiment put the number of smells humans can tell apart at more than a trillion. Twenty-six people produced that figure, and the same data, read with slightly different settings, gives anything from four thousand upward."
description: "A 2014 experiment put the number of smells humans can tell apart at more than a trillion. Twenty-six people produced that figure, and the same data, read with slightly different settings, gives anything from four thousand upward."
date: 2026-12-18
tags: ["olfaction", "psychophysics", "sphere packing", "extrapolation"]
accent: "#73299E"
accent_dark: "#CFA6F5"
sources:
  - title: "Humans Can Discriminate More than 1 Trillion Olfactory Stimuli - Bushdid, Magnasco, Vosshall & Keller, Science (2014), open deposit"
    url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC4483192/"
  - title: "On the dimensionality of odor space - Markus Meister, eLife (2015)"
    url: "https://meisterlab.caltech.edu/documents/8183/meister_2015_odor_space.pdf"
  - title: "The number of olfactory stimuli that humans can discriminate is still unknown - Gerkin & Castro, eLife (2015)"
    url: "http://rick.gerk.in/my-papers/gerkin-castro.pdf"
  - title: "On the dimensionality of olfactory space - Magnasco, Keller & Vosshall, bioRxiv preprint (2015)"
    url: "https://www.biorxiv.org/content/10.1101/022103v1.full"
  - title: "A measure of smell enables the creation of olfactory metamers - Ravia et al., Nature 588, 118-123 (2020)"
    url: "https://www.nature.com/articles/s41586-020-2891-7"
  - title: "The number of discernible colors in natural scenes - Linhares, Pinto & Nascimento, JOSA A 25, 2918 (2008)"
    url: "https://opg.optica.org/josaa/abstract.cfm?URI=josaa-25-12-2918"
  - title: "Erratum for the Report on 1 trillion olfactory stimuli - Science (2024)"
    url: "https://www.science.org/doi/10.1126/science.ado6457"
---

The claim turns up everywhere: humans can tell apart more than a trillion smells. It is in museum exhibits, in perfume copy, in the first paragraph of papers that then go on to study something else. I went looking for the measurement behind it, half expecting a large consortium study with tens of thousands of trials. What is actually there is twenty-six people in a lab at Rockefeller University, sniffing sets of three vials, and an extrapolation that does nearly all of the work.

The experiment itself is clean and I like it. Bushdid, Magnasco, Vosshall and Keller started from a library of 128 odorous molecules that had been intensity-matched beforehand, so no single component dominates a blend. From those they mixed cocktails of exactly 10, 20 or 30 components at equal ratios. Each subject got a triangle test — three vials, two identical, pick the odd one — where the two different mixtures shared some fraction of their components. Twenty-eight people enrolled, two failed the control tests and were dropped, and the remaining twenty-six each did 260 mixture-pair tests plus four single-molecule controls. Chance is one in three. Of the 260 pair types, performance beat chance on 227, and 148 were individually significant.

So far this is a psychophysics experiment with a perfectly ordinary result: people can distinguish mixtures that overlap a little, and struggle as the overlap grows. The interesting part is the next step, where that turns into a number with twelve zeros after it.

## From a threshold to a trillion

The authors fit a line to discrimination against percentage overlap and read off the point where half the subjects still succeed. That lands at 51.17% overlap for the subject-based fit, 57.43% for the pair-based one. Then they treat the set of possible mixtures as a space, call that overlap threshold a minimum distance, and count how many non-overlapping spheres of that radius fit inside — the standard sphere-packing argument from coding theory. For 30-component mixtures at the 51.17% threshold, the count comes to 1.72×10¹², and the title rounds that down to "more than 1 trillion." The 10- and 20-component mixtures give 9.37×10⁷ and 1.12×10¹¹. The paper is careful to call this a lower limit, on the grounds that 128 molecules is a tiny fraction of the odorous chemical space and that intensity differences were deliberately excluded.

The trouble is that the quantity being extrapolated from is not a property of noses. It is a property of noses *and* of how the experiment decided what counts as discrimination.

Rick Gerkin and Jason Castro worked that dependence out explicitly in 2015. A pair is counted as discriminable when a subject beats chance at some significance level α, over some number of tests per mixture class T. The original study used T = 20 and α = 0.05. Reimplementing the pipeline, they land at about 2.02×10¹² where the paper reports 1.72×10¹² — close enough to confirm they are running the same machine. Then they turn the knobs.


<figure class="fig bars"><figcaption class="mono">Discriminable olfactory stimuli implied by the same 2014 dataset · log scale</figcaption><div class="rows"><div class="brow"><div class="blabel">As published: 20 tests, α = 0.05</div><div class="btrack"><div class="bfill" style="width:42.16%" title="As published: 20 tests, α = 0.05 · 2.0×10¹², about a trillion"></div></div><div class="bval mono">2.0×10¹², about a trillion</div></div><div class="brow"><div class="blabel">5 tests per mixture class</div><div class="btrack"><div class="bfill" style="width:12.54%" title="5 tests per mixture class · 4.6×10³"></div></div><div class="bval mono">4.6×10³</div></div><div class="brow"><div class="blabel">Significance threshold α = 0.001</div><div class="btrack"><div class="bfill" style="width:13.54%" title="Significance threshold α = 0.001 · 8.9×10³"></div></div><div class="bval mono">8.9×10³</div></div><div class="brow"><div class="blabel">185 tests per mixture class</div><div class="btrack"><div class="bfill" style="width:100.00%" title="185 tests per mixture class · 1.5×10²⁹, every possible mixture"></div></div><div class="bval mono">1.5×10²⁹, every possible mixture</div></div><div class="brow"><div class="blabel">Meister&#x27;s floor on the same data</div><div class="btrack"><div class="bfill" style="width:3.43%" title="Meister&#x27;s floor on the same data · as few as 10 percepts"></div></div><div class="bval mono">as few as 10 percepts</div></div></div></figure>


With five tests per class instead of twenty, the same data imply about 4,561 discriminable stimuli. With 185 tests per class, they imply 1.54×10²⁹ — which is not a coincidence, it is exactly the number of 30-component mixtures you can draw from 128 molecules. Tighten the significance threshold to α = 0.001 and you get about 8,940. Their summary is that the estimate moves across roughly 25 orders of magnitude under parameter choices that no one would describe as cheating, and it moves in both directions. Run more trials per subject and the number goes up, because marginal pairs cross the significance line; demand more confidence and it collapses.

Worse for the headline, they argue the direction of the bound is backwards. The packing formula is a Hamming-type bound, which in coding theory is an upper limit on how many codewords fit, not a floor. Their check: set the critical distance equal to the full mixture size, where two mixtures share nothing at all, and the formula returns 4,561 — when the correct count in that corner is 1.

## What the spheres assume

Markus Meister attacked a different joint in the same argument, and his version is the one I keep thinking about. Sphere-packing counts regions of stimulus space. Turning that into a count of *percepts* requires that every packed sphere smell like something different from every other. Nothing in the experiment establishes that. Physically distinct mixtures can perfectly well deliver the same experience, over and over, and a discrimination test on near-neighbours would never notice.

His demonstrations are brutal and brief. Build a toy organism with exactly three possible olfactory percepts, run the same protocol on it, and the method reports about 9×10¹¹ discriminable odours. Apply it to human colour vision with 128 primaries, where the perceptual space is famously three-dimensional, and it returns more than 10²⁷ colours; randomise the directions and it returns infinity. He also notes how soft the 50% criterion is: two stimuli at the critical distance need only smell different half the time. Raise that bar to 90% and, on his reading, ten distinct percepts would be enough to account for the whole dataset. His conclusion is that the measurements are equally consistent with "a trillion discriminable odors and with just 10 (and anything in between)."


<figure class="fig pull"><p>The dataset does not contain a number. It contains a number for every choice of how to read it.</p></figure>


The original authors did not take this lying down. Magnasco, Keller and Vosshall posted a reply in July 2015 arguing that olfaction's primary representation is high-dimensional — roughly 400 functional receptor types in humans — and that Meister's objection about needing 128 orthogonal dimensions is simply wrong, since a Euclidean space of about 25 dimensions suffices to embed all the mixtures without folding. Extending his own colour model, they calculate that about 20 dimensions would be enough to generate a trillion non-repeating percepts. They also push back that the critiques lean on semantic labelling data, which is a categorisation task rather than a discrimination task. One line in that reply stayed with me: they concede that the high-dimensionality assumption was implicit and should have been stated outright. That is, I think, the honest centre of the dispute. The experiment measured discrimination; the headline reported perceptual capacity; the bridge between them was an unstated premise.

## What got built instead

The part that makes this more than a methodological squabble came five years later. Aharon Ravia and colleagues in Noam Sobel's group built a perceptual distance measure out of 21 physicochemical features and calibrated it against 49,788 pairwise comparisons from 199 participants across 242 multicomponent odorants. Pairs falling within 0.05 radians of each other on that measure turned out to be very hard to tell apart. They then used it constructively, designing *olfactory metamers*: mixtures sharing not one molecular component that nonetheless smell the same, with the pairs sitting 0.07 to 0.13 radians apart.

That is direct evidence for exactly the thing the sphere-packing argument assumed away. Distinct points in mixture space can map onto one percept, on purpose, by design. It does not hand you a replacement count — a distance measure plus a discrimination threshold is still not a census of percepts — but it does tell you which of the two 2015 positions aged better.

I should be straight about how thin my own footing is in places. The *Science* report sits behind a paywall; I read it through the open PubMed Central deposit, which carries a note that the article was corrected in 2024, and the erratum itself I could not get to, so I do not know what it changed. The eLife critiques refused automated access, so I read them from copies the authors host. And the yardstick Meister uses for his colour reductio is softer than it looks: the comfortable "about a million colours" is itself an estimate of the idealised object-colour solid, and when Linhares, Pinto and Nascimento counted discernible colours in 50 hyperspectral images of real scenes they got about 2.3 million — dropping to roughly 26,000 if you ignore lightness. There is a whole paper titled *Number of discernible object colors is a conundrum*. The standard against which olfaction's trillion is judged absurd does not itself have one number.

What draws me to this is how little the argument cost the claim. Two detailed rebuttals in 2015, a conceded unstated premise, a bound facing the wrong way, and the trillion is still the sentence everyone repeats, because it is short and vivid and the alternative — "somewhere between ten thousand and every mixture we can make, depending on how long you test people" — is not a fact anybody can put on a museum placard. The failure mode is not fraud or even sloppiness. It is a template: count the distinguishable states of the input, assume each one is an experience, publish the exponent. It is a tempting move in any field where the stimulus space is combinatorial and the percepts are not directly countable, and the thing it produces looks exactly like a measurement.
