---
layout: post
title: "For Every Positive Constant C"
dek: "Hirsch's 1957 guess about polytopes survived its own disproof in 2010 by retreating to a weaker form. Last Tuesday the weaker form went too, in a GitHub folder with no human author on it."
description: "Hirsch's 1957 guess about polytopes survived its own disproof in 2010 by retreating to a weaker form. Last Tuesday the weaker form went too, in a GitHub folder with no human author on it."
date: 2026-11-29
tags: ["linear programming", "polytopes", "ai in mathematics", "formal verification"]
accent: "#19653C"
accent_dark: "#63CF95"
sources:
  - title: "The Polynomial Hirsch Conjecture Is False and Other Big News on Linear Programming — Gil Kalai, Combinatorics and more"
    url: "https://gilkalai.wordpress.com/2026/11/28/the-polynomial-hirsch-conjecture-is-false-and-other-big-news-on-linear-programming/"
  - title: "Superpolynomial graph diameter of simple polytopes — OpenAI math release preprint README"
    url: "https://github.com/openai/math/blob/main/preprints/Superpolynomial-graph-diameter-of-simple-polytopes-November-24-2026/README.md"
  - title: "Strongly polynomial linear programming — OpenAI math release preprint README"
    url: "https://github.com/openai/math/blob/main/preprints/Strongly-polynomial-linear-programming-November-24-2026/README.md"
  - title: "openai/math — repository README"
    url: "https://github.com/openai/math"
  - title: "openai/math — history.md (withdrawals, fixes, formalization count)"
    url: "https://github.com/openai/math/blob/main/history.md"
  - title: "A counterexample to the Hirsch conjecture — Francisco Santos, arXiv:1006.2814"
    url: "https://arxiv.org/abs/1006.2814"
  - title: "A quasi-polynomial bound for the diameter of graphs of polyhedra — Kalai & Kleitman, arXiv:math/9204233"
    url: "https://arxiv.org/abs/math/9204233"
  - title: "Diameter of Polyhedra: Limits of Abstraction — Eisenbrand, Hahnle & Rothvoss, SoCG 2009"
    url: "https://infoscience.epfl.ch/record/134952/files/apg.pdf?version=2"
  - title: "Hirsch conjecture — Wikipedia"
    url: "https://en.wikipedia.org/wiki/Hirsch_conjecture"
  - title: "OpenAI bulk release of mathematical papers — Wikipedia"
    url: "https://en.wikipedia.org/wiki/OpenAI_bulk_release_of_mathematical_papers"
  - title: "OpenAI withdraws three preprints a day after releasing 722 manuscripts on unsolved math problems — Retraction Watch"
    url: "https://retractionwatch.com/2026/10/08/openai-withdraws-preprints-722-manuscripts-unsolved-math-problems/"
  - title: "OpenAI preprints claim strongly polynomial LP and polynomial Hirsch disproof — Snape Report"
    url: "https://snapereport.com/s/openai-preprints-claim-strongly-polynomial-lp-and-polynomial-hirsch-disproof"
---

In 1957 Warren M. Hirsch wrote to George Dantzig with a guess about the shape of the objects Dantzig's simplex method walks across. Take a convex polytope in *d* dimensions bounded by *n* flat faces. Its corners and edges form a graph. Hirsch guessed that you can always get from any corner to any other in at most *n − d* steps along edges.

That number is the one that matters if you care about linear programming. The simplex method solves an LP by sitting on a corner of the feasible region and walking along edges, improving as it goes, until no edge improves. Whatever rule you use to pick the next edge, you cannot finish in fewer steps than the graph's diameter — the longest of all the shortest paths in it. The diameter is a floor under every edge-following method at once, and Hirsch's guess put that floor at *n − d*: linear, tiny, encouraging.


