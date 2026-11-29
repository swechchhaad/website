---
layout: page
title: projects
permalink: /projects/
nav: true
nav_order: 4
---


<p class="font-italic">These are personal and engineering projects for learning purposes only. For my research projects, papers, and code, please see the <a href="{{ '/research/' | relative_url }}">research page</a>.</p>

<div class="showcase">

<h2 class="area">Cryptography &amp; Security</h2>

<div class="show-item">
  <div class="show-label">C</div>
  <h3><a href="https://github.com/swechchhaad/mixnet">Lattice-Based Mixnet <span class="arrow">↗</span></a></h3>
  <p>Implemented a post-quantum mixnet with the full Module-LWE decrypt-and-shuffle logic from scratch in C, a cryptographic protocol for anonymous routing used in private messaging, online voting, and censorship-resistant communication.</p>
</div>

<div class="show-item">
  <div class="show-label">Python</div>
  <h3><a href="https://github.com/swechchhaad/lattice-based-accum">Lattice-Based Dynamic Accumulator <span class="arrow">↗</span></a></h3>
  <p>Implemented a post-quantum dynamic accumulator in Python, a cryptographic structure that enables privacy-preserving membership proofs used in anonymous credentials, revocation systems, and secure messaging. Supports additions, deletions, and witness updates under lattice-based hardness assumptions.</p>
</div>

<div class="show-item">
  <div class="show-label">Mentorship</div>
  <h3><a href="https://github.com/uunchaicrypto/pqmessenger">PQMessenger <span class="arrow">↗</span></a></h3>
  <p>Mentored a team of six to build a hybrid post-quantum messaging prototype using ML-KEM for key encapsulation and AES for symmetric encryption (the same architecture used in iMessage and Signal); advised on protocol layering, key exchange design, and cryptographic API usage. Built during the <a href="https://uunchai.org/">Uunchai</a> mentoring program; my mentee <a href="https://np.linkedin.com/in/slyther">Shrijan Poudel</a> and I wrote a paper on it.</p>
  <div class="show-more"><a href="{{ '/assets/pdf/pqmessenger.pdf' | relative_url }}" download>Read the paper (PDF)</a></div>
</div>

</div>
