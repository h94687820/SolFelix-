# SolFelix

SolFelix is an independent, from-scratch bilingual (English and Arabic) Minecraft language model project.

## Core Principles

- **From scratch:** Randomly initialized model weights with no pretrained LLM base weights.
- **Bilingual focus:** English and Arabic support across Vanilla Minecraft mechanics, reasoning, and basic conversation.
- **Curriculum order:** Vanilla Minecraft (Java Edition and Bedrock Edition) before ecosystem topics (mods, add-ons, servers).
- **Evidence-first engineering:** Controlled ablations, license-audited datasets, reproducible configs, and objective held-out benchmarks before scaling.
- **Isolation:** Existing root template files are untouched, and this directory contains only SolFelix project artifacts.

## Current Status

Smoke test stage only (persistence and GitHub Actions sync verification). No model implementation, training, or datasets are committed yet.
