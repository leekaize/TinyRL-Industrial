---
theme: default
title: 'Intelligent Sensing Nodes with TinyML Reinforcement Learning for Agentic Industrial Systems'
colorSchema: light
transition: slide-left
highlighter: shiki
lineNumbers: false
drawings:
  enabled: false
layout: cover
class: text-center
---

<div class="space-y-10 px-10">
  <h1 class="text-xl font-700 leading-relaxed">
    Intelligent Sensing Nodes with TinyML Reinforcement Learning<br>for Agentic Industrial Systems
  </h1>
  <div>
    <div class="text-lg">Lee Kai Ze (101222041)</div>
    <div class="text-base opacity-70">Supervisor: Dr Hudyjaya Siswoyo Jo</div>
    <div class="text-sm opacity-60 mt-4">ENG40008 Engineering Technology Project B</div>
  </div>
</div>

---
layout: default
---

# Why this problem, why now

<div class="flex flex-col justify-center gap-6 h-[440px] mt-2">

<blockquote class="quote-card">
  <p>"Alerting requires <b>streaming algorithms</b> to efficiently update on newly arriving data (a computational optimization). More importantly, it also requires <b>streaming evaluation</b>, i.e. using <b>only previously seen data</b> for scoring a given datapoint, a fundamental requirement in algorithm comparison."</p>
  <div class="takeaway-row">
    <span class="takeaway takeaway-cut">supervised learning</span>
    <span class="takeaway">learn new conditions</span>
  </div>
  <footer>Andreas C. Müller · <i>Open Challenges in Time Series Anomaly Detection: An Industry Perspective</i> (arXiv:2502.05392), Feb 2025</footer>
</blockquote>

<blockquote class="quote-card">
  <p>"The most valuable data is <b><i>context and outcome</i></b>, not raw volume. It's the decision, result, root cause, fix and whether it recurred. <b><i>Routine telemetry is common, labelled failures and outcome are scarce.</i></b>"</p>
  <div class="takeaway-row">
    <span class="takeaway">business value</span>
    <span class="takeaway">actionable</span>
  </div>
  <footer>Walker Reynolds · "<a href="https://www.youtube.com/watch?v=fwNhOwIDrBA">What Is Your Manufacturing Data Actually Worth?</a>" · 4.0 Solutions (YouTube), Oct 2026</footer>
</blockquote>

</div>

---
layout: default
---

# Prior work: streaming deep RL finally works

<div class="grid grid-cols-2 gap-5 mt-1">

<div class="num-card text-sm">
  <b>Stream-X</b> - Elsayed, Lupu, Vasan, Mahmood (U. Alberta / Amii)<br>
  <i>Streaming Deep Reinforcement Learning Finally Works</i>, arXiv:2410.14606 (v3, 2026-09-21)
  <ul class="mt-1 leading-5 list-disc pl-5">
    <li>learns from each transition as it arrives: no buffer, no batches</li>
    <li>running-moment normalisation + LayerNorm and 95% sparse init</li>
    <li>StreamingOptimizer: bounded per-step updates</li>
    <li>demonstrated on-device on ESP32-S3</li>
  </ul>
</div>

<div class="num-card text-sm">
  <b>TinyRL</b> - github.com/mohmdelsayed/TinyRL
  <ul class="mt-1 leading-5 list-disc pl-5">
    <li>header-only C++17 framework</li>
    <li>Autograd core + Stream-X (StreamAC, StreamQ, StreamSARSA)</li>
    <li>the base core our nodes deploy</li>
  </ul>
</div>

<div class="flex justify-center">
  <div class="fig-frame"><img src="/figs/stream-x.png" class="h-[185px]" alt="Stream-X paper" /></div>
</div>

<div class="flex justify-center items-start">
  <div class="fig-frame"><img src="/figs/tinyrl.png" class="h-[140px]" alt="TinyRL repository" /></div>
</div>

</div>

---
layout: full
---

<div class="h-[540px] w-full">
  <HeroScene hint="Intelligent Sensing Nodes, Fitted in Industrial Context" />
</div>

---
layout: full
---

