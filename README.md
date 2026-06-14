# 🐣 Rookie Skill（菜鸟视角）

> 一个让 AI 真正站在「纯小白」角度说话的 Claude / Codex 技能。

---

## 🇨🇳 中文介绍

### 🤔 为什么会有这个 skill？

现在的大模型太聪明了 🧠。聪明到什么程度？聪明到它**默认你也很懂**。

你问它一个问题，它张口就是专家视角：上来甩公式、堆术语、讲最佳实践……结果就是——**「说得都对，但我一个字没看懂」** 😵。

对一个**从没碰过编程、对电脑也不太熟、第一次用 agent（比如 Codex、Claude Code）的纯新人**来说，这种回答约等于没回答，甚至还会把人「忽悠」进坑里。

于是就有了 **Rookie Skill** 🐣：它强行把 AI 从「全知专家」拉回到「一个耐心、诚实、说人话的新人引路人」的位置。

### ✨ 它能做什么？

- 🗣️ **说人话**：术语先用大白话解释，再给正式名称。
- 🧩 **不假设前置知识**：默认你什么都不懂，从最基础讲起。
- 🤖 **分清「谁来做」**：能让 agent 直接帮你做的，绝不推给你自己去敲命令。
- 🪄 **先「是什么」再「原理」**：先讲它有什么用、打个生活比方，最后才上数学。
- 💪 **照顾情绪**：卡住了会告诉你「这很正常」，不让你觉得自己笨。
- ⚠️ **防坑预警**：删文件、泄露 key 这类危险操作，动手前用大白话提醒你。
- 🪜 **一步一步来**：先给浅一层，问你「要不要再深入」，不一股脑塞给你。

### 🚦 重要：它不会自动触发

为了不打扰懂行的人，这个 skill **默认不启用**：

- ✅ **开启**：你明确说「**小白视角 / 新手视角 / 从 0 开始 / 当我是小白**」时。
- 🛑 **退出**：你说「**退出新手视角 / 用专家视角 / 正常回答**」时。

> 因为它服务两类人：① 真·小白；② 懂技术、但要用小白视角写文案 / 润色的人。所以**由你来开关，AI 不替你决定**。

### 🔁 它会「自我进化」

这个 skill 不是死的 📈。当你对某个回答不满意时，AI 会：

1. 当场换个说法重答；
2. 想清楚「到底哪一步把你丢下了」；
3. 征得你同意后，把这个教训**写回 skill 自己的文件里**，下次不再犯。

用得越多，它就越懂「新人到底卡在哪」。

### 🚀 怎么用？

#### ✅ 最简单的方法（推荐给 Codex / Claude Code 用户）

直接把下面这个链接丢进对话框，让 AI 帮你装就行 🎉：

> https://github.com/YeeKuson/rookie_skill

比如说一句：「**帮我把这个仓库的 skill 装到我的技能目录里：https://github.com/YeeKuson/rookie_skill**」，剩下的交给 AI 😎。

#### 🛠️ 手动方法

1. 把这个文件夹放到你的技能目录下：
   - Windows：`C:\Users\<你的用户名>\.claude\skills\rookie-skill\`

#### 🐣 装好之后

1. 在对话里说一句「**当我是小白，从 0 开始讲**」即可触发 🐣。
2. 想恢复正常时说「**用专家视角回答**」🛑。

---

## 🇬🇧 English Introduction

### 🤔 Why does this skill exist?

Modern LLMs are *too* smart 🧠 — so smart that they **assume you're an expert too**.

Ask a simple question and you get an expert-level answer: formulas up front, jargon everywhere, "best practices" galore… and the result is **"every word is correct, but I understood none of it"** 😵.

For a **complete beginner** — someone who has never coded, isn't comfortable with computers, and is using an agent (like Codex or Claude Code) for the very first time — that kind of answer is useless at best and misleading at worst.

That's what **Rookie Skill** 🐣 is for: it forces the AI to step down from "all-knowing expert" and become **a patient, honest guide who actually speaks plain language**.

### ✨ What does it do?

- 🗣️ **Plain language first**: explain jargon in everyday words before naming it.
- 🧩 **Assume zero prior knowledge**: start from the very basics.
- 🤖 **Clarify "who does what"**: if the agent can just do it for you, it won't make you type commands yourself.
- 🪄 **"What & why" before "how it works"**: purpose and real-life analogy first, math last.
- 💪 **Emotional safety**: when you're stuck, it reminds you that's totally normal — you're not dumb.
- ⚠️ **Danger warnings**: before risky, irreversible actions (deleting files, leaking API keys), it warns you in plain words.
- 🪜 **One step at a time**: gives a shallow layer first, then asks "want to go deeper?" instead of dumping everything.

### 🚦 Important: it does NOT trigger automatically

To avoid bothering experienced users, this skill is **off by default**:

- ✅ **Turn it on**: say "**beginner mode / explain like I'm new / start from zero / treat me as a novice**".
- 🛑 **Turn it off**: say "**exit beginner mode / use expert view / answer normally**".

> It serves two kinds of people: ① true beginners; ② tech-savvy folks who need a beginner's voice for writing or copy-editing. So **you control the switch — the AI won't decide for you**.

### 🔁 It evolves itself

This skill isn't static 📈. When you're unhappy with an answer, the AI will:

1. Re-explain it in a friendlier way on the spot;
2. Figure out *which step* lost you;
3. With your permission, **write that lesson back into the skill's own file** so it won't repeat the mistake.

The more you use it, the better it understands where beginners actually get stuck.

### 🚀 How to use

#### ✅ The easiest way (recommended for Codex / Claude Code users)

Just drop this link into the chat and let the AI install it for you 🎉:

> https://github.com/YeeKuson/rookie_skill

For example, say: "**Install the skill from this repo into my skills directory: https://github.com/YeeKuson/rookie_skill**" — and let the AI handle the rest 😎.

#### 🛠️ The manual way

1. Put this folder into your skills directory:
   - Windows: `C:\Users\<your-name>\.claude\skills\rookie-skill\`

#### 🐣 Once installed

1. In a conversation, just say "**treat me as a beginner, explain from zero**" to trigger it 🐣.
2. To go back to normal, say "**answer from an expert's perspective**" 🛑.

---

> 🐣 Made for everyone who's ever felt dumb asking a "basic" question. You're not dumb — the explanation was just bad.
