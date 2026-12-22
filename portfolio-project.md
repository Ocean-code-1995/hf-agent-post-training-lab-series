# TracePilot — Agent Post-Training Console

> **Working concept:** An agentic control plane that turns tool-use traces into evidence-backed post-training decisions, executes approved experiments, and measures whether an agent actually improved.

## 1. Project Idea

TracePilot is a clean, product-oriented console for improving tool-using language-model agents through:

- supervised fine-tuning (SFT),
- knowledge distillation,
- reinforcement learning (RL),
- trace evaluation and curation,
- controlled model comparison.

The interface combines a conventional experiment-monitoring dashboard with an LLM copilot. Instead of requiring users to manually navigate every configuration screen, the copilot can inspect traces, analyse failures, propose training strategies, create datasets, trigger approved runs, compare checkpoints, and explain the results.

The intended interaction is:

> **Observe failures → diagnose capabilities → curate traces → select a training method → train → evaluate → compare → repeat.**

The project is not primarily a chat UI or an MLOps dashboard. Its core claim is that it can transform observed agent failures into justified training decisions and measurable improvements on unseen tasks.

---

## 2. Inspiration

### Hugging Face: Training an Agent

The educational foundation is Hugging Face's **Training an Agent** series, which teaches how to improve agents from execution traces through SFT, distillation, and RL.

