# 接入蓝图 / Setup Blueprint

把推荐测试架构接入目标项目的完整指南。配置代码见同目录 `config-vitest.md`、`config-playwright.md`、`mock-kit.md`，CI 见 `ci.md`。

## 目录

- [整体设计原则](#整体设计原则)
- [共享测试包结构](#共享测试包结构)
- [场景 A：已有共享 kit 的 monorepo 接新 app](#场景-a已有共享-kit-的-monorepo-接新-app)
- [场景 B：从零搭建](#场景-b从零搭建)
- [双轨 mock 设计](#双轨-mock-设计)
- [常见坑](#常见坑)

## 整体设计原则

**公共的东西抽进共享包，各 app 只写自己的用例。** 不抽的话，下一个 app 接测试又得把 mock 怎么配、覆盖率 reporter 怎么选、e2e 的 baseURL 怎么拼从头趟一遍。抽出来后，新 app 接入 ≈ 两个三五行配置 + 几条用例。收益在第二、三个 app 接入时显现。

单包项目不必建共享包，把同样的东西放进项目内 `test/` 目录即可。

## 共享测试包结构

```
packages/test-kit/                 # 单包项目则为 <root>/test/
├── package.json                   # name: @your-scope/test-kit，子路径 exports
└── src/
    ├── mocks/
    │   ├── base.ts                # MOCK_API_BASE 常量
    │   ├── node.ts                # MSW setupServer（单测）
    │   ├── index.ts               # 聚合 fixtures + handlers + 构造器
    │   ├── fixtures/              # 假数据单一来源（按接口域分文件）
    │   └── handlers/              # MSW handlers（按域分文件，index 聚合）
    ├── vitest/
    │   ├── preset.ts              # defineVitestPreset()
    │   ├── setup.ts               # MSW 生命周期 listen/reset/close
    │   └── setup-env.ts           # jsdom 缺失 API 兜底（必须最先执行）
    ├── playwright/
    │   ├── preset.ts              # definePlaywrightPreset()
    │   └── mocks.ts               # installApiMocks(page, options)（page.route）
    └── mount/
        └── index.ts               # Vue: mountWithPlugins / React: renderWithProviders
```

子路径 `exports`（供各 app 精确 import）：`./mocks`、`./mocks/node`、`./vitest/preset`、`./vitest/setup`、`./vitest/setup-env`、`./playwright/preset`、`./playwright/mocks`、`./mount`。

## 场景 A：已有共享 kit 的 monorepo 接新 app

共享 kit 已存在，照清单走：

1. `package.json` 加共享 kit 依赖（`workspace:^`）+ runner + 框架测试 utils + MSW + jsdom，补 `test`/`test:coverage`/`test:e2e` 等 scripts。
2. 写 `vitest.config.ts`：把 app 的 bundler 配置和共享 unit preset 合并，app 特有覆盖率排除项在这里加。
3. 写 `playwright.config.ts`：共享 e2e preset，`baseURL`/`https` 跟 app 对齐。
4. mock 数据放共享 kit 的 fixtures/handlers，单测 e2e 共用，不在 app 里另起炉灶。
5. 单测放 `src/**/__tests__/`，e2e 放 `e2e/`，先覆盖核心链路与失败路径，断言锁当前真实行为。
6. CI 若用 turbo `--affected` 之类自动发现机制则无需改动。

## 场景 B：从零搭建

### B-1 monorepo（pnpm/turbo、npm/yarn workspaces）

1. 建 `packages/test-kit`（或等价共享包），按上面结构把 mock 层、preset、mount 助手放进去。模板见各 config 文件。
2. 接入点对齐目标仓库：
   - `MOCK_API_BASE` 与请求层基址的注入方式（按项目请求层调整，把 axios/fetch base 指向 mock 域）。
   - e2e preset 的 `baseURL`（含部署前缀，按项目改）。
   - unit preset 的 `server.deps.inline`（Vitest）/ transform 范围，覆盖 workspace 内源码包别名。
3. 各 app 走场景 A 清单。
4. CI 按 `ci.md` 配。

### B-2 单包项目

不建共享包，preset/mocks/mount 放进 `test/`，配置引本地路径。CI 用单包版（去掉增量，直接 `vitest run` + `playwright test`）。

## 双轨 mock 设计

- **单测轨**：MSW Node server。setup 里 `server.listen({ onUnhandledRequest: 'error' })`（漏 mock 当场红），`afterEach` reset，`afterAll` close。请求基址固定到 mock 域 + handler 通配匹配。
- **e2e 轨**：Playwright `page.route`（或 Cypress `cy.intercept`）。浏览器网络层拦截，不依赖 Service Worker。前缀相同接口合并成一条 route 按 URL 分流；支持按 `callIndex` 返回不同结果（失败重试序列）。
- **共用**：两轨都引 `fixtures/`，断言文案也从 fixture 导出。改协议只改一处。

细节与原理见 test-gen skill 的 `references/mocking.md`。

## 常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| jsdom 报 matchMedia/Observer 未定义 | 业务模块顶层就实例化了这些 API | `setup-env` 必须排在 setupFiles **最前** |
| workspace 源码包 require .scss/.vue 报错 | 被外部化没走转译 | Vitest `server.deps.inline` 加对应包名正则 |
| e2e dev server 起不来 / 404 | baseURL 前缀或 https 与 bundler 不一致 | `baseURL`/`https` 对齐 app 配置 |
| MSW worker 在自签 https 下注册失败 | SW 脚本拉取被证书卡、被监控包裹 fetch 干扰 | e2e 改用 `page.route`，不用 worker |
| `chat*` 通配把 `chatAgain` 也吞了 | 两条 route 注册顺序 | 合并成一条，进来按 URL 区分 |
| 单测误收 e2e 的 spec | include 太宽 | unit include 限定 `src/**`，e2e 放独立目录 |
