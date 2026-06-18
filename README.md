# test-generate-skills

> Agent skills for **deciding, generating, and setting up** frontend tests — unit (Vitest/Jest) vs end-to-end (Playwright/Cypress) — built on a battle-tested "unit guards the parts, e2e guards the assembled whole" philosophy with a single-source mock layer.
>
> 一套用于前端测试的 [Agent Skills](https://agentskills.io)：**判定 + 生成 + 接入**。判定哪些写单测、哪些写 e2e，按项目栈生成可运行用例，并能为新项目从零搭好测试架构。框架无关（Vue/React、Vitest/Jest、Playwright/Cypress），mock 单一数据源。

兼容 Claude Code、Cursor、Codex、Copilot 等 [70+ agents](https://github.com/vercel-labs/skills#supported-agents)，通过开放的 [`npx skills`](https://github.com/vercel-labs/skills) 生态分发。

## Skills

| Skill | 命令 | 做什么 |
|-------|------|--------|
| [`test-gen`](skills/test-gen/SKILL.md) | `/test-gen` | 把功能点/测试 case/源码贴进来，判定单测 vs e2e，并行生成可运行测试代码。不清楚就提问。 |
| [`test-setup`](skills/test-setup/SKILL.md) | `/test-setup` | 参照推荐架构，为项目从零配置单测 + e2e + 共享 mock 层 + CI，产出"怎么跑"报告。 |

两个 skill 都要求 agent **多开上下文并行执行**（探测 / 生成 / 接入分别 fan-out 子代理）。

## Install / 安装

用 [`npx skills`](https://github.com/vercel-labs/skills)（Vercel Labs 的开放 skills 包管理器，GitHub 即 registry）：

```bash
# 安装全部 skills（自动检测你的 agent 并放到对应目录）
npx skills add ZaneL1u/test-generate-skills

# 只装其中一个
npx skills add ZaneL1u/test-generate-skills --skill test-gen
npx skills add ZaneL1u/test-generate-skills --skill test-setup

# 指定 agent（如 Cursor / Claude Code）
npx skills add ZaneL1u/test-generate-skills -a cursor -a claude-code

# 全局安装（对所有项目可用）
npx skills add ZaneL1u/test-generate-skills -g

# 先看看仓库里有哪些 skill
npx skills add ZaneL1u/test-generate-skills --list
```

安装后在 agent 里直接用 `/test-gen`、`/test-setup`，或描述需求（如"帮这个功能补测试""给这个项目配 e2e"）自动触发。

### 手动安装（不用 npx）

把对应 skill 目录拷到你 agent 的 skills 目录即可（保留 `SKILL.md` + `references/`）：

| Agent | 项目级 | 全局 |
|-------|--------|------|
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.codex/skills/` | `~/.codex/skills/` |

```bash
git clone https://github.com/ZaneL1u/test-generate-skills
cp -r test-generate-skills/skills/test-gen   <your-project>/.cursor/skills/
cp -r test-generate-skills/skills/test-setup <your-project>/.cursor/skills/
```

## 设计理念

可验证性在 AI 时代不再是加分项，而是工程目的本身——人已经读不过来 AI 写的代码，质量保证必须从"人来读"转移到"机器来验证"。

- **单测保零件，e2e 保装起来能转。** 前端绝大多数 bug 是"连错了"而非"算错了"，而这恰是单测的盲区、AI 代码的高发区。
- **mock 单一数据源**：单测与 e2e 两条轨道吃同一份 fixtures，改协议只改一处。
- **e2e 走网络层拦截，不用 Service Worker**：自签 https + fetch 包裹监控下 SW 不稳，这是踩过坑的选择。
- **断言锁"当前真实行为"，不锁"理想规格"**：测试第一职责是回归保护，拦住"我不小心弄坏了"。
- **不为测试在业务代码塞后门**：进入特殊界面复用 app 自己的 dev 调试入口。

完整理念见 [`examples/onion-learning-reference.md`](examples/onion-learning-reference.md)（真实落地案例）。

## 结构

```
test-generate-skills/
├── skills/
│   ├── test-gen/
│   │   ├── SKILL.md
│   │   └── references/        # decision-framework / conventions-unit / conventions-e2e / mocking
│   └── test-setup/
│       ├── SKILL.md
│       └── references/        # blueprint / config-vitest / config-playwright / mock-kit / ci
└── examples/
    └── onion-learning-reference.md   # 这套架构的真实落地参考
```

## 贡献 / Contributing

欢迎 PR。新增/修改 skill 后确保 `SKILL.md` frontmatter 含合法的 `name` 与 `description`（这是 `npx skills` 的发现与触发依据）。

## License

[MIT](LICENSE)
