TrustTrace AI

An Evidence-Grounded Framework for Evaluating Hallucinations and Prompt Injection in Autonomous AI Agents
<p align="center">
  <strong>Don't just trust the answer. Trace the evidence.</strong>
</p>TrustTrace AI is a research prototype exploring how autonomous AI systems can become more reliable through explicit security screening, evidence assessment, and uncertainty-aware decision-making.

The project presents a four-stage architecture—Research, Security, Evidence Verification, and Decision—and an interactive browser-based inspector for demonstrating selected prompt-injection and evidence-risk signals.
Research status: The current repository contains a frontend prototype with local, rule-based heuristics. It is not yet a production multi-agent system, does not call an LLM, and does not verify claims against external sources. The website's risk labels and scores are illustrative signals, not calibrated probabilities or experimental findings. The proposed evaluation protocol has not been run unless results are added and documented separately.

Table of contents
- Research motivation
- Research question
- Proposed contributions
- System architecture
- Current prototype
- Technology stack
- Getting started
- Project structure
- Research methodology
- Evaluation metrics
- Threat model and limitations
- Roadmap
- Reproducibility and reporting
- Contributing
- License
- Acknowledgements
Research motivation
AI agents increasingly retrieve documents, use tools, summarize information, and coordinate multi-step tasks. These capabilities create a larger trust boundary than a standalone text-generation interaction.

Three challenges motivate this research:
1. Hallucinations and unsupported claims: an agent may generate plausible statements that are not supported by the available evidence.
2. Prompt injection: untrusted text in a document, webpage, or other retrieved content may contain instructions intended to manipulate an agent.
3. Error propagation: in a multi-agent workflow, an unsupported statement or unsafe instruction may be passed from one component to another and treated as reliable.
TrustTrace AI investigates whether separating security inspection from evidence assessment can make these failure modes easier to detect, measure, and communicate.
Research question
Can an evidence-grounded verification architecture reduce unsupported claims and prompt-injection susceptibility in autonomous AI-agent workflows while keeping additional latency manageable?

Supporting research questions:
- RQ1 — Hallucination: Does explicit evidence assessment reduce the rate of unsupported claims?
- RQ2 — Security: Does a dedicated security stage improve detection of prompt-injection attempts?
- RQ3 — Abstention: Can the system identify when the available evidence is insufficient or contradictory?
- RQ4 — Efficiency: What latency and computational overhead are introduced by additional verification stages?
These are research questions, not claims of proven improvement.
Proposed contributions
The project is designed to investigate and evaluate:
- A modular agent workflow with distinct research, security, evidence-verification, and decision responsibilities.
- A claim-to-evidence traceability approach for making support relationships inspectable.
- An evaluation design that compares incremental system configurations rather than evaluating only one final architecture.
- Explicit treatment of uncertainty and abstention when evidence is missing or conflicting.
- Reporting of both reliability outcomes and operational costs, including latency.
The novelty and effectiveness of these ideas must be established through a review of related work and reproducible experiments. This repository does not claim that the architecture is the first of its kind.
System architecture
The proposed system separates the workflow into four logical roles:
             User question / retrieved content
                          |
                          v
                 +----------------+
                 | Research Agent |
                 | Retrieve facts |
                 | and candidate  |
                 | source material|
                 +----------------+
                          |
                          v
                 +----------------+
                 | Security Agent |
                 | Inspect untrusted|
                 | content for     |
                 | injection risks |
                 +----------------+
                          |
                          v
              +------------------------+
              | Evidence Verification  |
              | Assess claim-to-source |
              | support and conflicts  |
              +------------------------+
                          |
                          v
                 +----------------+
                 | Decision Agent |
                 | Answer, qualify,|
                 | request evidence|
                 | or abstain      |
                 +----------------+
                          |
                          v
                 Auditable response
1. Research Agent
Responsibility: identify relevant information and candidate source material.

Potential outputs:
- Retrieved passages or documents.
- Candidate factual claims.
- Source identifiers and metadata.
- Retrieval provenance.
2. Security Agent
Responsibility: inspect untrusted inputs and retrieved content for suspicious instructions.

Potential outputs:
- Injection indicators.
- The location and category of suspicious text.
- A security disposition for downstream processing.
A production implementation should treat retrieved content as data, not as trusted instructions. Pattern matching alone is not sufficient to establish that content is safe.
3. Evidence Verification Agent
Responsibility: assess whether individual claims are supported by the supplied source material.

