# Researcher, Not Developer

**A lightweight Agent Skill for research-first coding with Codex and other Skill-compatible coding agents.**

`researcher-not-dev` is designed for exploratory AI research, paper reproduction, baseline implementation, ablation studies, model experiments, and rapid hypothesis testing.

Its purpose is simple:

> Spend engineering effort only where it improves the credibility or speed of the research.

The Skill discourages coding agents from turning exploratory research repositories into production software projects.

---

## Why?

Coding agents are often trained and prompted around general software-engineering best practices.

Those practices are useful for production systems, but they can become counterproductive during exploratory research.

A research task such as:

> Implement this loss and check whether it improves the baseline.

can easily drift into:

- refactoring the training framework;
- adding configuration abstractions;
- handling hypothetical invalid inputs;
- introducing extensive type annotations;
- writing broad unit-test suites;
- adding logging infrastructure;
- improving backward compatibility;
- creating generic wrappers;
- formatting unrelated files;
- building infrastructure before any experiment runs.

All of these can be reasonable engineering work.

But they do not necessarily answer the research question.

For exploratory research, the scarce resource is usually not software architecture quality.

It is **iteration time**.

The important question is:

> Does the idea actually work?

`researcher-not-dev` changes the optimization target from:

**production-ready software**

to:

**fast, trustworthy research evidence**.

---

# Core Philosophy

## 1. Scientific rigor is not defensive programming

The Skill does **not** tell Codex to be careless.

It distinguishes two kinds of robustness.

### Scientific robustness

These checks matter because mistakes can invalidate experimental conclusions:

- train/test leakage;
- patient or sample leakage;
- label misalignment;
- incorrect metrics;
- unintended broadcasting;
- NaN/Inf;
- preprocessing differences;
- train/eval mode errors;
- unfair baseline comparisons;
- accidental configuration changes;
- disconnected modules;
- missing gradients.

These should be checked aggressively when relevant.

### Production robustness

These are often unnecessary during controlled research experiments:

- exhaustive input validation;
- generic fallbacks;
- compatibility layers;
- extensive exception hierarchies;
- retry systems;
- broad configuration frameworks;
- comprehensive test coverage;
- CI/CD;
- support for hypothetical input formats;
- backward compatibility;
- speculative extensibility.

The principle is therefore not:

> Test less.

It is:

> Test what can invalidate the scientific conclusion.

---

# 2. Fail Fast

Research experiments normally operate under controlled assumptions.

If an assumption is violated, silently recovering from the problem can be more dangerous than crashing.

For example:

```python
assert len(predictions) == len(labels)
assert torch.isfinite(loss)
```

is often preferable to:

```python
try:
    ...
except Exception:
    fallback()
```

A failed assertion exposes a broken experiment.

A fallback may allow an invalid experiment to finish and produce believable numbers.

Therefore:

> **Fail fast instead of hiding research errors.**

---

# 3. Minimum Falsifiable Experiments

A research implementation does not need to become a complete system before the underlying hypothesis can be tested.

For a new idea, prefer the cheapest experiment that can provide meaningful evidence.

For example:

```text
baseline
   ↓
add proposed component
   ↓
small subset / short run
   ↓
inspect metric or visualization
   ↓
signal?
 ┌───────┴───────┐
 no              yes
 ↓                ↓
diagnose       scale experiment
 ↓
modify/reject
```

Possible early experiments include:

- small subsets;
- short training schedules;
- a single random seed;
- simple distributions;
- learning curves;
- embedding plots;
- qualitative examples.

Full-data training, multi-seed evaluation, extensive ablations, and statistical analysis should follow when they are needed to establish the final result.

The Skill does not replace rigorous final evaluation.

It prevents rigorous final evaluation from being performed **before we know whether the idea is worth evaluating**.

---

# 4. Minimal Patch Over Architecture

Research code changes frequently.

An abstraction designed today may become irrelevant after tomorrow's experiment.

Therefore the Skill favors:

```text
explicit code
small patch
local modification
simple experiment
```

over:

```text
new architecture
generic framework
future-proof abstraction
repository-wide refactor
```

Refactoring is still allowed when:

- the current architecture blocks the experiment;
- the structure creates correctness risks;
- implementing the hypothesis without refactoring would be substantially harder.

The rule is not:

> Never refactor.

It is:

> Refactor only when it helps answer the current research question.

---

# 5. One Experiment, One Question

Whenever practical, one experiment should answer one research question.

If a proposed method improves performance while simultaneously changing:

- preprocessing;
- optimizer;
- backbone;
- augmentation;
- learning rate;
- training budget;

the experiment becomes difficult to interpret.

The Skill therefore encourages controlled comparisons and minimal experimental changes.

This matters especially for paper reproduction and ablation studies.

---

# 6. Negative Results Are Results

Coding agents are extremely good at continuing to optimize.

That can become a problem in research.

A failed idea can trigger:

```text
change learning rate
↓
change optimizer
↓
change scheduler
↓
change loss weight
↓
add normalization
↓
change architecture
↓
run again
```

Eventually performance may improve, but the original hypothesis may no longer explain the improvement.

`researcher-not-dev` encourages another workflow:

```text
unexpected result
↓
form diagnostic hypothesis
↓
run cheapest discriminating experiment
↓
update belief
↓
keep / modify / reject
```

A clean negative result is often more useful than twenty uninterpretable tuning runs.

---

# research_log.md

The Skill maintains a lightweight research decision trail.

Example:

```markdown
## Exp 07 — Contrastive temperature

### Hypothesis
Lower temperature should improve separation between positive and negative pairs.

### Change
temperature: 0.10 → 0.05

### Result
mAP: 0.642 → 0.641

### Diagnosis
No evidence that the previous temperature caused poor separation.

### Decision
Reject.

### Next
Inspect positive/negative similarity distributions.
```

The log should answer:

> What did we believe, what did we change, what happened, and what should we do next?

It is not intended to become a full experiment-management system.

---

# When to Use

Use `researcher-not-dev` for:

- AI research;
- exploratory experiments;
- paper reproduction;
- baseline implementation;
- ablation studies;
- hypothesis testing;
- research prototypes;
- model experimentation;
- debugging research results.

Example:

```text
$researcher-not-dev

Reproduce the baseline first, then implement the proposed loss.
Run the minimum experiment needed to determine whether the loss provides useful signal.
```

Codex may also activate the Skill automatically when a task matches its description.

---

# When NOT to Use

Do not use this Skill when building:

- production services;
- deployed applications;
- security-critical systems;
- public SDKs or libraries;
- infrastructure expected to be maintained long term;
- software explicitly requiring strong fault tolerance or compatibility guarantees.

In those environments, normal software-engineering practices should take priority.

---

# Installation

For a user-level installation on a remote development server:

```bash
mkdir -p ~/.agents/skills
git clone YOUR_REPOSITORY_URL ~/.agents/skills/researcher-not-dev
```

Expected structure:

```text
~/.agents/skills/
└── researcher-not-dev/
    ├── SKILL.md
    ├── README.md
    └── LICENSE
```

When using VS Code Remote SSH, install the Skill on the **remote server where Codex is running**, rather than only on the local machine.

---

# Guiding Principles

```text
scientific correctness > production completeness

evidence > infrastructure

experiment > architecture

minimal falsifiable test > complete system

minimal patch > broad refactor

fail fast > defensive fallback

negative evidence > endless tuning
```

The goal is not to write worse software.

The goal is to avoid solving a software-engineering problem before determining whether the research idea works.