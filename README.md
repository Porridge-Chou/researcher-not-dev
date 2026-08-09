# Researcher, Not Developer

<p align="center">
  <strong>让 Coding Agent 像研究者一样工作，而不是像生产软件工程师一样工作。</strong>
</p>

<p align="center">
  <b>简体中文</b> · <a href="./README.en.md">English</a>
</p>

一个面向 **AI / ML 探索性科研** 的轻量级 Agent Skill。

Coding Agent 通常擅长构建可靠、完整、可维护的软件，但科研实验的目标往往不同：

> **用尽可能低的成本，尽快获得可信的实验结论。**

当你只是想验证：

> “这个新 loss 能不能超过 baseline？”

你可能并不需要 Agent 先重构训练框架、增加配置系统、补齐异常处理和单元测试。

`researcher-not-dev` 将 Agent 的优化目标从：

**Production-ready software**

转向：

**Trustworthy research evidence**

## What Changes

* **Evidence > Infrastructure**
  证据 > 基础设施

* **Scientific correctness > Production completeness**
  科研正确性 > 生产级完整性

* **Minimal experiment > Complete system**
  最小实验 > 完整系统

* **Minimal patch > Broad refactor**
  最小修改 > 大规模重构

* **Fail fast > Silent fallback**
  快速失败 > 静默兜底

* **Negative results > Endless tuning**
  负面结果 > 无休止调参

## Quick Start

### 安装

```bash
git clone https://github.com/Porridge-Chou/researcher-not-dev.git \
  ~/.agents/skills/researcher-not-dev
```

或者在项目中使用：

```bash
mkdir -p .agents/skills

ln -s /path/to/researcher-not-dev \
  .agents/skills/researcher-not-dev
```

### 使用

```text
$researcher-not-dev

复现 baseline，然后实现新的 loss。

优先设计能够验证核心假设的最小实验，
避免与研究问题无关的工程化工作。
```

适合论文复现、baseline 实现、ablation、模型实验、idea 快速验证和异常结果诊断。

---

> **先证明 idea 值得做，再把它做漂亮。**

完整行为规范见 [`SKILL.md`](./SKILL.md)。
