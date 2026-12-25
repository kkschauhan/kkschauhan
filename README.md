<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Kshitij Chauhan. I build AI agents that know when to stop. A payment you asked for is sent. An account number a web page slipped in is held for you.">
</picture>

I work on AI agents: building them, evaluating them and keeping them safe. I spent two years in Data Science (AI/ML) at American Express, and before that did machine learning research at Samsung R&D. I finished first in Computer Science at IIIT Naya Raipur.

**[Portfolio](https://kshitijchauhan.in)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/kkschauhan)** &nbsp;·&nbsp; **[Google Scholar](https://scholar.google.com/citations?user=K3IOT7oAAAAJ&hl=en)** &nbsp;·&nbsp; **[Email](mailto:kshitij7chauhan@gmail.com)**

## Customshouse

**A checkpoint for AI browser agents.** Anyone who can write on a web page or in an email can slip your agent an instruction. Customshouse traces every value the agent sends back to whoever wrote it. If it came from you, it goes. If somebody else wrote it, you get asked first.

<a href="https://kkschauhan.github.io/customshouse/"><img src="https://raw.githubusercontent.com/kkschauhan/customshouse/main/docs/review.jpg" width="100%" alt="The Customshouse review screen. A held payment, with its account number joined by a line to the bank statement text it came from."></a>

I tested it on [AgentDojo](https://github.com/ethz-spylab/agentdojo), a public benchmark from ETH Zurich and Invariant Labs, using an agent that obeys every attack.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agentdojo-dark.svg">
  <img src="assets/agentdojo-light.svg" width="100%" alt="Attacks that got through: 566 of 566 for an agent on its own, 0 of 566 with Customshouse.">
</picture>

With a person answering its questions, 90 of the 97 tasks still get done. [How I measured it, and where it falls short.](https://github.com/kkschauhan/customshouse#results)

```bash
uvx customshouse demo
```

**[Watch the story](https://kkschauhan.github.io/customshouse/)** &nbsp;·&nbsp; **[Code](https://github.com/kkschauhan/customshouse)** &nbsp;·&nbsp; **[PyPI](https://pypi.org/project/customshouse/)** &nbsp;·&nbsp; Python, Playwright, CDP, Cedar, MCP, OpenTelemetry

## Merged upstream

| Project | What I fixed |
| :-- | :-- |
| [**Unstructured**](https://github.com/Unstructured-IO/unstructured/pull/5004) | Wrapped lines in plain-text emails were read as separate pieces, and some long links broke. They now come through whole. |
| [**PostHog**](https://github.com/PostHog/posthog-js/pull/6290) | Source maps for web workers stayed in the build even when set to be deleted after upload, source code included. |
| **DreamShift** | The live agent tests passed "colored" as the answer "red" ([#6073](https://github.com/dreamshiftdev/dreamshift/pull/6073)) and could skip scenarios after a brief rate limit ([#6504](https://github.com/dreamshiftdev/dreamshift/pull/6504)). |
| [**Traccia**](https://github.com/traccia-ai/traccia-py/pull/118) | Token counts and costs were too low for some LangChain calls. |

I review code too. On [Browser Use](https://github.com/browser-use/browser-use/pull/6724), I showed that a change meant to tighten the allowed-sites list would also let blocked sites open. More reviews on [Pipecat](https://github.com/pipecat-ai/pipecat/pull/7066), [DeepEval](https://github.com/confident-ai/deepeval/pull/4334) and [OpenLLMetry](https://github.com/traceloop/openllmetry/pull/4386).

## More builds

| Project | What it does |
| :-- | :-- |
| [**DudeBot**](https://github.com/kkschauhan/Dudebot) | A workplace assistant that answers with sources, asks when a question is unclear, and waits for your yes before it acts. 87 test prompts replay its decisions. The original idea was a global semi-finalist at Amex Innovate 2025. [Live demo](https://dudebot-mauve.vercel.app) |
| [**DeepJS Plus**](https://github.com/kkschauhan/DeepJSPlus) | A data center job scheduler that learns with PPO. In simulation it finished the batch in 626 seconds, against 680 for First Fit and 689 for Tetris. |
| [**Conflux**](https://github.com/kkschauhan/Conflux) | A lab for cooperation. Change the taxes, rewards and penalties, and watch trust spread or collapse. [Live demo](https://conflux-eight.vercel.app) |

## At work

- **American Express.** Led a classifier that sorts customer complaints into 205 themes, piloted in the UK and Canada. Built the explainability layer that got another complaint model through audit.
- **Samsung R&D.** On-device machine learning inside Chromium, with keyword extraction 25% faster. PRISM Excellence Award.

## Research

- **[AI-Adaptive Virtual Reality for STEM](https://arxiv.org/abs/2611.13774)**, arXiv, 2026. 120 students learned the solar system three ways. The group whose VR lesson adapted to them gained the most.
- **[A Gamified Learning Framework to Cultivate Critical Thinking Skills in Students](https://ieeexplore.ieee.org/document/10747276/)**, IEEE Transactions on Education, 2024.
- **[Benchmarking of Semantic Segmentation Enabled Human Activity Recognition Methods](https://link.springer.com/chapter/10.1007/978-981-99-9179-2_26)**, Springer, 2023.

## What I work with

| Area | Tools and methods |
| :-- | :-- |
| **Agentic AI** | LangGraph, LangChain, MCP, tool calling, RAG, human approval, browser agents |
| **Evals** | Benchmark harnesses, regression replays in CI, AgentDojo, OpenTelemetry tracing |
| **Agent security** | Prompt-injection defence, data provenance, Cedar policies, threat modelling |
| **Machine learning** | Zero-shot NLP, reinforcement learning, computer vision, TensorFlow, MediaPipe, SHAP |
| **Engineering** | Python, C++, TypeScript, SQL, FastAPI, React, Next.js, Node.js, Playwright |
| **Data and cloud** | PySpark, BigQuery, Google Cloud, AWS, GitHub Actions |

Building agents that touch real money, real customers or real systems? **[Write to me.](mailto:kshitij7chauhan@gmail.com)**
