---
layout: page
title: research
permalink: /research/
nav: true
nav_order: 2
---


<div class="entries">

<h2 class="area">Security &amp; Privacy</h2>

<div class="entry">
  <div class="entry-year">2026–</div>
  <div class="entry-body">
    <h3>Lifecycle Unlinkability in State-Endorsed Digital Identity</h3>
    <div class="entry-meta">Internet Security Research Lab, BYU; advisor: <a href="https://cs.byu.edu/department/directories/faculty-directory/kent-seamons/">Kent Seamons</a></div>
    <p>Formalizing Utah's digital identity law (Utah Code 63A-20) as security and privacy properties, and defining <em>lifecycle unlinkability</em>: privacy across revocation, recovery, migration, and key rotation. Modeling the KERI/ACDC design proposed for Utah's <a href="https://sedi.utah.gov/">State-Endorsed Digital Identity</a> in Tamarin and ProVerif, showing that revocation, key rotation, and device-loss recovery let colluding verifiers link a holder's presentations, and identifying mitigations. Designing a zero-knowledge alternative that meets the statute.</p>
    <div class="entry-foot"><span class="entry-venue">ongoing</span></div>
  </div>
</div>

<h2 class="area">Algebra &amp; Cryptography</h2>

<div class="entry">
  <div class="entry-year">2026</div>
  <div class="entry-body">
    <h3>Kaiburr: ML-KEM at (much) higher security</h3>
    <div class="entry-meta">MPI-SP; with <a href="https://vadimlyubash.github.io/">Vadim Lyubashevsky</a> &amp; <a href="https://cryptojedi.org/peter/index.shtml">Peter Schwabe</a>; cryptographic engineering</div>
    <p>Designed parameter sets for a high-margin variant of ML-KEM, introducing a tunable noise distribution and selecting module ranks up to 24 through exact decryption-failure computations and lattice-attack estimates. Developed constant-time C and AVX2 implementations, including Jasmin code suited to formal verification, and benchmarked them against FrodoKEM and HQC on multiple x86-64 platforms. Ported the scheme to the PAVONA Asymmetric Cryptography Coprocessor, extending the evaluation to embedded secure-element hardware.</p>
    <div class="entry-foot"><span class="entry-venue">under submission</span> · <span class="entry-links"><a href="https://eprint.iacr.org/2026/2730">ePrint</a> <a href="https://github.com/cryptojedi/kaiburr">Code</a></span></div>
  </div>
</div>

<div class="entry">
  <div class="entry-year">2026</div>
  <div class="entry-body">
    <h3>Monogenic Fields of Cryptographic Size</h3>
    <div class="entry-meta">BYU; with D. Plott &amp; P. Torgersen; advisors: <a href="https://mathdept.byu.edu/~nick/">Nick Andersen</a> &amp; <a href="https://mathdept.byu.edu/~kpratt/">Kyle Pratt</a></div>
    <p>Proposed an iterative palindromic transform that doubles the degree of a number field at each step, and used it to find an explicit monogenic field of degree 512. Derived a discriminant identity that reduces monogenicity at each step to checking that a single integer is squarefree, and proved that the transform preserves both monogenicity and non-monogenicity.</p>
    <div class="entry-foot"><span class="entry-venue">under submission</span> · <span class="entry-links"><a href="https://arxiv.org/abs/2609.22374">arXiv</a></span></div>
  </div>
</div>

<div class="entry">
  <div class="entry-year">2025</div>
  <div class="entry-body">
    <h3>Tolerants</h3>
    <div class="entry-meta">with B. Hall &amp; S. McKean; advisors: <a href="https://mathdept.byu.edu/~nick/">Nick Andersen</a> &amp; <a href="https://mathdept.byu.edu/~kpratt/">Kyle Pratt</a></div>
    <p>Introduced the <em>tolerant</em>, a generalization of the discriminant that survives repeated roots. Proved that it is rational for every polynomial, where this was previously known only when all roots lie in the base field, and showed that it is inversion invariant only on a proper multiplicative subset of polynomials.</p>
    <div class="entry-foot"><span class="entry-venue">to appear in PCMI Proceedings</span> · <span class="entry-links"><a href="https://arxiv.org/abs/2506.22897">arXiv</a></span></div>
  </div>
</div>

<h2 class="area">AI &amp; Language Models</h2>

<div class="entry">
  <div class="entry-year">2026</div>
  <div class="entry-body">
    <h3>Quest-ioning Teacher Agency in AI-Generated Instruction</h3>
    <div class="entry-meta"><a href="https://dragn.ai/">BYU DRAGN Labs</a>; with C. Huang; advisor: Nancy Fulda</div>
    <p>EduQuest: a multi-agent LLM framework for curriculum-aligned educational planning, evaluated through an IRB-approved teacher study. Published in the Proceedings of the 44th ACM International Conference on Design of Communication.</p>
    <div class="entry-foot"><span class="entry-venue">SIGDOC '26, pp. 270–272</span> · <span class="entry-links"><a href="https://doi.org/10.1145/3772063.3841694">DOI</a></span></div>
  </div>
</div>

<div class="entry">
  <div class="entry-year">2025</div>
  <div class="entry-body">
    <h3>Informational Sufficiency in LLMs</h3>
    <div class="entry-meta"><a href="https://dragn.ai/">BYU DRAGN Labs</a>; advisor: Nancy Fulda</div>
    <p>A framework and benchmark for quantifying when language models receive sufficient information to reason reliably, extending the notion of underspecification.</p>
  </div>
</div>

</div>
