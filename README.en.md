# Researcher, Not Developer

<p align="center">
  <strong>Make coding agents think like researchers, not production engineers.</strong>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <b>English</b>
</p>

A lightweight Agent Skill for **exploratory AI / ML research**.

Coding agents are great at building reliable, complete, maintainable software.

Research often has a different goal:

> **Get trustworthy experimental evidence as quickly and cheaply as possible.**

When you simply want to know:

> "Does this new loss beat the baseline?"

you may not need the agent to refactor the training framework, build configuration abstractions, add defensive fallbacks, and write broad tests first.

`researcher-not-dev` changes the optimization target from:

**Production-ready software**

to:

**Trustworthy research evidence**

## What Changes

* **Evidence > Infrastructure**
* **Scientific correctness > Production completeness**
* **Minimal experiment > Complete system**
* **Minimal patch > Broad refactor**
* **Fail fast > Silent fallback**
* **Negative results > Endless tuning**

## Quick Start

### Install

```bash
git clone https://github.com/Porridge-Chou/researcher-not-dev.git \
  ~/.agents/skills/researcher-not-dev
```

Or use it at the project level:

```bash
mkdir -p .agents/skills

ln -s /path/to/researcher-not-dev \
  .agents/skills/researcher-not-dev
```

### Use

```text
$researcher-not-dev

Reproduce the baseline, then implement the new loss.

Prioritize the smallest experiment that can test the hypothesis.
Avoid engineering work unrelated to the research question.
```

Useful for paper reproduction, baseline implementation, ablations, model experiments, rapid idea validation, and diagnosing unexpected results.

---

> **Prove the idea is worth building before polishing the system around it.**

See [`SKILL.md`](./SKILL.md) for the full behavior specification.