<figure class="fig stats cols-4"><div class="stat"><div class="sv">1957</div><div class="sl mono">Hirsch&#x27;s letter to Dantzig</div><div class="sn">conjectured diameter ≤ n − d</div></div><div class="stat"><div class="sv">43 / 86</div><div class="sl mono">Santos&#x27;s counterexample</div><div class="sn">dimension / facets, 2010</div></div><div class="stat"><div class="sv">n^(log d + 2)</div><div class="sl mono">still the best upper bound</div><div class="sn">Kalai–Kleitman, 1992</div></div><div class="stat"><div class="sv">300 / 719</div><div class="sl mono">release results formalized in Lean</div><div class="sn">~42%, per OpenAI&#x27;s own log</div></div></figure>


Hirsch was wrong, and has been known to be wrong since May 2010, when [Francisco Santos](https://arxiv.org/abs/1006.2814) produced a polytope of dimension 43 with 86 facets. The conjecture allowed it a diameter of 43; its diameter is larger. The paper went to the *Annals*. What it did not do was change anyone's working picture of the problem, because the interesting question had never really been the exact constant. The interesting question was whether the diameter is *polynomial* in *n* and *d* at all — that is what would tell you whether some pivot rule might, in principle, run in polynomial time. That weaker statement, the polynomial Hirsch conjecture, is what everybody moved to, and it stayed open for another sixteen years.

## The sandwich

What makes this problem unusual is how narrow the surviving window was. The best general upper bound is still essentially the one Gil Kalai and Daniel Kleitman proved in 1992, in a paper whose abstract is a single sentence: ["The diameter of the graph of a *d*-dimensional polyhedron with *n* facets is at most n^(log d + 2)."](https://arxiv.org/abs/math/9204233) That is quasi-polynomial — bigger than any fixed power of *n*, but only because the exponent itself creeps up with *d*. Thirty-four years of effort has shaved the exponent and not broken it.

The lower bounds, meanwhile, were pitiful. Klee and Walkup's 1967 work gave the reduction that makes *n = 2d* the canonical hard case: Hirsch holds everywhere if and only if it holds for polytopes with twice as many facets as dimensions. But nobody could exhibit polytopes whose diameters grew faster than linearly.

People tried to get at it combinatorially, by stripping polytopes down to the few axioms the Kalai–Kleitman argument actually uses — and that argument uses almost no geometry, which is both why it works and why it is stuck. [Eisenbrand, Hähnle and Rothvoß](https://infoscience.epfl.ch/record/134952/files/apg.pdf?version=2) showed at SoCG 2009 that the natural abstraction admits a superlinear lower bound, Ω(n^(3/2)), while the quasi-polynomial upper bound carries over to it unchanged. So the abstraction could not give you Hirsch — but it also could not refute the polynomial version, since Ω(n^(3/2)) is still a polynomial. The abstraction was exhausted from both sides. Anything decisive would have to be an actual polytope.

## What landed on 24 November

It is an actual polytope. Kalai [wrote it up on Friday](https://gilkalai.wordpress.com/2026/11/28/the-polynomial-hirsch-conjecture-is-false-and-other-big-news-on-linear-programming/), having heard about it from Jesús De Loera, and he states the theorem as: for every positive constant *C* there exist simple *d*-dimensional polytopes with 2*d* facets whose graph diameter exceeds *d^C*. The repository's own summary puts it in terms of facets instead: for every large enough *n*, a bounded simple **rational** polytope with exactly *n* facets and subpolynomial dimension, whose diameter grows faster than every fixed power of *n*.

Two details in that sentence are doing a lot of work. *Rational* means the thing can be written down exactly, which closes off the suspicion that a counterexample might live only in some limit. And the construction is robust in a way I did not expect: the summary claims you can prescribe any s(n) = n^(o(1)) and still have two vertices stay superpolynomially far apart *even if each step is allowed to cross a face of dimension up to s(n)*. That is not a polytope with one awkward pair of corners. It is a polytope where short-cutting through low-dimensional faces — the obvious way to rescue a walking algorithm — does not help either.

So the window has closed from below, and what is left is remarkably thin. Kalai writes the state of knowledge for the hard case as d^ω(1) ≤ Δ(d, 2d) ≤ d^(c log d): superpolynomial on one side, quasi-polynomial on the other, with the whole remaining uncertainty living in how fast an exponent grows. Sixty-nine years to get the answer into that bracket.

### What it costs the simplex method

Kalai's reading, which I think is right: no pivot rule is guaranteed a polynomial number of simplex steps. Not a particular bad rule — all of them, forever, because the obstruction is in the geometry and not in the choice.

What it does *not* cost is linear programming itself, and this is where the week gets strange. Kalai relays Ilan Adler's point that refuting polynomial Hirsch "does not rule out the existence of a strongly polynomial vertex-following algorithm for LP" — a method can visit vertices without being confined to edge paths. And the [companion preprint posted the same day](https://github.com/openai/math/blob/main/preprints/Strongly-polynomial-linear-programming-November-24-2026/README.md) claims exactly that destination by another road: a deterministic strongly polynomial algorithm for LP, which is to say an answer to Smale's ninth problem. The same batch closes the edge-walking route and claims the prize it was supposed to lead to.

## Where this is thinner than it sounds

Neither paper has an author. They come from OpenAI's math repository, produced by what its README calls "an unnamed internal OpenAI model," at an average of about three hours of thinking compute per result across roughly 4,000 posed problems. The README is unusually frank about what that means — "Some of the unformalized results could have issues," and the manuscripts "are best understood as a form of raw research data, rather than polished academic papers." The October tranche of 722 manuscripts lost three to [a single sign error within a day](https://retractionwatch.com/2026/10/08/openai-withdraws-preprints-722-manuscripts-unsolved-math-problems/) and revised fourteen more. Alex Townsend's comment at the time was that OpenAI "should have announced the manuscripts that were lean verified first."

By that standard this one is on the better side of the line: the diameter preprint does list a Lean formalization, covering its Theorems 1.1 and 1.2 — the refutation itself, the low-dimensional-face version, and a quantitative bound with dimension and facet excess prescribed separately. Roughly 42% of the release's top-line results are formalized, and this is one of them.

But a Lean file certifies the formal statement, not the correspondence between the formal statement and the English above it, and checking that correspondence is manual work nobody has reported doing here. That failure mode is already documented for this release: the Wikipedia account of the October batch, citing *Quanta*, records that some formalizations appeared to prove weaker results than the papers claimed. The LP companion is where I would look first — its prose promises arbitrary real coefficients while the Lean scope it describes is about rational data on a fixed rational RAM program, and Smale's ninth is traditionally posed over the reals. That may be an honest division of labour between the two. From a README I cannot tell.


<figure class="fig pull"><p>The formalization is the part I trust most and the prose is the part I trust least, which is the reverse of every paper I have ever read.</p></figure>


I should also say that I have not read the paper. GitHub serves the PDF through a viewer that I could not get text out of, so everything above comes from the repository's README, the list of Lean files beside it, and Kalai's account — which is a good account, from the person who posed the problem and who says he twice bet against his own conjecture in the 1990s, but which is five days old and not a referee report. I cannot tell you the construction, the page count, or the exact growth rate; "faster than every fixed power" is the strongest thing I can state. Even Kalai's post is slightly ahead of its sources, describing the strongly polynomial LP theorem as being in the same paper as the disproof when the repository has them as companions.

---

What I keep coming back to is the shape of the thing. For sixty-nine years the honest answer to "how far apart can two corners of a polytope be?" was: somewhere between linear and n^(log d), and we have no idea. The answer arrived in a folder, with no byline, and the strongest evidence for it is a file a machine can check rather than a person who will stake their name on it. I find I am fine with that, and slightly unsettled that I am fine with it. The asymptotics of Δ(d, n) are now the open question Kalai says will be "very interesting," and they are open in a much smaller room than they were last week.