<div class="relative w-full h-full">

  <h1 class="absolute left-[28px] top-[8px]">Three questions, one flow</h1>

  <div class="scene-box absolute left-[20px] top-[96px] w-[560px] h-[300px]">
    <HeroScene arrow-green no-caption />
  </div>

  <div class="absolute left-[360px] top-[195px] -translate-x-1/2">
    <span v-click class="arrow-pill">RQ1</span>
  </div>

  <div class="absolute left-[230px] top-[207px] -translate-x-1/2">
    <span v-click class="arrow-pill">RQ2</span>
  </div>

  <div class="absolute left-[362px] top-[267px] -translate-x-1/2">
    <span v-click class="arrow-pill">RQ3</span>
  </div>

  <div class="absolute right-[28px] top-[150px] w-[332px]">
    <div v-click class="rq-card green">
      <b>RQ1.</b> Which parameters of the two-way schema are node-local vs schema-exposed?
    </div>
  </div>

  <div class="absolute right-[28px] top-[250px] w-[332px]">
    <div v-click class="rq-card green">
      <b>RQ2.</b> What resources and bandwidth does the fitted system require, at the node and at the agent?
    </div>
  </div>

  <div class="absolute right-[28px] top-[350px] w-[332px]">
    <div v-click class="rq-card green">
      <b>RQ3.</b> What detection accuracy and false-alarm robustness does the core achieve when fitted to industrial context?
    </div>
  </div>

</div>

---
layout: default
---

<div class="seg-chip">Learn · 1/2</div>

# The node converts 1 Hz samples into named conditions

<div class="grid grid-cols-[470px_1fr] gap-6 mt-1 items-center">

<div class="scene-box w-[470px] h-[252px]">
  <HeroScene :focus="0" no-caption />
</div>

<div class="flex flex-col gap-3">

<div class="num-card text-sm">
  <b>TinyRL core (Stream-TD, unchanged)</b><br>
  running-moment normalisation, LayerNorm + 0.95 sparse init, StreamingOptimizer bounded updates. 4-32-32-4 net, 1,348 parameters, ~16 KB optimizer state, under 0.1% CPU at 240 MHz.
</div>

<div class="num-card text-sm">
  <b>Detection wrapper - the issues it removes</b><br>
  transient states while the machine moves → a settle gate freezes decisions<br>
  a state that simply looks different → its own score band, not one global line<br>
  an alarm nothing matches → it asks instead of guessing<br>
  a reboot → resumes exactly from flash, no relearning
</div>

<div class="num-card text-sm">
  <b>Footprint (paper Table II)</b><br>
  static build: 1.03 / 1.06 MB flash, 116 / 123 KB RAM.<br>
  learned state: 7.1 / 7.3 KB flash, 22.6 / 22.8 KB RAM.
</div>

</div>

</div>

---
layout: default
---

<div class="seg-chip">Learn · 2/2</div>

# The monitor loop, algorithmically

<div class="grid grid-cols-[1fr_390px] gap-6 mt-1">

<div class="text-sm leading-6">

<p><b>Algorithm 1 - one step, once per second</b> <span class="opacity-60">(paper, tinyrl_monitor)</span></p>

<pre class="text-xs leading-5">read the sensors
compare against the condition in play
surprise = how wrong the prediction was
if settled: adapt the network a little
smooth surprises into a score; publish a change</pre>

<p class="mt-2"><b>Evidence:</b> the alarm opens only after the reading keeps leaving its band for several steps - the settle gate freezes decisions while the machine moves.</p>

<p class="mt-2"><b>Algorithm 2 - the ask:</b> nothing matches → at 15 settled samples, store the batch and publish <span class="font-mono">unknown</span>, once.</p>

<!--<p class="mt-2"><b>Feedback governance</b> (theta = the alarm threshold):<br>
false alarm → loosen: <span class="font-mono">θ ← max(1.10·θ, 1.05·score)</span><br>
missed fault → tighten: <span class="font-mono">θ ← max(0.95·θ, μ + 2.5σ)</span> - small bounded corrections tune sensitivity to the site.</p>-->

</div>

<div class="fig-frame h-[430px] flex items-center justify-center">
  <img src="/figs/fig2-lifecycle.png" class="max-h-[420px] max-w-full object-contain" alt="Node lifecycle and the ask loop (paper Fig. 2)" />
</div>

</div>

---
layout: default
---

<div class="seg-chip">Publish</div>

# It speaks conditions, not data

<div class="grid grid-cols-[340px_1fr] gap-6 mt-1 items-start">

<div class="scene-box w-[340px] h-[182px]">
  <HeroScene :focus="1" no-caption />
</div>

<div>

