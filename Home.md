<html>
<body>
<h1>RTT‑Inside: Current State &amp; Living Architecture 🧭📈</h1>
<h2>Purpose of This Page</h2>
<p>This page describes <strong>RTT‑Inside as it exists today</strong>.</p>
<p>It is not a historical record, a speculative roadmap, or a replacement for the Canon Scroll. Instead, it serves as a <strong>living architectural snapshot</strong>—a place for readers, developers, operators, and educators to understand:</p>
<p><strong>How to cite the Resonance Substrate Model (RSM):</strong></p>
<p>
  Loswin, A. W. (2026).
  <em>Resonance Substrate Model (RSM): Dimensional Substrate Framework for Multi‑Domain Analysis</em>
  (v1.0.0). Zenodo.
  <a href="https://doi.org/10.5281/zenodo.18227748">https://doi.org/10.5281/zenodo.18227748</a>
</p>
<ul>
<li>What is stable</li>
<li>What is evolving</li>
<li>How the system fits together</li>
<li>Where to engage safely and productively</li>
</ul>
<p>If you are new to RTT‑Inside, start here.</p>
<hr>
<h2>What RTT‑Inside Is (Today)</h2>
<p>RTT‑Inside is a <strong>resonance‑aware execution, validation, observability, and instruction framework</strong>.</p>
<p>It treats time, structure, and stability as first‑class operational concepts and enforces correctness through deterministic reference implementations, schema‑validated telemetry, and replay‑driven learning.</p>
<p>Unlike traditional systems where observability is passive, RTT‑Inside is designed so that <strong>telemetry teaches</strong>, <strong>validation enforces alignment</strong>, and <strong>replay builds mastery</strong>.</p>
<hr>
<h2>Architectural Snapshot</h2>
<p>RTT‑Inside is intentionally layered. Each layer has a clear contract and a defined role.</p>
<h3>Execution Layer</h3>
<p><strong>Purpose:</strong> Produce deterministic, reference‑aligned behavior.</p>
<ul>
<li>Rust reference engine (canonical truth)</li>
<li>Go mirror engine (operational deployment)</li>
<li>RTT‑Runner service (scenario execution + emission)</li>
</ul>
<p>Key properties:</p>
<ul>
<li>Deterministic update rules</li>
<li>Segment‑aware execution (v2)</li>
<li>Language‑agnostic behavior guarantees</li>
</ul>
<hr>
<h3>Validation &amp; Conformance Layer</h3>
<p><strong>Purpose:</strong> Prevent silent drift and enforce alignment.</p>
<ul>
<li>JSON Schemas (v1 and v2)</li>
<li>Reference test vectors</li>
<li>Node‑based validator CLI (<code>rtt‑validate</code>)</li>
<li>CI and runtime enforcement</li>
</ul>
<p>Key properties:</p>
<ul>
<li>Auto‑detects schema version</li>
<li>Validates numeric correctness, not just structure</li>
<li>Fails fast on divergence</li>
</ul>
<hr>
<h3>Observability Ingest Layer</h3>
<p><strong>Purpose:</strong> Capture telemetry without losing meaning.</p>
<ul>
<li>Grafana Alloy (logs + metrics ingest)</li>
<li>Prometheus (metrics)</li>
<li>Loki (structured session logs)</li>
</ul>
<p>Key properties:</p>
<ul>
<li>Stable labels (device, scenario, segment, operator)</li>
<li>Numeric fields promoted for fast queries</li>
<li>Segment labels treated as first‑class dimensions</li>
</ul>
<hr>
<h3>Analytics &amp; Visualization Layer</h3>
<p><strong>Purpose:</strong> Turn telemetry into insight and instruction.</p>
<ul>
<li>Grafana dashboards:
<ul>
<li>Mastery progression</li>
<li>Segment‑level anomaly heatmaps</li>
<li>Operational health</li>
</ul></li>
<li>QEB‑oriented curriculum views</li>
</ul>
<p>Key properties:</p>
<ul>
<li>Operator‑aware analytics</li>
<li>Segment‑scoped views</li>
<li>Severity‑weighted anomaly visualization</li>
</ul>
<hr>
<h3>Replay &amp; Instruction Layer</h3>
<p><strong>Purpose:</strong> Enable learning, review, and mastery.</p>
<ul>
<li>Replay APIs (session index, segment metadata)</li>
<li>Server‑Sent Events (time‑accurate streaming)</li>
<li>Web replay UI (timeline, overlays, controls)</li>
</ul>
<p>Key properties:</p>
<ul>
<li>Segment‑aware navigation</li>
<li>Anomaly overlays</li>
<li>Instructor‑ready review workflows</li>
</ul>
<hr>
<h3>Curriculum &amp; Mastery Layer</h3>
<p><strong>Purpose:</strong> Formalize skill progression.</p>
<ul>
<li>Operator identity (URN‑based)</li>
<li>Mastery ladder (numeric 0–30)</li>
<li>Anomaly taxonomy (typed + severity‑graded)</li>
<li>Promotion algorithm (score, anomaly, complexity aware)</li>
</ul>
<p>Key properties:</p>
<ul>
<li>Resistant to gaming</li>
<li>Slows naturally at higher mastery</li>
<li>Maps anomalies directly to training drills</li>
</ul>
<hr>
<h2>Canon vs Living vs Experimental</h2>
<p>RTT‑Inside distinguishes between <strong>what is stable</strong> and <strong>what is evolving</strong>.</p>

