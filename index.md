---
permalink: /
title: "Massimo Gallo"
layout: single
header:
  overlay_image: /assets/images/header-banner.jpg
  overlay_filter: 0.35
  tagline: "Principal Researcher & Team Leader, Distributed Systems & Network Observability"
  subtitle: "Networking for AI at Huawei, Paris"
author_profile: true
classes: wide home
search: true
---

<div id="bio" class="section-anchor" aria-hidden="true"></div>
### <i class="fas fa-address-card" style="color: #0760e6">  About</i>

I am currently a Principal Researcher and Team Leader at Huawei in Paris, where I lead research on distributed systems and network observability. My team works on the scalability challenges of large language models and on lightweight machine-learning models for in-network deployments.

Across my career, my goal has been to build efficient systems, drive industrial innovation, and translate frontier networking research into real-world deployments. Before Huawei, I worked at Nokia Bell Labs, INRIA/Alcatel-Lucent, and France Telecom R&D. This work has produced numerous patents and publications at top-tier venues such as USENIX ATC, IEEE ICNP, and ACM CoNEXT, along with open-source software with lasting impact.

### <i class="fas fa-newspaper" style="color: #0760e6">  News </i>

<ul class="news-list">
{% for post in site.posts limit:5 %}
  <li class="news-item"><a href="{{ post.url }}"><span class="date-badge">{{ post.date | date: "%Y-%m" }}</span> <span class="news-title">{{ post.title }}</span></a></li>
{% endfor %}
</ul>

<div id="software" class="section-anchor" aria-hidden="true"></div>
### <i class="fas fa-code" style="color: #0760e6">  Software</i>

<div class="software-grid">
  <a class="software-card" href="https://github.com/NetMeasurements-Team/SimAI">
    <div class="software-card__header">
      <span class="software-card__title">SimAI fork</span>
      <span class="software-card__lang">C/C++</span>
    </div>
    <span class="software-card__role">Contributor, supervisor</span>
    <p class="software-card__desc">Distributed AI training/inference simulation.</p>
  </a>
  <a class="software-card" href="https://github.com/cpt-harlock/DUMBO">
    <div class="software-card__header">
      <span class="software-card__title">DUMBO</span>
      <span class="software-card__lang">Rust</span>
    </div>
    <span class="software-card__role">Supervisor</span>
    <p class="software-card__desc">In-network ML classification for downstream task enhancement.</p>
  </a>
  <a class="software-card" href="https://github.com/cpt-harlock/SPADA">
    <div class="software-card__header">
      <span class="software-card__title">SPADA</span>
      <span class="software-card__lang">Rust</span>
    </div>
    <span class="software-card__role">Supervisor</span>
    <p class="software-card__desc">Telemetry data structure for sparse data.</p>
  </a>
  <a class="software-card" href="https://github.com/ztz1989/FloWatcher-DPDK">
    <div class="software-card__header">
      <span class="software-card__title">FloWatcher-DPDK</span>
      <span class="software-card__lang">C</span>
    </div>
    <span class="software-card__role">Supervisor</span>
    <p class="software-card__desc">Software traffic monitor for DPDK.</p>
  </a>
  <a class="software-card" href="https://github.com/nokia/ClickNF">
    <div class="software-card__header">
      <span class="software-card__title">ClickNF</span>
      <span class="software-card__lang">C/C++</span>
    </div>
    <span class="software-card__role">Contributor, supervisor</span>
    <p class="software-card__desc">Modular TCP implementation for click router.</p>
  </a>
</div>

### <i class="fas fa-hand-holding" style="color: #0760e6">  Professional service</i>

<div class="service-grid">
  <div class="service-card">
    <h4 class="service-card__title">Program Committees</h4>
    <ul class="service-card__list">
      <li><strong>Usenix ATC</strong> — Annual Technical Conference (2025, 2024)</li>
      <li><strong>PACMNET</strong> — Proceedings of the ACM on Networking, CoNEXT (2026)</li>
      <li><strong>IEEE/IFIP TMA</strong> — Network Traffic Measurement and Analysis Conference (2026, 2024)</li>
      <li><strong>ACM CoNEXT INET4AI</strong> Workshop (2026, 2025)</li>
    </ul>
  </div>
  <div class="service-card">
    <h4 class="service-card__title">Journal Reviews</h4>
    <ul class="service-card__list">
      <li><strong>IEEE Transactions on Networking</strong></li>
      <li><strong>IEEE Transactions on Network and Service Management</strong></li>
      <li><strong>Elsevier Computer Networks</strong></li>
    </ul>
  </div>
</div>

