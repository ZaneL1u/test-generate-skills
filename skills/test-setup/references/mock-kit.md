# 共享 Mock Kit 模板 / Shared Mock Kit Templates

共享测试包里 mock 层与 mount/render 助手的可复制实现。原理见 test-gen skill 的 `references/mocking.md`。

## 目录

- [fixtures（单一数据源）](#fixtures单一数据源)
- [MSW handlers + Node server（单测）](#msw-handlers--node-server单测)
- [installApiMocks（e2e，page.route）](#installapimockse2epageroute)
- [mount / render 助手](#mount--render-助手)

## fixtures（单一数据源）

```ts
// mocks/fixtures/chat.ts
export const chatStreamAnswer = '我们先分析题目给出的条件。'

// 还原真实 SSE 协议样子；makeChatSSE 是参数化版本，按用例捏回答/追问/失败
export function makeChatSSE(opts: { answer: string }): string {
  return chunkText(opts.answer).map(c => `data: ${JSON.stringify({ content: c })}\n\n`).join('')
}
export const chatStreamFixture = makeChatSSE({ answer: chatStreamAnswer })

function chunkText(t: string): string[] { return t.match(/.{1,8}/g) ?? [t] }
```

```ts
// mocks/index.ts — 聚合导出，单测与 e2e 共用
export * from './fixtures/chat'
export { handlers } from './handlers'
```

## MSW handlers + Node server（单测）

```ts
// mocks/handlers/chat.ts
import { http, HttpResponse } from 'msw'
import { chatStreamFixture } from '../fixtures/chat'

export const chatHandlers = [
  http.post('*/api/chat', () => new HttpResponse(chatStreamFixture, {
    headers: { 'Content-Type': 'text/event-stream' },
  })),
]
```

```ts
// mocks/handlers/index.ts
import { chatHandlers } from './chat'
export const handlers = [...chatHandlers]
```

```ts
// mocks/node.ts
import { setupServer } from 'msw/node'
import { handlers } from './handlers'
export const server = setupServer(...handlers)
```

```ts
// mocks/base.ts
export const MOCK_API_BASE = 'https://mock.api'
```

## installApiMocks（e2e，page.route）

```ts
// playwright/mocks.ts
import type { Page, Route } from '@playwright/test'
import { chatStreamFixture } from '../mocks/fixtures/chat'

export type SSEResult = { status?: number, body?: string }
export type SSEResponder = string | ((ctx: { url: string, callIndex: number }) => string | SSEResult)

function resolve(r: SSEResponder, ctx: { url: string, callIndex: number }): SSEResult {
  const out = typeof r === 'function' ? r(ctx) : r
  return typeof out === 'string' ? { body: out } : out
}

export async function installApiMocks(page: Page, options: { chat?: SSEResponder } = {}): Promise<void> {
  let chatCallIndex = 0
  // 前缀相同的接口合并成一条 route，进来按 URL 区分，避免通配误吞
  await page.route('**/api/chat**', (route: Route) => {
    const result = resolve(options.chat ?? chatStreamFixture, { url: route.request().url(), callIndex: chatCallIndex++ })
    return route.fulfill({ status: result.status ?? 200, contentType: 'text/event-stream', body: result.body ?? '' })
  })
}
```

## mount / render 助手

### Vue（@vue/test-utils + pinia）

```ts
import type { ComponentMountingOptions } from '@vue/test-utils'
import type { Component } from 'vue'
import { mount } from '@vue/test-utils'
import { createPinia } from 'pinia'

export function mountWithPlugins<C extends Component>(component: C, options: ComponentMountingOptions<C> & { pinia?: any } = {}) {
  const { pinia = createPinia(), global, ...rest } = options as any
  return mount(component, { ...rest, global: { ...global, plugins: [pinia, ...(global?.plugins ?? [])] } })
}
export { mount } from '@vue/test-utils'
```

### React（@testing-library/react + providers）

```tsx
import type { ReactElement } from 'react'
import { render } from '@testing-library/react'

export function renderWithProviders(ui: ReactElement, { providers = (c: ReactElement) => c } = {}) {
  return render(providers(ui)) // providers 里包 store/router/queryClient 等
}
export * from '@testing-library/react'
```
