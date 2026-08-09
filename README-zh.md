# Researcher, Not Developer

**一个面向 Codex 及其他兼容 Agent Skills 的轻量级 Research-First Coding Skill。**

`researcher-not-dev` 主要用于探索性 AI 研究、论文复现、Baseline 实现、消融实验、模型实验以及快速假设验证。

它的目标很简单：

> 只有当工程工作能够提高研究结论可信度或加快研究速度时，才值得投入时间。

这个 Skill 的作用，是避免 Coding Agent 把一个探索性的科研代码仓库逐渐改造成生产软件工程项目。

---

# 为什么需要它？

Coding Agent 通常会遵循通用的软件工程最佳实践。

这些实践对于生产系统非常有价值，但在探索性研究阶段有时反而会降低效率。

例如，一个简单的研究任务：

> 实现这个 loss，然后判断它是否优于 Baseline。

很容易逐渐变成：

- 重构训练框架；
- 添加新的配置抽象；
- 处理各种假想的非法输入；
- 增加大量类型注解；
- 编写大范围单元测试；
- 构建日志基础设施；
- 加强向后兼容；
- 创建各种通用 Wrapper；
- 格式化与当前任务无关的文件；
- 在第一次实验运行之前就开始建设基础设施。

这些事情本身并不一定是错误的软件工程实践。

问题在于，它们并不一定能够回答当前真正的科研问题。

对于探索性研究而言，稀缺资源通常不是软件架构质量。

而是：

**研究迭代速度。**

真正重要的问题是：

> 这个 idea 到底有没有用？

`researcher-not-dev` 希望将优化目标从：

**生产级软件**

转变为：

**快速获得可信的科研证据。**

---

# 核心理念

## 1. 科研严谨性不等于防御性编程

这个 Skill **并不是要求 Codex 草率地写代码。**

它区分两种不同的“健壮性”。

### 科研健壮性

以下问题非常重要，因为它们可能直接导致实验结论失效：

- train/test leakage；
- patient 或 sample leakage；
- label 错位；
- metric 实现错误；
- 非预期 broadcasting；
- NaN / Inf；
- preprocessing 差异；
- train/eval 模式错误；
- Baseline 比较不公平；
- 无意中改变实验配置；
- 新模块实际没有连接到模型；
- 目标参数没有梯度。

在相关情况下，这些问题应该被认真检查。

### 生产级健壮性

在受控科研实验中，以下工程通常没有必要：

- 穷尽式输入验证；
- 通用 fallback；
- 兼容层；
- 大规模异常体系；
- retry 系统；
- 通用配置框架；
- 全面测试覆盖率；
- CI/CD；
- 支持假想的其他输入格式；
- 向后兼容；
- 面向未来的扩展设计。

因此核心原则不是：

> 少测试。

而是：

> 测试那些可能导致科研结论失效的东西。

---

# 2. Fail Fast

科研实验通常运行在受控假设之下。

如果某个关键假设已经被破坏，那么静默恢复有时比直接崩溃更加危险。

例如：

```python
assert len(predictions) == len(labels)
assert torch.isfinite(loss)
```

通常比：

```python
try:
    ...
except Exception:
    fallback()
```

更加适合科研代码。

失败的 assertion 会直接暴露实验已经存在问题。

而 fallback 有可能让一个无效实验继续运行，并最终输出看起来可信的数字。

因此：

> **快速失败，而不是隐藏科研错误。**

---

# 3. 最小可证伪实验

在研究假设得到验证之前，没有必要先把整个系统完整实现。

面对一个新的 idea，应优先选择成本最低、但能够提供有效证据的实验。

例如：

```text
Baseline
    ↓
加入 Proposed Component
    ↓
小规模数据 / 短训练
    ↓
检查指标或可视化
    ↓
是否存在信号？
 ┌───────┴────────┐
没有              有
 ↓                 ↓
诊断原因          扩大实验
 ↓
修改 / 放弃
```

早期实验可以包括：

- 小规模数据子集；
- 短训练周期；
- 单个随机种子；
- 简单数据分布；
- learning curve；
- embedding 可视化；
- qualitative examples。

完整数据训练、多随机种子评估、完整消融和统计分析，应该在需要建立最终科研结论时进行。

这个 Skill 并不是要代替严格的最终实验。

它的目标是避免：

> **在甚至不知道 idea 是否值得继续之前，就先做完整而昂贵的最终实验。**

---

# 4. 最小修改，而不是架构设计