- [Training an Agent — YouTube class](https://www.youtube.com/watch?v=cixmqTsi2A4)
- [Hugging Face: Distillation in 2026](https://huggingface.co/blog/sergiopaniego/distillation-2026)

TracePilot acts as the capstone for applying these methods in a complete system rather than isolated training notebooks.

### ElevenLabs Flows

The product inspiration is [ElevenLabs Flows](https://elevenlabs.io/flows). Its Flows Agent lets a user describe a desired creative workflow in natural language; the system selects models, creates nodes, connects them, runs the workflow, and supports conversational refinement.

TracePilot transfers that interaction model to agent post-training:

> A user describes a goal or problem, and the copilot navigates the post-training system, analyses evidence, proposes an experiment, and performs approved actions.

This abstracts infrastructure without hiding the underlying data, assumptions, or results.

---

## 3. Why It Is Distinctive

Existing platforms provide important parts of the lifecycle:

- [W&B Weave](https://docs.wandb.ai/weave) supports agent tracing, datasets, evaluations, and inspection.
- [MLflow GenAI](https://mlflow.org/docs/latest/genai/) supports traces, evaluation datasets, monitoring, and experiment comparison.
- [LangSmith](https://docs.langchain.com/langsmith/evaluation) supports trajectory evaluation, datasets, human annotation, and experiment analysis.
- [Tinker](https://tinker-docs.thinkingmachines.ai/) exposes programmable SFT and RL training infrastructure.

TracePilot's differentiation is the **closed-loop reasoning and execution layer** connecting these concepts:

1. Detect recurrent failure patterns.
2. Ground the diagnosis in traces and metrics.
3. Identify the capability or dataset deficit.
4. Recommend SFT, distillation, RL, or no training.
5. Generate a reviewable experiment plan.
6. Execute only after approval.
7. Evaluate against a frozen test set.
8. Explain gains, regressions, cost, and uncertainty.

The copilot should be more than a conversational command palette. It must reason over evidence and expose why it recommends a particular action.

---

## 4. Example User Journey

A user asks:

> Why did the latest checkpoint improve tool selection but reduce overall task success?

The copilot:

1. compares the baseline and latest evaluation runs;
2. finds that the correct tools are selected more often;
3. identifies a rise in malformed arguments and failed recovery attempts;
4. checks whether these failure types are represented in the training data;
5. discovers that the dataset over-represents clean successful demonstrations;
6. proposes a new dataset containing argument-repair and tool-error recovery examples;
7. recommends targeted SFT before attempting RL;
8. estimates dataset size and compute cost;
9. requests approval;
10. launches the run and evaluates the resulting checkpoint.

This interaction is the project's central demonstration.

---

## 5. Initial Agent Environment

The first version should support **one realistic, automatically verifiable environment**, preferably a customer-support operations agent inspired by real conversational-agent products.

Possible tools:

- retrieve customer profile;
- inspect subscription or order;
- retrieve policy;
- update a support ticket;
- issue an eligible refund;
- schedule a callback;
- escalate to a human.

Each task should define:

- an initial environment state;
- a user request;
- available tools and schemas;
- relevant policies;
- expected state changes;
- success and policy-compliance checks.

A benchmark such as [τ²-bench](https://taubench.com/) is especially relevant because it evaluates conversational agents that interact with users, call tools, retrieve knowledge, and follow enterprise policies. The [Berkeley Function Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html) can provide an additional external measure of function-calling accuracy.

---

## 6. Core Product Surfaces

### Overview

- current production and candidate models;
- baseline and latest evaluation scores;
- active and completed experiments;
- dataset versions;
- compute use and estimated cost;
- regressions and alerts.

### Trace Explorer

- full multi-turn trajectories;
- model messages, tool calls, arguments, outputs, rewards, latency, and token use;
- filters for failure category, success, efficiency, model, dataset, and run;
- side-by-side trace comparison;
- executable, rule-based, model-based, and human annotations.

Useful filters include:

- successful but inefficient;
- correct first action, later failure;
- malformed tool arguments;
- unnecessary tool calls;
- policy violation;
- failed recovery;
- evaluator disagreement;
- novel failure cluster.

### Dataset Studio

- create versioned datasets from traces;
- deduplicate near-identical trajectories;
- balance success and failure categories;
- remove noisy or reward-hacked examples;
- inspect distribution shifts;
- approve or reject individual examples;
- preserve exact dataset lineage.

### Training Runs

- configure SFT, distillation, and one RL method;
- associate every run with model, dataset, code, environment, and evaluator versions;
- monitor training metrics and checkpoints;
- compare cost and performance;
- reproduce previous experiments.

### Copilot

The copilot operates in three modes:

- **Explain:** read-only analysis.
- **Plan:** produce a reviewable sequence of actions.
- **Execute:** perform approved actions.

Destructive, expensive, or deployment-related actions require explicit approval.

---

## 7. Evidence-Based Training Recommendations

The copilot should not recommend a method based only on generic LLM knowledge.

Its recommendation should consider:

| Signal | Possible implication |
|---|---|
| High-quality demonstrations exist | Prefer SFT |
| Strong teacher available, weak smaller model | Consider distillation |
| Reward is objective and executable | RL becomes viable |
| Failures are concentrated in a known capability | Curate targeted traces |
| Reward is sparse or unreliable | Avoid premature RL |
| Model succeeds but is inefficient | Train for trajectory efficiency |
| Training data differs from deployment traces | Address distribution shift first |
| Evaluation is unstable | Improve evaluators before training |

Every recommendation should link to supporting traces, metrics, dataset statistics, and known uncertainty.

---

## 8. Capstone Experiment

The portfolio project should include a controlled study:

1. **Base model**
2. **SFT on all successful teacher traces**
3. **SFT or distillation on curated traces**
4. **RL after supervised adaptation**
5. Optional: **RL without curated initialization**

Evaluate each model on a frozen set of unseen tasks using:

- end-to-end task success;
- policy compliance;
- tool-selection accuracy;
- argument correctness;
- invalid tool calls;
- average tool calls per successful task;
- error-recovery success;
- token cost;
- latency;
- performance by failure category.

The most important result is not that every method improves the model. A useful outcome could be:

> Curated SFT outperformed unfiltered SFT, while RL increased task success but also increased unnecessary tool calls.

That demonstrates experimental judgement rather than method advocacy.

---

## 9. MVP Scope

To keep the project credible for one developer, the MVP should include:

- one agent environment;
- one open model family;
- one teacher model;
- SFT;
- distillation;
- one RL algorithm;
- versioned traces and datasets;
- a reproducible evaluation suite;
- a dashboard with the five core surfaces;
- a tool-using copilot with approval gates;
- one documented end-to-end improvement cycle.

Explicitly exclude from the first release:

- arbitrary Hugging Face model compatibility;
- several unrelated environments;
- every RL algorithm;
- multi-node distributed training;
- Kubernetes;
- fully autonomous experimentation;
- universal deployment integrations.

---

## 10. Architecture Sketch

```mermaid
flowchart LR
    U[User] --> UI[Console + Copilot]
    UI --> CP[Copilot Planner]
    CP --> Q[Trace and Metric Queries]
    CP --> A[Approval Gate]
    A --> O[Experiment Orchestrator]

    E[Tool-Using Agent Environment] --> T[Trace Store]
    T --> EV[Evaluation Pipeline]
    EV --> D[Dataset Studio]
    D --> O

    O --> SFT[SFT]
    O --> KD[Distillation]
    O --> RL[RL]
    SFT --> R[Model Registry]
    KD --> R
    RL --> R

    R --> EV
    Q --> T
    Q --> EV
    Q --> D
    Q --> R
```

Possible implementation choices:

- **Backend:** FastAPI
- **Agent orchestration:** LangGraph or a small custom state machine
- **Training:** Hugging Face Transformers, TRL, PEFT, optional Tinker integration
- **Storage:** PostgreSQL plus object storage
- **Tracing:** OpenTelemetry-compatible schema
- **Experiment tracking:** MLflow or W&B
- **Frontend:** React/Next.js or a carefully designed Streamlit prototype
- **Inference:** vLLM
- **Jobs:** Celery, Dramatiq, or a lightweight queue

---

## 11. Research and Industry Relevance

The direction is supported by emerging work on closing the loop between failures, data, and training:

- [PostTrainBench: Can LLM Agents Automate LLM Post-Training?](https://arxiv.org/abs/2603.08640) studies whether agents can autonomously improve base models under bounded compute and highlights both progress and risks such as reward hacking.
- [TRACE: Capability-Targeted Agentic Training](https://arxiv.org/abs/2604.05336) converts recurrent agent failures into targeted training environments and reports improvements on customer-service and tool-use benchmarks.
- [LangSmith trajectory evaluation](https://docs.langchain.com/langsmith/trajectory-evals) demonstrates why evaluating only final answers is insufficient for tool-using agents.
- [MLflow evaluation datasets](https://mlflow.org/docs/latest/genai/datasets/) shows how captured production traces can become systematic evaluation data.
- [W&B Weave datasets](https://docs.wandb.ai/weave/guides/core-types/datasets) provides a reference for versioned evaluation datasets and trace-derived examples.

These systems and papers validate the problem space, while TracePilot's portfolio contribution is to integrate the workflow into a coherent, transparent, human-controlled product.

---

## 12. Portfolio Success Criteria

The project succeeds when it can demonstrate all of the following:

- A base agent fails on a meaningful cluster of unseen tasks.
- Trace analysis identifies a defensible cause.
- The copilot proposes a grounded training intervention.
- The user can inspect and approve the selected data and run configuration.
- The system executes a real post-training run.
- The new checkpoint is evaluated reproducibly.
- Improvements and regressions are explained at both aggregate and trace level.
- The complete experiment can be reproduced from stored versions and configuration.

## Final Positioning

> **TracePilot is an agentic post-training console that helps teams inspect tool-use trajectories, curate training data, choose and execute suitable post-training methods, and verify whether a model improved. It combines observability, evaluation, dataset engineering, training orchestration, and an evidence-grounded copilot in one closed-loop system.**