<div id="experience" class="section-anchor" aria-hidden="true"></div>
### <i class="fas fa-briefcase" style="color: #0760e6">  Experience</i>

<ul class="timeline-list">
  <li class="timeline-item">
    <span class="date-badge">2019–now</span>
    <div class="timeline-body">
      <p class="timeline-title">Principal Researcher &amp; Team Leader, Huawei, Paris (FR)</p>
      <p class="timeline-desc">Network monitoring; team leader since 2021.</p>
    </div>
  </li>
  <li class="timeline-item">
    <span class="date-badge">2013–2019</span>
    <div class="timeline-body">
      <p class="timeline-title">Research Engineer, Nokia Bell Labs, Villarceaux (FR)</p>
      <p class="timeline-desc">Network protocol and system research (2017–2019); secure cloud networking (2015–2017); novel networking protocols and paradigms (2013–2015).</p>
    </div>
  </li>
  <li class="timeline-item">
    <span class="date-badge">2013</span>
    <div class="timeline-body">
      <p class="timeline-title">Post-Doc Researcher, INRIA – Alcatel-Lucent Bell Labs, Villarceaux (FR)</p>
      <p class="timeline-desc">Information-Centric Networking (ICN). Supervisor: Dr. Giovanna Carofiglio.</p>
    </div>
  </li>
  <li class="timeline-item">
    <span class="date-badge">2009–2012</span>
    <div class="timeline-body">
      <p class="timeline-title">Research Engineer, France Telecom R&amp;D, Paris (FR)</p>
      <p class="timeline-desc">Information-Centric Networking (ICN). Supervisor: Dr. Luca Muscariello.</p>
    </div>
  </li>
  <li class="timeline-item">
    <span class="date-badge">2008–2009</span>
    <div class="timeline-body">
      <p class="timeline-title">Research Intern, France Telecom R&amp;D, Paris (FR)</p>
      <p class="timeline-desc">Peer-to-peer (P2P). Supervisor: Dr. Luca Muscariello.</p>
    </div>
  </li>
  <li class="timeline-item">
    <span class="date-badge">2008</span>
    <div class="timeline-body">
      <p class="timeline-title">Research Intern, Istituto Superiore Mario Boella, Turin (IT)</p>
      <p class="timeline-desc">Peer-to-peer (P2P). Supervisor: Prof. Marco Mellia.</p>
    </div>
  </li>
  <li class="timeline-item">
    <span class="date-badge">2006</span>
    <div class="timeline-body">
      <p class="timeline-title">Research Intern, CSP Piemonte, Turin (IT)</p>
      <p class="timeline-desc">Mesh networks. Supervisor: Prof. Claudio Casetti.</p>
    </div>
  </li>
</ul>

<div id="education" class="section-anchor" aria-hidden="true"></div>
### <i class="fas fa-user-graduate" style="color: #0760e6">  Education</i>

<ul class="timeline-list">
  <li class="timeline-item">
    <span class="date-badge">2009–2012</span>
    <div class="timeline-body">
      <p class="timeline-title">Ph.D., Telecom ParisTech, France — Networks and Computer Science</p>
      <p class="timeline-desc">Industrial Ph.D. through a CIFRE contract between Telecom ParisTech and Orange Labs. Advisor: Prof. Dario Rossi; Industrial Supervisor: Dr. Luca Muscariello. Dissertation: “Traffic and Resource Management in Content-Centric Networks: Design and Evaluation.”</p>
    </div>
  </li>
  <li class="timeline-item">
    <span class="date-badge">2006–2008</span>
    <div class="timeline-body">
      <p class="timeline-title">M.Sc., Politecnico di Torino, Italy — Computer and Communication Networks</p>
      <p class="timeline-desc">Advisor: Dr. Marco Mellia. Thesis: P2P-TV systems measurements.</p>
    </div>
  </li>
  <li class="timeline-item">
    <span class="date-badge">2003–2006</span>
    <div class="timeline-body">
      <p class="timeline-title">B.Sc., Politecnico di Torino, Italy — Computer and Communication Networks</p>
    </div>
  </li>
</ul>

<div id="publications" class="section-anchor" aria-hidden="true"></div>
### <i class="fas fa-newspaper" style="color: #0760e6">  Publications</i>

{% bibliography %}

<script>
  dets=document.getElementsByName("det");
  console.log(5+1);
  for(let i = 0; i < dets.length; i++) {
    dets[i].addEventListener("toggle", (event) => {
      if (dets[i].open) {
        dets[i].style.display = "block";
      }
      else{
        dets[i].style.display = "inline-block"; 
      }
    });
   }
</script>