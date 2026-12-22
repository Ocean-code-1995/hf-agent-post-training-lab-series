# Hugging Face Agent Post-Training Lab Series

> [!IMPORTANT]
> **Start here → [Official Hugging Face Training Agents Course](https://huggingface.co/learn/training-agents-course/unit0/introduction)**
>
> This course is the primary reference for this repository. Follow it for the current syllabus, setup instructions, exercises, and evaluation criteria.

This lab collects my study notes, reproductions, and experiments in agent post-training. The [original livestreams](#video-series) and archived scripts provide additional context. Where they differ, follow the official course.

## Learning path

1. Supervised fine-tuning (SFT)
2. Distillation and self-distillation
3. Reinforcement learning and agent environments
4. A separate, polished portfolio project applying the complete workflow

## Repository map

```text
.
├── upstream/          Original course material and source provenance
├── notes/             Markdown knowledge base and optional Obsidian vault
├── labs/              Personal reproductions, adaptations, and exercises
├── runs/              Lightweight experiment records and conclusions
├── resources/         Papers, videos, datasets, and model references
└── portfolio-project.md
```

## Working conventions

- Keep `upstream/` faithful to the original material. Record its URL, revision, retrieval date, and license in the accompanying `SOURCE.md`.
- Make changes and conduct experiments in `labs/`, not inside upstream snapshots.
- Keep notes atomic and link related concepts, labs, and runs.
- Commit configurations, small metrics files, and conclusions; do not commit model weights, datasets, caches, or large generated outputs.
- Store large artifacts on the Hugging Face Hub and link to an immutable revision when possible.
- Keep the final portfolio project in its own GitHub repository and link it from `portfolio-project.md`.

## Video series

Full playlist: https://www.youtube.com/playlist?list=PLo2EIpI_JMQvQZm-kVlz4wY1vWF0LBcf5

Per-session entries (title, date, source, notes) are tracked in [`resources/videos.md`](resources/videos.md).

## Getting started

1. Browse the [shared tutorials](upstream/training-agents/tutorials/README.md).
2. Find the [class scripts and slides](upstream/huggingface/index.md).
3. Complete every `SOURCE.md` before changing or running imported material.
4. Copy or reimplement the relevant starting point under `labs/` and document what changed.
5. Record each meaningful training attempt using `runs/_template/README.md`.

## Current status

- [x] Import shared Training Agents material
- [x] Import Class 1 SFT scripts
- [x] Import Class 2 distillation scripts
- [x] Import Class 3 RL and Class 4 environment tutorials
- [ ] Complete first reproducible lab
- [ ] Define the portfolio project