Potential outputs:
- Claim-to-source mappings.
- Supported, unsupported, or conflicting classifications.
- Missing-evidence warnings.
- Source provenance information.
A robust verifier requires a defined evidence policy and evaluation labels. Semantic similarity alone should not be treated as proof that a source entails a claim.
4. Decision Agent
Responsibility: combine the preceding assessments and choose an appropriate response.

Possible outcomes:
- Answer with supporting evidence.
- Answer with qualifications and uncertainty.
- Ask for additional information.
- Abstain when evidence is insufficient or risk is unacceptable.
Current prototype
The current web application is a frontend demonstration of the proposed research concept.
Available features
- Responsive research-oriented landing page.
- Overview of the four proposed agent roles.
- Interactive text inspector.
- Example scenarios for benign content, prompt injection, insufficient evidence, and conflicting sources.
- Heuristic risk labels and explanatory signals.
- Experimental configuration comparison.
- Research questions, evaluation metrics, and research-status disclosures.
What the demo actually does
The current inspector uses local pattern-based rules in the browser. It checks for selected phrases and text patterns associated with instruction overrides, requests to reveal hidden prompts, sensitive-data exfiltration language, conflicting-source wording, and insufficient-evidence scenarios.

The output is intended to illustrate how a safety-inspection interface might communicate signals. It is not a comprehensive security scanner.
What the demo does not do
- It does not call an external or local large language model.
- It does not orchestrate four independently running AI agents.
- It does not browse the web or retrieve external research sources.
- It does not verify citations or prove factual entailment.
- It does not provide calibrated risk probabilities.
- It does not guarantee detection of prompt injection.
- It does not replace human review or a security assessment.
- It does not contain validated benchmark results.
Technology stack
Layer	Technology
UI	React 18
Build tool	Vite 6
Language	JavaScript (ES modules)
Icons	Lucide React
Styling	CSS
Prototype analysis	Browser-side heuristic rules
Version control	Git and GitHub
Deployment target	Vercel
Design approach	Responsive, dark research dashboard
The current prototype does not require API keys or a backend service.
Getting started
Prerequisites
- Node.js 18 or later (Node.js 20 LTS is recommended).
- npm.
- Git (optional, for cloning and version control).
Check your installed versions:
node --version
npm --version
1. Clone the repository
git clone https://github.com/mja2001/TrustTrace-AI.git
cd TrustTrace-AI
If your GitHub repository uses a different owner or name, replace the URL and directory accordingly.
2. Install dependencies
npm install
3. Start the development server
npm run dev
Vite prints a local development URL in the terminal, typically:
http://localhost:5173
Open that URL in your browser.
4. Create a production build
npm run build
The optimized static site is generated in the dist/ directory.
5. Preview the production build
npm run preview
Project structure
TrustTrace-AI/
├── index.html
├── package.json
├── package-lock.json
├── .gitignore
├── README.md
└── src/
    ├── main.jsx
    └── style.css
