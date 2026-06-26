# 🍮 Caramel Pudding · 焦糖布丁文案引擎

> 把「卖产品」的文案，改写成「替用户完成一项任务」的文案。
> A copywriting skill for Claude Code that lifts your copy from *what the product is* to *the job your user actually hires it to do*.

一个 [Claude Code](https://claude.com/claude-code) Skill，基于 **Jobs-to-be-Done（任务理论）**，帮你把产品/功能的卖点从「产品维度」升到「用户真实任务维度」，找到真正的对手，产出整套官网与运营海报文案。

[中文](#中文说明) · [English](#english)

---

## 中文说明

### 它解决什么问题

> 顾客要的不是电钻，是墙上那个洞。

大多数文案停在**产品维度**——「零基础学琴」「版型修身」「透气干爽」「高性价比」「一站式」。问题是：任何同行复制粘贴就能抢走你，没有护城河。

这个 skill 帮你做一件事：把「产品」和「用户真正想完成的任务」分离，**升维**，找到不同维度上真正的对手，写出竞品抄不走的文案。

| 产品维度（廉价、可替代） | 任务维度（升维后、有护城河） |
|------------------------|---------------------------|
| 钢琴课：零基础也能学 | 学钢琴的孩子不会变坏 |
| 羽绒服：版型修身、90 绒 | 不显矮的羽绒服 |
| 纸尿裤：透气干爽 | 和孩子一起睡个踏实觉 |
| 高铁：又快又准点 | Be there·真实抵达 |

### 它怎么工作

三段式工作流，**两个人类确认点不能跳**：

```
① 了解背景 → 对齐理解（你确认）
        ↓
② 探索真实任务 → 升维四步法，给 3–5 个任务框架（你挑选）
        ↓
③ 生成全套文案 → 官网 + 运营海报，每个文案位给 2–3 个方向
```

最值钱的是第②步——选错维度，后面写得再漂亮也是廉价文案。

### 安装

把整个仓库 clone 到 Claude Code 的 skills 目录即可：

```bash
git clone https://github.com/pantsbang-yannik/caramel-pudding-skill.git ~/.claude/skills/caramel-pudding
```

或手动把 `SKILL.md` 和 `references/` 复制到 `~/.claude/skills/caramel-pudding/` 下。重启 Claude Code 后即可生效。

### 怎么用

直接对 Claude 说你的需求，命中即自动触发，例如：

- 「帮我把这些功能写成宣传语」
- 「这个产品官网文案太平了，重写一下」
- 「用焦糖布丁理论 / 任务理论帮我重新定位」

或贴上你的产品介绍、功能清单、现有文案、官网链接，它会自动接住。

### 文件结构

| 文件 | 作用 |
|------|------|
| `SKILL.md` | 方法骨架：核心理论、升维四步法、三阶段流程、输出格式 |
| `references/playbook.md` | 实操手册：逐级升维走查、各文案位写作要点、端到端样例 |

### 理论出处与致谢

「焦糖布丁理论」是对经典 **Jobs-to-be-Done（JTBD，任务理论）** 的一种通俗讲法，本 skill 把它工程化成一套可执行的文案工作流。理论根基来自：

- Theodore Levitt 的名言 *"People don't want a quarter-inch drill, they want a quarter-inch hole."*（顾客要的不是电钻，是洞）
- Clayton Christensen 的 **Jobs-to-be-Done** 框架与「奶昔实验」

本仓库不声称对上述理论的学术原创，只提供一套把它落地到文案写作的方法与提示词。

### 许可证

[MIT](./LICENSE)

---

## English

A [Claude Code](https://claude.com/claude-code) skill that rewrites product copy through the lens of **Jobs-to-be-Done (JTBD)**.

> People don't want a quarter-inch drill — they want a quarter-inch hole.

Most copy stays at the **product level** ("beginner-friendly", "slim fit", "breathable", "best value") — anything a competitor can copy-paste and steal. This skill separates *the product* from *the job the user is actually trying to get done*, climbs to a higher altitude, finds the real competitor on that level, and writes copy that rivals can't clone.

| Product level (cheap, replaceable) | Job level (defensible) |
|-----------------------------------|------------------------|
| Piano lessons: "easy for beginners" | "Kids who play piano don't go bad" |
| Down jacket: "slim fit, 90% down" | "The down jacket that won't make you look short" |
| High-speed rail: "fast & on time" | "Be there — actually present" |

### How it works

A three-stage workflow with **two mandatory human checkpoints**:

1. **Understand & align** — figure out what the product is, who the user is, and the brand's red lines → you confirm.
2. **Explore the real job** — climb the JTBD ladder, produce 3–5 candidate job frames → you pick one.
3. **Generate the copy** — full landing-page copy + promo-poster copy, 2–3 directions per slot.

### Install

```bash
git clone https://github.com/pantsbang-yannik/caramel-pudding-skill.git ~/.claude/skills/caramel-pudding
```

Or copy `SKILL.md` and `references/` into `~/.claude/skills/caramel-pudding/`. Restart Claude Code to load it.

### Usage

Just describe what you need — the skill triggers automatically. For example: *"turn these features into marketing copy"*, *"my landing page copy is flat, rewrite it"*, or *"reposition this product using Jobs-to-be-Done."* Paste your product details, feature list, existing copy, or a site URL and it takes over.

> **Note:** the bundled theory and examples are written in Chinese. The method works in any language, but the reference material is most useful to Chinese readers.

### Credits

"Caramel Pudding theory" is a plain-language take on the classic **Jobs-to-be-Done** framework. It builds on Theodore Levitt's drill-and-hole insight and Clayton Christensen's JTBD work and "milkshake experiment". This repo makes no claim of academic originality over those ideas — it simply packages them into an executable copywriting workflow.

### License

[MIT](./LICENSE)
