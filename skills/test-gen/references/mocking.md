# Mock 与 fixtures：单一数据源 / Single-Source Mocking

这是整套体系最值得讲的一块。结论先行：**单测与 e2e 走两条 mock 轨道，但吃同一份 fixtures。**

- 单测轨：MSW 的 Node server（jsdom 里拦截 axios/fetch）。
- e2e 轨：浏览器**网络层**拦截（Playwright `page.route` / Cypress `cy.intercept`），**不依赖 Service Worker**。
- 共用：两轨都引同一份 `fixtures/`，断言文案也从 fixture 导出。

## 目录

- [为什么 e2e 不用 MSW 浏览器 worker](#为什么-e2e-不用-msw-浏览器-worker)
- [fixtures 单一数据源](#fixtures-单一数据源)
- [单测轨：MSW Node server](#单测轨msw-node-server)
- [e2e 轨：page.route](#e2e-轨pageroute)
- [新增一个接口 mock 的步骤](#新增一个接口-mock-的步骤)

## 为什么 e2e 不用 MSW 浏览器 worker

按常理 e2e 也想用 MSW 的 `setupWorker`（Service Worker 拦截），更统一。但真跑起来，SW 这条路在如下环境**不稳**：自签 https（SW 脚本拉取被证书卡）、页面注入了会包裹 `window.fetch` 的监控/调试工具（eruda、错误监控）。

改用网络层拦截（`page.route` / `cy.intercept`）最稳：在浏览器网络层拦，不依赖 SW、不受 https 证书与 fetch 包裹影响，还顺手给了 MSW worker 不好做的能力——**按"第几次调用"返回不同结果**（失败重试序列）。

## fixtures 单一数据源

mock 数据只放一处（共享测试包的 `fixtures/`），单测的 MSW handler 引它，e2e 的 `page.route` 也引它，连断言用的回答正文都从 fixture 导出。

```ts
// fixtures/chat.ts
export const chatStreamAnswer = '我们先分析题目给出的条件。'

export const chatStreamFixture: string = buildChatSSE([
  { chatId: 'chat-1', content: `{"type":"explain","options":"..."}#<end>#\n` },
  ...chunkText(chatStreamAnswer).map(content => ({ content })),
])

// 参数化版本，按用例捏出想要的回答/追问/失败状态
export function makeChatSSE(opts: { answer: string }): string { /* ... */ }
```

好处：mock 数据只有一个源头。接口协议改了，只改 fixture 一处，单测和 e2e 一起跟着变，不会出现两边各写一份、改了一边忘了另一边。

## 单测轨：MSW Node server

```ts
// setup（在 setupFiles 里）
import { afterAll, afterEach, beforeAll } from 'vitest'
import { server } from './mocks/node' // setupServer(...handlers)

beforeAll(() => server.listen({ onUnhandledRequest: 'error' })) // 漏 mock 当场红，杜绝"假通过"
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

`onUnhandledRequest: 'error'`：只要有请求没被 handler 命中就当场报错。别配成 `bypass`（放过去走真网络）——那会制造"假通过"。验证机制要不留情面。
把请求层基址固定为某个 mock 根域（如 `https://mock.api`）+ handler 通配匹配，保证单测请求一定落在 mock 域。

## e2e 轨：page.route

```ts
// playwright/mocks.ts
import type { Page, Route } from '@playwright/test'
import { chatStreamFixture } from '../fixtures/chat'

export type SSEResponder = string | ((ctx: { url: string, callIndex: number }) => string | { status?: number, body?: string })

export async function installApiMocks(page: Page, options: { chat?: SSEResponder } = {}): Promise<void> {
  let chatCallIndex = 0
  await page.route('**/api/chat**', (route: Route) => {
    const responder = options.chat ?? chatStreamFixture
    const out = typeof responder === 'function' ? responder({ url: route.request().url(), callIndex: chatCallIndex++ }) : responder
    const result = typeof out === 'string' ? { body: out } : out
    return route.fulfill({ status: result.status ?? 200, contentType: 'text/event-stream', body: result.body ?? '' })
  })
}
```

> 前缀相同的接口（如 `chat` 与 `chatAgain`）**合并成一条 route**，进来按 URL 区分，避免 `chat*` 通配把 `chatAgain` 也吞了的注册顺序坑。

## 新增一个接口 mock 的步骤

1. 在 `fixtures/` 加数据并导出（含断言要用的文案）。
2. 在 MSW handlers 加一条（单测用）。
3. 在 `installApiMocks` 的 options 加可选项并注册 route（e2e 用）。
4. 注意前缀相同的接口合并注册按 URL 分流。