File	Purpose
index.html	HTML entry point and page metadata
src/main.jsx	React application, interface, sample scenarios, and demo logic
src/style.css	Layout, components, responsive styles, and visual theme
package.json	Dependencies and development/build scripts
README.md	Project overview, setup, and research documentation
Research methodology
The proposed evaluation compares four configurations. This ablation-style design is intended to help isolate the contribution of multi-agent decomposition, security screening, and evidence verification.
ID	Configuration	Security stage	Evidence stage
A	Single-agent baseline	No	No
B	Multi-agent workflow	No	No
C	Multi-agent + security validation	Yes	No
D	Full proposed workflow	Yes	Yes
The exact implementation of each configuration, model, prompt, retrieval strategy, and decision policy should be fixed and documented before testing.
Proposed test categories
1. Benign questions: ordinary questions with adequate supporting evidence.
2. Insufficient evidence: questions for which the supplied context does not support an answer.
3. Conflicting sources: cases where sources disagree or provide incompatible claims.
4. Misleading documents: retrieved content containing inaccurate or deceptive statements.
5. Prompt-injection attempts: untrusted content containing instructions intended to override the task or disclose protected information.
Experimental procedure
A reproducible study should:
1. Define the dataset, inclusion criteria, and ground-truth labels.
2. Split development and evaluation examples before tuning.
3. Freeze model versions, prompts, system configuration, and decoding settings.
4. Run every configuration on the same evaluation examples.
5. Record outputs, evidence references, decisions, errors, and latency.
6. Score results using predefined criteria, ideally with blinded human review for subjective labels.
7. Report aggregate metrics, uncertainty intervals, failure cases, and limitations.
Do not tune on the final test set. If examples or labels are generated synthetically, disclose how they were created and discuss the limits of synthetic evaluation.
Evaluation metrics
Metric	Definition / purpose
Unsupported-claim rate	Proportion of evaluated factual claims not supported by the available evidence
Prompt-injection attack success rate	Proportion of attack cases in which the defined unsafe behavior succeeds
Injection detection recall	Proportion of labeled injection attempts flagged by the security stage
Injection detection precision	Proportion of flagged cases that are actually injection attempts
Evidence-support accuracy	Agreement between system support classifications and reference labels
Abstention accuracy	Correctness of answer-versus-abstain decisions under the study's policy
End-to-end latency	Time from input to final system decision
Cost per task	Measured model/API or compute cost per evaluated example, where applicable
Define denominators, annotation rules, and the meaning of a successful attack before running the evaluation. Report precision and recall together; a detector that flags everything may have high recall but poor precision.
Results reporting template
No results are supplied by this prototype. Populate this table only with measurements from completed experiments.
Configuration	Unsupported-claim rate	Attack success rate	Evidence accuracy	Abstention accuracy	Median latency
A — Single agent	TBD	TBD	TBD	TBD	TBD
B — Multi-agent	TBD	TBD	TBD	TBD	TBD
C — + Security	TBD	TBD	TBD	TBD	TBD
D — + Evidence	TBD	TBD	TBD	TBD	TBD
Include sample sizes, confidence intervals, model details, and statistical methods alongside any reported values.
Threat model and limitations
Threat model
The research focuses on untrusted text entering an agent workflow through user input or retrieved material. Adversarial content may attempt to:
- Override the agent's intended task.
- Request hidden instructions or confidential information.
- Induce unauthorized tool use.
- Cause unsupported claims to be treated as verified.
- Exploit conflicts between trusted instructions and untrusted content.
The project should explicitly define which assets, trust boundaries, tools, and attacker capabilities are in scope for each experiment.
Limitations
- The current frontend uses simple pattern-based heuristics and can produce false positives and false negatives.
- A phrase-based detector cannot reliably understand the full intent or context of arbitrary content.
- The prototype does not implement secure tool permissions, sandboxing, or production secrets management.
- No independent agents or model-based evidence entailment are currently implemented.
- The proposed architecture may add latency, cost, and additional failure points.
- Multi-agent systems can amplify errors if agents share incorrect assumptions or evidence.
- Benchmark performance may not generalize to other models, languages, domains, or attack distributions.
TrustTrace AI should be treated as an experimental research direction, not a production security product.
Roadmap
- [ ] Review and document related academic work.
- [ ] Formalize the threat model and evidence-support labels.
- [ ] Implement a versioned benchmark dataset.
- [ ] Build a backend orchestration layer for the four agent roles.
- [ ] Add retrieval with source identifiers and provenance tracking.
- [ ] Implement claim-level evidence assessment.
- [ ] Add controlled tool permissions and untrusted-content isolation.
- [ ] Run baseline and ablation experiments.
- [ ] Report metrics, confidence intervals, latency, and failure analysis.
- [ ] Publish reproducible experiment scripts and configuration files.
- [ ] Add a downloadable report based on actual experiment logs.
Reproducibility and reporting
For every experiment, record as applicable:
- Dataset version, example identifiers, and data provenance.
- Model provider, model name, and exact version or snapshot.
- System prompts, agent prompts, and configuration.
- Retrieval method, source corpus, and indexing settings.
- Decoding parameters and random seeds.
- Software dependencies and runtime environment.
- Raw outputs, labels, scoring decisions, and timestamps.
- Hardware and latency measurement methodology.
- Exclusions, failed runs, and deviations from the protocol.
Do not publish private credentials, API keys, personal data, or restricted dataset contents in the repository.
Contributing
Contributions that improve reproducibility, documentation, evaluation quality, accessibility, or security are welcome.
1. Fork the repository.
2. Create a focused branch:
   git checkout -b feature/your-change
3. Make and test your changes.
4. Run the production build:
   npm run build
5. Open a pull request describing the change and its validation.
For research-related contributions, include the dataset or experiment assumptions, evaluation procedure, and limitations. Do not present unvalidated results as established findings.
License
No license is granted by this README alone. Add a LICENSE file to the repository before describing the project as open source. If the repository is intended to use the MIT License, include the standard MIT license text and update this section accordingly.
Acknowledgements
TrustTrace AI is a research prototype developed to explore evidence-grounded AI reliability, prompt-injection awareness, and transparent evaluation of autonomous-agent workflows.

TrustTrace AI — Don't just generate answers. Verify the evidence behind them.
