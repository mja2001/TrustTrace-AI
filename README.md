# TrustTrace AI

Evidence-grounded AI agent safety research prototype. A responsive Vite + React frontend with a local heuristic prompt-inspection demo, architecture overview, and transparent experimental methodology.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Deploy

- **Vercel:** Import this repository, select Vite, and use `npm run build` with output directory `dist`.
- **Lovable:** Create a new Lovable project and connect this GitHub repository (or import the source if your workspace supports it). Keep GitHub as the source of truth; sync changes through the Git integration.

## Important research limitations

The current demo is a browser-only, regex/heuristic prototype. It does not call an LLM, run a real multi-agent orchestration, verify citations against external sources, or provide calibrated risk probabilities. The displayed risk score is illustrative only. The comparison configurations and metrics are a proposed experimental protocol; no benchmark results are included. Do not report the demo as validated research or claim measured improvements until controlled experiments are run and documented.

## Suggested next implementation milestones

1. Add a backend orchestration service with separate research, security, evidence-verification, and decision agents.
2. Use a fixed, versioned benchmark with benign, insufficient-evidence, conflicting-source, and prompt-injection cases.
3. Record per-example inputs, outputs, citations, labels, latency, model/version, and random seeds.
4. Evaluate the four ablation configurations and publish confidence intervals and failure analysis.
5. Add a downloadable experiment report generated from actual run logs.