| Topic | Trigger | Payload |
|---|---|---|
| `State/condition` | on change | state, condition_id |
| `State/event` | episode open / close / label | summary, severity, meas |
| `State/node_info` | on (re)connect | discovery: schema, features, fw |
| `State/keepalive` | every 10 s | uptime, rssi, free_heap |
| `Action/feedback` (down) | operator or agent | start, label, discard, normal, fault |

<p class="text-xs opacity-60 mt-1">Retained: condition + node_info · downlink QoS 1 · payloads 160-640 B · never raw telemetry. Paper Table A-II.</p>

</div>

</div>

<div class="grid grid-cols-3 gap-4 mt-3">

<div class="num-card text-sm">
  <b>Uplink, recorded tour</b><br>
  121 semantic events (approx 30 KB) vs 2,714 raw vectors (approx 275 KB) - about 22x fewer.
</div>

<div class="num-card text-sm">
  <b>Agent cost</b><br>
  approx 10<sup>4</sup> tokens/tour vs approx 4x10<sup>6</sup> tokens/day raw (two nodes, 1 Hz).
</div>

<div class="num-card text-sm">
  <b>Context downlink</b><br>
  false alarm → threshold loosens.<br>Labels join a fleet-wide vocabulary.
</div>

</div>

---
layout: default
---

<div class="seg-chip">Ask · 1/2</div>

# It asks when it doesn't know

<div class="grid grid-cols-[470px_1fr] gap-6 mt-1 items-center">

<div class="scene-box w-[470px] h-[252px]">
  <HeroScene :focus="2" no-caption />
</div>

<div class="flex flex-col gap-3">

<ol class="text-base leading-7 pl-5 list-decimal">
  <li>an alarm matches no known condition: the node publishes <code>unidentified</code></li>
  <li>15 settled samples mature the ask batch (reboot-safe storage)</li>
  <li>the batch gets an id; the node waits</li>
  <li>operator or agent answers by id on <code>Action/feedback</code> - one label teaches the whole fleet</li>
</ol>

<div class="text-sm opacity-70">Asks are alarm-gated selective sampling: a query exists only inside an open episode whose profile matches no centroid within its radius.</div>

</div>

</div>

---
layout: full
---

<h1 class="absolute left-[28px] top-[8px]">The bench tour, stage by stage</h1>

<div class="text-xs opacity-60 absolute left-[28px] top-[44px] w-[930px] leading-5">
<b>Stage 1 · commissioning</b>: op_stopped learned from the stopped machine; speed_1 / speed_2 arrive unknown → alarm → ask → one label each<br>
<b>Stage 2 · real faults</b>: rotor imbalance owned by the vibration node; phase loss by the drive node · <b>Stage 3 · return tour</b>: zero asks, faults re-named in one step<br>
Read each figure top-to-bottom: machine truth vs what the node publishes · surprise band · positional evidence · accumulator
</div>

<div class="relative w-full h-full">

  <img src="/figs/figA1-stage1.png" class="absolute left-0 top-[118px] w-[380px] fig-frame" />

  <img v-click src="/figs/figA2-stage2.png" class="absolute left-[190px] top-[188px] w-[380px] fig-frame" />

  <img v-click src="/figs/figA3-stage3.png" class="absolute left-[380px] top-[258px] w-[380px] fig-frame" />

  <div class="absolute right-[28px] top-[100px] flex flex-col items-center gap-2">
    <span class="arrow-pill pill-score">surprises</span>
    <span class="text-xl font-700 opacity-60 leading-none">+</span>
    <span class="arrow-pill pill-position">position</span>
    <span class="text-xl font-700 opacity-60 leading-none">=</span>
    <span class="arrow-pill pill-evidence">evidence</span>
  </div>

</div>

---
layout: default
---

<div class="seg-chip">Feedback · 1/2</div>

# Humans and agents stay in the loop

<div class="grid grid-cols-[440px_1fr] gap-6 mt-1 items-center">

<div class="scene-box w-[440px] h-[236px]">
  <HeroScene :focus="3" no-caption />
</div>

<ul class="text-base leading-7 list-disc pl-5">
  <li>zero false alarms and zero redundant asks on the recorded tour - the operator is never overwhelmed</li>
  <li>a real fault is flagged in under 20 seconds - harmless blips never alarm at all</li>
  <li>after one label, re-occurrences are named instantly - zero asks on the return tour</li>
  <li>AI agents have context data to give suggestions to operator</li>
</ul>

</div>

---
layout: full
---

<h1 class="absolute left-[28px] top-[8px]">The bench, up close</h1>