科研代码变化非常快。

今天设计的抽象，可能在明天的实验中就完全不再需要。

因此这个 Skill 更偏好：

```text
显式代码
小范围修改
局部实现
简单实验
```

而不是：

```text
新架构
通用框架
面向未来的抽象
整个仓库重构
```

当然，并不是永远不能重构。

以下情况仍然应该重构：

- 当前架构已经阻碍实验；
- 当前代码结构存在较大的正确性风险；
- 不重构会使当前 hypothesis 很难实现。

规则不是：

> 永远不要重构。

而是：

> 只有当重构能够帮助回答当前科研问题时，才进行重构。

---

# 5. 一个实验回答一个问题

在可能的情况下，一个实验应该尽量回答一个明确的科研问题。

例如，如果 Proposed Method 得到了性能提升，但同时修改了：

- preprocessing；
- optimizer；
- backbone；
- augmentation；
- learning rate；
- training budget；

那么这个实验将很难解释。

因此，这个 Skill 鼓励：

- 控制变量；
- 公平比较；
- 尽量减少一次实验中的无关变化。

对于论文复现和消融实验，这一点尤其重要。

---

# 6. 负结果也是结果

Coding Agent 很擅长继续优化代码。

但在科研中，这有时候反而会成为问题。

一个失败的 idea 很容易导致：

```text
修改 learning rate
↓
修改 optimizer
↓
修改 scheduler
↓
修改 loss weight
↓
加入 normalization
↓
修改 architecture
↓
继续运行
```

最终模型也许真的变好了。

但此时，最开始提出的 hypothesis 可能已经无法解释性能提升。

`researcher-not-dev` 更鼓励下面这样的流程：

```text
出现异常结果
↓
提出诊断假设
↓
运行成本最低的区分性实验
↓
更新判断
↓
保留 / 修改 / 放弃
```

一个清晰的负结果，往往比二十个无法解释的调参实验更有研究价值。

---

# research_log.md

这个 Skill 会维护一个轻量级的研究决策记录。

例如：

```markdown
## Exp 07 — Contrastive temperature

### Hypothesis
降低 temperature 应该能够改善正负样本之间的分离。

### Change
temperature: 0.10 → 0.05

### Result
mAP: 0.642 → 0.641

### Diagnosis
没有证据表明之前的 temperature 是分离效果较差的原因。

### Decision
Reject.

### Next
检查 positive / negative similarity distributions。
```

日志应该回答：

> 我们原本相信什么？改了什么？发生了什么？下一步应该做什么？

它不应该逐渐演变成一个完整的实验管理系统。

---

# 什么时候使用

适用于：

- AI 研究；
- 探索性实验；
- 论文复现；
- Baseline 实现；
- 消融实验；
- hypothesis testing；
- research prototype；
- 模型实验；
- 科研结果 debugging。

例如：

```text
$researcher-not-dev

先复现 Baseline，然后实现 Proposed Loss。
运行能够判断这个 Loss 是否存在有效信号的最小实验。
```

当用户任务与 Skill 的 `description` 匹配时，Codex 也可以自动调用这个 Skill。

---

# 什么时候不要使用

不要将这个 Skill 用于：

- 生产服务；
- 已部署应用；
- 安全关键系统；
- 公共 SDK 或公共 Library；
- 需要长期维护的软件基础设施；
- 明确要求高容错能力或兼容性的系统。

在这些环境中，应优先采用正常的软件工程实践。

---

# 安装

如果使用远程开发服务器，并希望作为用户级 Skill 安装：

```bash
mkdir -p ~/.agents/skills
git clone YOUR_REPOSITORY_URL ~/.agents/skills/researcher-not-dev
```

安装后的结构：

```text
~/.agents/skills/
└── researcher-not-dev/
    ├── SKILL.md
    ├── README.md
    └── LICENSE
```

如果使用 VS Code Remote SSH，应将 Skill 安装到 **Codex 实际运行的远程服务器**，而不是只安装在本地电脑。

---

# 指导原则

```text
科研结论正确可信 > 生产级工程完整性

实验依据 > 基础设施

实验 > 架构

最小可证伪实验 > 完整系统

最小修改 > 大规模重构

Fail Fast > Defensive Fallback

清晰的负结果 > 无休止调参
```

这个 Skill 的目标不是让 Codex 写出更差的软件。

而是：

> **在确定科研 idea 是否有效之前，不要提前解决一个并不存在的软件工程问题。**