Category | Meaning | Examples
-- | -- | --
Canon | Stable, authoritative | Canon Scroll, Codex
Living | Actively evolving | Education ladder, dashboards
Experimental | Exploratory | Game previews, domain pilots


<p>This distinction is intentional and helps contributors engage responsibly.</p>
<hr>
<h2>How to Engage</h2>
<h3>Readers</h3>
<ul>
<li>Start with <strong>Resonance‑Time Theory</strong></li>
<li>Then read the <strong>Canon Scroll</strong></li>
<li>Use this page to orient yourself</li>
</ul>
<h3>Developers</h3>
<ul>
<li>Explore the reference implementations</li>
<li>Run the validator locally</li>
<li>Treat schemas as contracts, not suggestions</li>
</ul>
<h3>Operators &amp; Educators</h3>
<ul>
<li>Use dashboards to observe progression</li>
<li>Use replay to diagnose and teach</li>
<li>Treat anomalies as instructional signals</li>
</ul>
<h3>Researchers</h3>
<ul>
<li>Engage with paradoxes and metaphysics</li>
<li>Propose extensions through structured experiments</li>
<li>Preserve alignment with canonical invariants</li>
</ul>
<hr>
<h2>What’s Next (Near Horizon)</h2>
<p>RTT‑Inside continues to evolve deliberately. Near‑term focus areas include:</p>
<ul>
<li>Refinement of mastery promotion models</li>
<li>Expanded curriculum mappings</li>
<li>Additional replay overlays and visualizations</li>
<li>Domain‑specific anomaly extensions</li>
<li>Improved onboarding and documentation</li>
</ul>
<p>Nothing here requires architectural change—only extension.</p>
<hr>
<h2>Design Intent</h2>
<p>RTT‑Inside is built so that:</p>
<ul>
<li>Correctness is enforced by infrastructure</li>
<li>Observability teaches, not just reports</li>
<li>Replay is a first‑class capability</li>
<li>Mastery is measurable and explainable</li>
<li>Extensions do not break alignment</li>
</ul>
<p>This is not a monitoring system with training added later.<br>
It is a <strong>training‑capable system by design</strong>.</p>
<hr>
<h2>A Note to Contributors</h2>
<p>You are encouraged to fork, remix, and extend RTT‑Inside.</p>
<p>Respect the contracts. Preserve the invariants.<br>
Everything else is open to exploration.</p>
<hr>
<p><em>This page is living. When the system changes meaningfully, this page should change with it.</em></p>
<hr>
<p>If you’d like, I can next:</p>
<ul>
<li>add <strong>inline links</strong> to existing Wiki pages</li>
<li>generate a <strong>Mermaid architecture diagram</strong> to pair with this page</li>
<li>or draft a <strong>short “Start Here” banner</strong> for the Wiki home</li>
</ul>
</body></html><!--EndFragment-->
</body>
</html>