<iframe src="https://www.youtube.com/embed/vH_Hpr08dkY" class="absolute right-0 top-0 h-full" width="310" height="552" title="Bench demo" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen />

<div class="absolute left-[28px] top-[64px] w-[420px]">

<div class="fig-frame">
  <img src="/figs/fig3-testbed.jpg" class="w-full" alt="Hardware testbed (paper Fig. 3)" />
</div>

<p class="text-xs opacity-60 leading-5 mt-1">
Testbed (paper Fig. 3): 3-phase asynchronous motor + VFD; power node on Modbus, accelerometer node on the body. Nuts on the coupling → rotor imbalance; MCB trip → phase loss.
</p>

<p class="text-xs leading-5 mt-1">
Demo video: <a href="https://www.youtube.com/shorts/vH_Hpr08dkY">youtube.com/shorts/vH_Hpr08dkY</a>
</p>

</div>

---
layout: default
---

# What this makes possible

<div class="grid grid-cols-3 gap-4 mt-3">

<div class="num-card text-sm">
  <b>Plug-and-play edge products</b><br>
  a discovery document plus a versioned contract under the UNS standard; integration by schema, not by driver. Nodes publish on change; a quiet machine publishes almost nothing.
</div>

<div class="num-card text-sm">
  <b>Frugal computing</b><br>
  the whole static build is 1.03-1.06 MB flash and ~120 KB RAM; the learned state is 7.1-7.3 KB. A named machine costs the agent hundreds of tokens per day instead of millions - no cloud round-trip.
</div>

<div class="num-card text-sm">
  <b>Industry 4.0 / 5.0 ready</b><br>
  bounded, semantic events are what a local LLM agent can afford to watch; humans keep the irreversible moves (labels, thresholds, resets).
</div>

</div>

<div class="grid grid-cols-4 gap-3 mt-4">

<div class="rq-card text-sm">
  <b>SDG 8 · Decent Work</b><br>
  Industry 5.0 puts people back in the flow: operators handle judgment calls, not raw data, and stay focused on enhancing the process.
</div>

<div class="rq-card text-sm">
  <b>SDG 9 · Industry and Innovation</b><br>
  low-cost nodes retrofit existing machines with decision-ready intelligence under one standard interface.
</div>

<div class="rq-card text-sm">
  <b>SDG 12 · Responsible Consumption</b><br>
  frugal on-device learning cuts data movement and compute; predictive maintenance extends machine life.
</div>

<div class="rq-card text-sm">
  <b>SDG 17 · Partnerships</b><br>
  a standardised, versioned practice for machine-agent communication lowers the barrier to collaboration across vendors.
</div>

</div>

---
layout: default
---

# Where it stands, and what comes next

<div class="grid grid-cols-[360px_1fr] gap-6 mt-2">

<div>

| Test setup constant (paper Table A-I) | Value |
|---|---|
| learning step | 1 Hz |
| global / per-condition edge | mu + 4σ / mu + 3σ (mature at 16) |
| settle dwell | 8 calm steps |
| evidence accumulator | alarm 5, clear 1, leak 0.05 |
| ask maturity | 15 settled samples |
| condition library | 12 in this test setup |

<p class="text-xs opacity-60 mt-2 leading-5">Every constant is a compile-time knob (<code>node_config.h</code>) - this is the test setup, not an architecture limit: bigger libraries, faster transients and multi-node fleets are research space.</p>

</div>

<div class="grid grid-cols-2 gap-3">

<div class="num-card text-sm">
  <b>Shorter transients</b><br>
  onset latency sits at 18-19 steps; the dwell constants are open tuning for sites where operation is known stable.
</div>

<div class="num-card text-sm">
  <b>Closed loop</b><br>
  apply the given Stream-X module to systems with actuator control.
</div>

<div class="num-card text-sm">
  <b>Local LLM agent</b><br>
  train an agent specialised for the industrial context, with this schema as the baseline.
</div>

<div class="num-card text-sm">
  <b>Accuracy vs N</b><br>
  formal accuracy-versus-N statistics beyond N = 2 nodes.
</div>

</div>

</div>

<p class="mt-2 text-sm">Everything is reproducible for future research - code, contract and recorded runs: <a href="https://github.com/leekaize/TinyRL-Industrial">github.com/leekaize/TinyRL-Industrial</a></p>

<p class="mt-1 text-lg">Thank you - questions?</p>
