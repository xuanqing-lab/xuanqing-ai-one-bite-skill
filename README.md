# 玄清「一口吃透AI」

一个帮你生成「一口吃透AI」系列小红书帖子的 OpenClaw Skill，by 玄清（xuanqing）。

## 这是什么

每篇帖子遵循固定的三层递进结构：**钩子 → 顿悟 → 落地**。第 3 段优先用「不是/其实是/你可以理解成」讲给小学生听，第 4 段保留专业信息。

适合做 AI 科普类的小红书系列内容。

## 安装

```bash
openclaw skills install xuanqing-ai-one-bite
```

或手动克隆到 `~/.openclaw/skills/` 目录下：

```bash
git clone https://github.com/xuanqing-95/xuanqing-ai-one-bite-skill.git ~/.openclaw/skills/xuanqing-ai-one-bite
```

## 使用方式

直接告诉 AI 你要生成的内容，例如：

- `每天吃透一个AI知识点｜Token`
- `帮我生成 Day 05，话题是 Temperature`
- `每天吃透一个AI知识点｜RAG 是什么`
- `一口吃透AI｜Prompt`

AI 会按模板生成一篇完整的小红书正文，包含：
- 标题（20字以内）
- 正文（`<BODY>` 内 1000 字以内，不含标题和标签）
- 大白话解释 + 自然嵌入的专业解释
- 一个今天就能做的行动
- 严格的 `COPY_TEXT` 输出结构，方便录入数据库

## 内容结构

每篇帖子包含 8 个部分：

1. **开头钩子** — 3秒抓住注意力
2. **一句话定义** — 最简单的解释
3. **大白话解释** — 用「不是/其实是/你可以理解成」讲清楚
4. **补充专业信息** — 保留 1-2 句专业解释，自然嵌入
5. **为什么重要** — 跟你有什么关系
6. **真实案例** — 看得见摸得着
7. **今日行动** — 今天就能做的一件小事
8. **标签** — 独立放进 `<TAGS>`

## 输出格式

最终输出必须严格使用下面的结构，不要在结构外添加解释：

```xml
<COPY_TEXT>
<TITLE>
Day 01 每天吃透一个AI知识点｜MCP
</TITLE>

<BODY>
这里是正文内容……
</BODY>

<TAGS>
#MCP #AI知识科普 #人工智能 #AI工具
</TAGS>
</COPY_TEXT>
```

## 知识体系

5 个圈层，60+ 个知识点：

| 圈层 | 范围 | 目标 |
|------|------|------|
| 🔵 感知层 | 第1-10篇 | 从"听说过"→"真的懂了" |
| 🟢 使用层 | 第11-25篇 | 从"会用"→"用得好" |
| 🟡 工具层 | 第26-40篇 | 认识AI生态里的各种工具 |
| 🟠 构建层 | 第41-60篇 | 从"用工具"→"搭东西" |
| 🔴 思维层 | 穿插全程 | 建立AI时代的底层认知 |

## 输出路径

默认保存到 `workspace/xuanqing-ai-one-bite/day-XX/post.md`。

如果用户指定了 Obsidian vault 路径，会保存到 vault 的 `小红书/articles/` 目录下。

## 作者

**玄清（xuanqing）** — [GitHub](https://github.com/xuanqing-95)

## 许可证

MIT
