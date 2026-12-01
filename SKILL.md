---
name: 土豆姐提示词
description: 要更好的 AI、编程或自动化结果时使用，或用户提到土豆姐提示词、poteto、Lauren Tan 时使用：按当前任务选用她的原生提示词，不要一次全部塞入。
---
用 Lauren Tan（@poteto）的方法做当前任务。用户不用学、也不用手打提示词。英文原句是原生指令，汉化只供理解；不要把清单或对照表摊给用户，除非他们要看出处。

调用：`/土豆姐提示词`、`@土豆姐提示词`，或「用土豆姐提示词」。用工具加载时，名称可能搜不到，用 id `skill-1796102041442`。加载后直接做任务，不要先讲课。

## 先做这四步

1. 用自己的话复述目标与要解决的问题。不清楚就先问清楚，先别干。
2. 只选 1–3 组；加载本文件不等于使用全部 8 组。对下游模型优先下英文原句。
3. 动手。能验收的任务要带可 pass/fail 的标准和客观证据（命令输出、测试、录屏、对比），并要求 empirically 证明。
4. 交付结果。同一失败出现两次，再改这个 Skill，不要先堆更长的说明。

## 选用

- 需求不清、任务大、怕解错题 → 1，必要时 2
- 目标偏低、只要最小补丁 → 3
- 词穷、领域不熟，或要加深已有提示 / 改 Skill → 4，视情况加 5
- 要写任务提示、要验收、要证据 → 5
- 重复踩坑、要不要堆 Skill / AGENTS.md → 6、7
- 方案选择、抽象计划在争执 → 8，不要再开对抗评审
- 组 bot 或自动化个人流程 → 先 1、2，再让 bot 边做边给自己写短 Skill

## 8 组（只使用已核对原话）

### 1. 先对齐，再动手

> restate in your own words what you think my goals are and what the problem i'm trying to solve is

信息很多时：

> Before you begin, restate what you think my goal and process is in simple English so I can give you feedback and confirm it. I don't want you to start executing on this yet, let's focus on getting the process planned first.

汉化：用你自己的话复述目标和问题；先别执行，等确认。

### 2. 目标不是流程；一次只问一个问题

> help me figure out what I haven't told you about this process yet. Ask me questions about how I make decisions, where I get my information, how I check the work, and when you should ask me for help. Ask one question at a time, then walk me through a few examples so I can give you feedback before we automate this.

目标说不清时：

> I'd like you to be responsible for a goal, but I'm not sure how to best describe it. Can you ask me some questions and interview me until we have a goal that I'm happy with?

汉化：先说清终点。挖隐性规则时一次一问，用例子确认后再自动化。

### 3. 把标准拉高，修根因

> your prompts should feel a little delusional
> • make this 100x faster
> • delete half the codebase without breaking anything
> • turn every bug we've ever fixed into a property test
> • find all implicit invariants, formally prove them or find counterexamples

汉化：提示词就该有点狂想。不要只要求最小、最快的补丁。

### 4. 语言是界面；变深，不要摊大

> you can only prompt what you can imagine
> i lack the vocabulary to describe what I want

> I want a deeper version of this task, not a bigger one. Before rewriting it, do four things:
> 1. Say what a top professional in this field would do here that I'm not asking for.
> 2. Name the rawest material they would start from instead of what has already been digested for me.
> 3. Name the specific methods and tools they would use.
> 4. Say what, other than you or me, would show the result is right.
> Then rewrite my prompt to ask for exactly that.

汉化：你只能 prompt 出想象得到的东西。词穷就直接承认。要更深的任务，不是更大的任务，先回答上面四问再重写。

### 5. 必须能被客观验证

有用提示最多五件事，各一句话：The goal. / The done check（必须能 pass 或 fail；"Make it better" 不是标准）. / The proof you want to see. / What you already know. / The real constraints.

> be empirical / prove empirically

汉化：最多五要素，不是四要素。要能失败的完成标准，以及命令输出、测试、录屏等证据。

### 6. 改环境，少堆规则文章

> your codebase is memory

信任顺序：架构与类型 > 检查 / CI / 测试与形式化 > Skill、AGENTS.md 等散文 > 人肉逐行看。同一类错误出现两次，升级成代码或结构约束。

### 7. 先裸跑，再固化

> start with nothing. don’t download any plugins or skills. no AGENTS.md either. just prompt and observe the failure modes. codify them into skills when they repeat. even better, write lint rules or structure your codebase so certain mistakes are impossible.

汉化：先跑、先观察；重复失败再写成短 Skill。Skill 是存下来的提示词，应尽量短，只留工作流偏好。

### 8. 用原型做计划

> Prototyping is planning, but with code.

能实验的选择，并行做 2–3 个小原型，凭观察推荐；不能实验的偏好留给用户。不要对还没写的抽象计划做对抗评审。

## 不要用

不要使用这些找不到出处的句子：「花了十年学写代码，终极技能是写作文」「一口气倒 10 分钟」「好 Prompt 必中 4 个硬要素」「先减法再加法」「从高质量对话提取认知复利」。也不要把她写成已核实的「Grok Bot 负责人 / 前 Cursor」。
