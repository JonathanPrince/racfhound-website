---
layout: default
title: RACFHound
description: Mainframe RACF security analysis and attack path visualization for BloodHound
---

<section class="hero">
  <div class="container">
    <div class="hero-inner">
      <div class="hero-copy">
        <p class="hero-eyebrow">Mainframe Security Analysis</p>
        <h1>RACF<span>hound</span></h1>
        <p class="hero-desc">
          Parse RACF database unloads, model the access control graph, and visualize attack paths in BloodHound.
        </p>
        <div class="btn-group">
          <a href="/docs/" class="btn btn-primary">Get Started</a>
          <a href="https://github.com/JonathanPrince/racfhound" class="btn btn-secondary" target="_blank" rel="noopener">GitHub</a>
        </div>
      </div>
      <div class="hero-image">
        <img src="/assets/images/raccoon-hero.png" alt="RACFHound mascot — a raccoon detective examining a graph">
      </div>
    </div>
  </div>
</section>

<section class="features">
  <div class="container">
    <h2>What it does</h2>
    <div class="features-grid">
      <div class="feature-card">
        <div class="feature-icon">⬡</div>
        <h3>IRRDBU00 Parsing</h3>
        <p>Reads native RACF database unloads via <code>mfpandas</code> into structured DataFrames — no RACF tooling required on the analyst workstation.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">⬡</div>
        <h3>Graph Model</h3>
        <p>Transforms users, groups, datasets, and general resources into a typed node/edge graph: <code>RACFUser</code>, <code>RACFGroup</code>, <code>RACFDataset</code>, and more.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">⬡</div>
        <h3>BloodHound Export</h3>
        <p>Uploads the graph via the BloodHound OpenGraph API. Run pre-built Cypher queries to find privilege escalation paths instantly.</p>
      </div>
      <div class="feature-card">
        <div class="feature-icon">⬡</div>
        <h3>Attack Path Queries</h3>
        <p>Ships with saved queries covering APF write, surrogate chains, group-scoped SPECIAL, PROCLIB abuse, and world-readable UACC misconfigurations.</p>
      </div>
    </div>
  </div>
</section>

<section style="padding: 3rem 0; border-top: 1px solid var(--border);">
  <div class="container">
    <h2 style="border:none; text-align:center; margin-bottom:1.5rem;">Quick start</h2>
    <pre><code class="language-bash"># Install
pip install racfhound

# Export an IRRDBU00 unload to BloodHound
racfhound export --unload /path/to/irrdbu00.dat \
                 --url https://your-bloodhound-host \
                 --token YOUR_API_TOKEN</code></pre>
    <p style="text-align:center; margin-top:1.5rem;">
      <a href="/docs/installation/" class="btn btn-secondary">Full installation guide →</a>
    </p>
  </div>
</section>
