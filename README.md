# Hi, I'm Mhammad Ali Dirany 👋

**Junior AI Engineer** · Computer & Communications Engineer (AUST) · Lebanon 🇱🇧 — open to roles in **Lebanon, the GCC and Europe** (on-site, remote or relocation)

I build applied AI systems that leave the notebook and run on real hardware and real networks:
**LLM agents & MCP**, **RAG**, **edge computer vision**, and **industrial / OT systems**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mhammad%20Dirany-0A66C2?logo=linkedin)](https://linkedin.com/in/mhammad-dirany-82a53b2b8)
[![Portfolio](https://img.shields.io/badge/Portfolio-live-222?logo=githubpages)](https://mhammaddiranyeng-cell.github.io/ai-automation-portfolio/)

---

### 🔧 What I work with

| Area | Stack |
|---|---|
| AI / ML | Python · PyTorch · YOLOv8 · TensorFlow Lite · MediaPipe · LSTM · faster-whisper |
| LLMs & Agents | Claude API · Gemini · multi-agent systems · RAG · Model Context Protocol (MCP) · structured outputs |
| Edge & Industrial | Raspberry Pi 4 · ESP32 · MQTT · Modbus RTU/TCP · PLC ladder logic (Delta DVP) |
| Software | FastAPI · Flask · Java Spring Boot · React · JavaScript |
| Networking & Security | CCNA (R&S) · ISP networking · ICS/OT security · **Post-quantum cryptography (ML-KEM, ML-DSA)** · Google Cybersecurity Certificate |

### 🚀 Featured projects

| Project | What it does |
|---|---|
| [**RiverExtract**](https://github.com/mhammaddiranyeng-cell/RiverExtract) | YOLOv8n on a Raspberry Pi 4 sorts river waste on a PLC-controlled conveyor. Exhibited at the AUST Innovation Expo 2026; **being deployed in Chtoura** at the municipality's request. |
| [**kemprobe**](https://github.com/mhammaddiranyeng-cell/kemprobe) | Post-quantum readiness agent: detects **ML-KEM** hybrid key exchange on TLS/SSH, inventories certificate & host-key algorithms, outputs a crypto inventory and an AI migration plan. |
| [**modbus-mcp-guard**](https://github.com/mhammaddiranyeng-cell/modbus-mcp-guard) | Read-only MCP server that lets an LLM agent inspect Modbus/PLC devices safely — allow-listed registers, rate limits, audit log, zero write paths. |
| [**bilingual-rag-assistant**](https://github.com/mhammaddiranyeng-cell/bilingual-rag-assistant) | Ask documents questions in **Arabic or English**; Arabic-aware retrieval and grounded, cited answers in the language you asked. |
| [**water-leak-locator**](https://github.com/mhammaddiranyeng-cell/water-leak-locator) | **Finds new leaks in water networks**: CUSUM on night flow raises the alarm, then a batched hydraulic solver and **Bayesian comparison** of a few pressure loggers rank the pipes to check first. In simulation with six loggers, a 4 L/s leak is placed within **59 m** (median) and the search zone is 6% of the pipes. Logger placement and EPANET import; runs offline. |
| [**mcp-lockfile**](https://github.com/mhammaddiranyeng-cell/mcp-lockfile) | **A lockfile for MCP servers**: approve tool definitions once, see a severity-ranked diff when they change, and run servers behind a **proxy that blocks changed tools** before the AI agent reads them. Stops "rug pulls" even in the middle of a session; tested end to end with the official MCP SDK. Stdlib only; runs offline. |
| [**edge-model-ota**](https://github.com/mhammaddiranyeng-cell/edge-model-ota) | **Model updates for edge devices that survive a power cut**: Ed25519-signed bundles, two slots with automatic rollback, an on-device health check (accuracy, latency) and downgrade protection. Survives a simulated power cut at all 31 disk steps of an update; staged rollout judged **per hardware class** cuts failed updates from 40 to 7 when one board type is broken. Runs offline. |
| [**one-class-defect-inspector**](https://github.com/mhammaddiranyeng-cell/one-class-defect-inspector) | **Visual quality inspection trained on good parts only**: PaDiM- and PatchCore-style anomaly detection on a NumPy filter bank, a **conformal** reject threshold set from the false-reject rate you accept, boxes and heat maps for the operator, and a RECHECK verdict when lighting or focus drifts. Benchmark shows where each detector fails; runs offline. |
| [**yolo-dataset-auditor**](https://github.com/mhammaddiranyeng-cell/yolo-dataset-auditor) | Audits **YOLO-format datasets** before training: malformed and out-of-range labels, pixel-coordinate exports, duplicate and class-conflicting boxes, class imbalance, and **train/val leakage** via SHA-1 plus perceptual dHash. Markdown/JSON report, cleaned-label export and a CI gate; built while curating RiverExtract data. |
| [**tinyml-int8-quantizer**](https://github.com/mhammaddiranyeng-cell/tinyml-int8-quantizer) | Post-training **int8 quantisation** for tiny neural nets with **integer-only inference** (per-channel scales, Q31 fixed-point requantisation) and **bit-exact C99 export** for ESP32/STM32: 36% of float32 flash, same top-1 prediction as the float model on every test sample, C output checked against Python in CI. NumPy only. |
| [**prompt-injection-shield**](https://github.com/mhammaddiranyeng-cell/prompt-injection-shield) | Catches **indirect prompt injection** (OWASP LLM01) in web pages, emails and tool output before an LLM agent reads it: undoes hidden-text, zero-width, homoglyph and base64 tricks, then combines 20 English/Arabic signature rules, a TF-IDF classifier and an optional Claude judge into allow / flag / block. `@guarded` wrapper for agent tools and a CI-gate CLI; runs offline. |
| [**oee-downtime-analyzer**](https://github.com/mhammaddiranyeng-cell/oee-downtime-analyzer) | Turns raw **PLC machine-state and part-count logs** into **OEE** (availability × performance × quality), the **Six Big Losses**, MTBF/MTTR and a downtime Pareto, per machine and per shift. Separates minor stops from breakdowns, flags bad data, ships a sorting-line simulator and writes an offline or Claude shift-handover note. Stdlib only. |
| [**ot-segmentation-analyzer**](https://github.com/mhammaddiranyeng-cell/ot-segmentation-analyzer) | Audits ICS/OT firewall policies against **IEC 62443 zones & conduits** and the Purdue model: expands first-match rules into effective flows, finds multi-hop **DMZ-bypass** paths, rogue Modbus/S7 clients, internet egress and shadowed rules; Mermaid zone diagram, score and CI gate. |
| [**spc-quality-monitor**](https://github.com/mhammaddiranyeng-cell/spc-quality-monitor) | **Statistical process control** for production lines: X̄-R / I-MR charts with Phase I limit revision, all 8 **Western Electric** rules, ARL-calibrated **CUSUM/EWMA** (4–5× faster than 3σ on a 1σ shift at equal false-alarm rate), Cpk with confidence interval, a streaming edge monitor and offline or Claude supervisor briefings. NumPy only. |
| [**microgrid-dispatch-optimizer**](https://github.com/mhammaddiranyeng-cell/microgrid-dispatch-optimizer) | Cost-optimal dispatch for **PV + battery + rationed grid + diesel generator** microgrids: dynamic programming over battery SoC vs default inverter rules, with diesel, CO₂ and PV self-use KPIs (18% cheaper, ~70% less diesel in the sample scenario). Optional Claude operator summary; runs offline. |
| [**edge-yolo-benchmark**](https://github.com/mhammaddiranyeng-cell/edge-yolo-benchmark) | Benchmarks detection pipelines on CPU / Raspberry Pi — latency, p95, FPS, memory and mAP per input size × precision, with an accuracy-vs-speed Pareto report. Runs offline. |
| [**mqtt-iot-anomaly-detector**](https://github.com/mhammaddiranyeng-cell/mqtt-iot-anomaly-detector) | Streaming anomaly detection for MQTT / ESP32 sensor fleets — z-score, stuck-sensor and IsolationForest ensemble with de-duplicated alerts; 0.97 recall / 0.90 precision on injected faults. Runs offline. |
| [**whisper-meeting-minutes**](https://github.com/mhammaddiranyeng-cell/whisper-meeting-minutes) | Meeting audio → minutes with decisions, owners and resolved due dates, for **English, Arabic and code-switched** meetings. faster-whisper + Claude structured outputs, with a fully offline rules engine. |
| [**plc-ladder-to-python-sim**](https://github.com/mhammaddiranyeng-cell/plc-ladder-to-python-sim) | Ladder logic you can unit-test: rung-text parser + PLC **scan-cycle simulator** (TON/TOF/TP/CTU, latches), ASCII ladder rendering, a linter for double coils and dead latches, and compilation to a standalone Python `scan()` module. Pure Python. |
| [**llm-eval-harness**](https://github.com/mhammaddiranyeng-cell/llm-eval-harness) | Unit tests for LLM apps: YAML cases, deterministic graders + a **Claude LLM-judge**, HTML reports and a CI gate that fails on regressions. Bilingual EN/AR checks; runs offline with a mock model. |
| [**network-config-auditor**](https://github.com/mhammaddiranyeng-cell/network-config-auditor) | Security audit for **Cisco IOS** configs: telnet/VTY ACL/SNMP/password/unused-port rules with exact line numbers, hardening score, Markdown/JSON/**SARIF** reports and a CI gate. Optional Claude fix plans; runs offline. |
| [**sign-language-lstm-lite**](https://github.com/mhammaddiranyeng-cell/sign-language-lstm-lite) | Edge-sized sign/gesture recogniser: **MediaPipe** hand landmarks → invariant features → 33k-param **LSTM**, with a gap-aware streaming recogniser (180/180 signs in live-stream tests) and TorchScript/int8/ONNX/**TFLite** export. Synthetic data, runs offline. |
| [**agent-tool-sandbox**](https://github.com/mhammaddiranyeng-cell/agent-tool-sandbox) | Tool-calling LLM agent with a **permission/approval gate** (safe/risky/blocked tools, glob rules, human-in-the-loop, risky-call budget), a workspace jail and a **hash-chained, tamper-evident action log**. Claude tool use or offline mock. |
| [**arabic-text-normalizer**](https://github.com/mhammaddiranyeng-cell/arabic-text-normalizer) | Dependency-free Arabic NLP preprocessing: configurable normaliser (diacritics, hamza, Persian keyboards, invisible bidi marks), typed tokenizer with **Arabizi** detection, safe clitic splitting and a **Light10** stemmer. Cuts a noisy corpus from 972 to 184 word types; 100% noise recovery in benchmarks. |
| [**vibration-fault-diagnosis**](https://github.com/mhammaddiranyeng-cell/vibration-fault-diagnosis) | Predictive maintenance for motors & pumps from one accelerometer: **envelope analysis** for bearing defects, ISO 10816-3 grading, tacho-less speed refinement, explainable analyst rules + a random-forest second opinion (94% on unseen speeds in a hard noisy scenario). Claude work orders; runs offline. |
| [**ics-asset-inventory**](https://github.com/mhammaddiranyeng-cell/ics-asset-inventory) | Passive **ICS/OT asset inventory** from Modbus/TCP pcaps: devices, gateway unit IDs, read-vs-write ratios, observed register map and passive vendor fingerprinting, plus OT security rules (Force Listen Only, unit-ID sweeps, rogue writers) with a CI gate. Zero dependencies; synthetic captures included. |
| [**conveyor-tracker-counter**](https://github.com/mhammaddiranyeng-cell/conveyor-tracker-counter) | YOLO detections → reliable **conveyor counts** and timed **PLC ejector** pulses: IoU tracker with coasting and class voting, line counter, latency/overshoot-compensated Modbus RTU commands (15 ms mean timing error). Synthetic belt simulator; runs offline. |
| [**alarm-flood-analyzer**](https://github.com/mhammaddiranyeng-cell/alarm-flood-analyzer) | **ISA-18.2 / EEMUA 191** alarm-management analytics for SCADA/PLC alarm logs: alarm floods with the initiating alarm, chattering/fleeting/stale alarms, bad actors and **consequential-alarm mining** for suppression, KPI scorecard, rationalisation advice and an optional Claude briefing. Zero dependencies; runs offline. |
| [**pid-autotune-sim**](https://github.com/mhammaddiranyeng-cell/pid-autotune-sim) | **Relay-feedback PID autotuning** on simulated plants (flow, level, heat exchanger, oven): measures Ku/Pu, fits a FOPDT model, then compares Ziegler–Nichols, Tyreus–Luyben and **SIMC** in closed loop with an anti-windup industrial PID, recommending a rule by IAE under an overshoot limit. NumPy only; relay test verified against analytic ultimate points. |
| [**predictive-maintenance-rul**](https://github.com/mhammaddiranyeng-cell/predictive-maintenance-rul) | **Remaining-useful-life** prediction for pumps & motors: per-regime normalisation, automatic sensor selection, ridge / quantile-GBM models with **conformal** 80% intervals, and a maintenance planner that replays unseen machine lives — 0 missed failures and **83% lower cost per cycle** than run-to-failure (58% below the best fixed interval). Offline work orders or Claude; runs offline. |
| [**gemini-mcp-ops-agent**](https://github.com/mhammaddiranyeng-cell/gemini-mcp-ops-agent) | MCP server + autonomous ops agent with dynamic tool discovery, SLA policy resources and a human-approval gate. |
| [**gemini-graph-vector-rag**](https://github.com/mhammaddiranyeng-cell/gemini-graph-vector-rag) | Hybrid graph + vector retrieval-augmented generation. |
| [**ai-email-triage**](https://github.com/mhammaddiranyeng-cell/ai-email-triage) | Webhook that classifies email, scores priority and drafts replies with Claude structured outputs. |
| [**ai-invoice-extractor**](https://github.com/mhammaddiranyeng-cell/ai-invoice-extractor) | PDF invoices → validated JSON + CSV ledger, with arithmetic checks. |
| [**kepler-exoplanet-classifier**](https://github.com/mhammaddiranyeng-cell/kepler-exoplanet-classifier) | End-to-end ML app (Flask API + Streamlit) classifying Kepler exoplanet candidates. |

Also built: **ICS-Sentinel** (agentic, audit-only ICS/OT security auditor using RAG + MCP), **Crowd Control Crew** (fully local two-agent IT ops system, AI Agent Hackathon, Nov 2026), and research on **tiny neural predictors for DPCM** on speech & ECG signals with Dr. Gaby Abou Haidar.

### 🏆 Highlights
- 🥇 1st Place — AUST Programming Competition, all campuses (2024)
- Huawei ICT Competition, Cloud Track (2026) · LebNet × LebSci Quantum Computing Cohort (2026)
- Anthropic Academy: Claude 101, Claude Code 101, Claude Platform 101
- Co-founder & VP of NABA NGO — grant writing and programs with Oxfam, CARE International and FE-MALE
- Internships: **OGERO** (React + Spring Boot) · **IDH** (ISP networking)

🗣️ Arabic (native) · English (C2)
