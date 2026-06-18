# e2e 编写规范 / e2e Test Conventions

默认按 Playwright 写（推荐）；项目用 Cypress 时见末尾换算说明。先复用项目已有的 `e2e/helpers.*` 与 mock 注入工具。

## 目录

- [通用约定](#通用约定)
- [基础用例（Playwright）](#基础用例playwright)
- [失败 / 序列场景](#失败--序列场景)
- [helpers](#helpers)
- [进入特殊界面的前置](#进入特殊界面的前置)
- [Cypress 换算](#cypress-换算)

## 通用约定

- e2e 放独立目录（`e2e/` 或 `tests/e2e/`），不与单测混。
- 接口 mock 在 `page.goto()` **之前**注入（见 `mocking.md` 的 `installApiMocks`）。
- 用例名写成用户视角"人话"："首次提问流式返回回答正文，并展示追问选项"。
- 断言锁当前真实行为；失败路径断言"失败态可见"+"恢复后正常态可见"两端。
- baseURL 在 config 里配好，用例用相对路径 `page.goto('/')`。

## 基础用例（Playwright）

```ts
import { chatStreamAnswer } from '@your-test-kit/mocks' // 断言文案从 fixture 导出，单一数据源
import { installApiMocks } from '@your-test-kit/playwright/mocks'
import { expect, test } from '@playwright/test'
import { openPanel } from './helpers'

test.describe('问答（接口走 mock）', () => {
  test('首次提问流式返回回答正文，并展示追问选项', async ({ page }) => {
    await installApiMocks(page)
    await page.goto('/')
    await openPanel(page)

    await expect(page.locator('.bubble.assistant').first()).toContainText(chatStreamAnswer)
    await expect(page.locator('.options-item', { hasText: 'A 选项' })).toBeVisible()
  })
})
```

## 失败 / 序列场景

网络层 mock 的杀手锏：**按"第几次调用"返回不同结果**，稳定复现"首次失败、重试成功"。

```ts
await installApiMocks(page, {
  chat: ({ callIndex }) =>
    callIndex === 0
      ? { status: 500, body: 'error' }
      : { body: makeChatSSE({ answer: '重试成功后的回答内容。' }) },
})
await page.goto('/')
await openPanel(page)

await expect(page.locator('.bubble__failed')).toBeVisible()
await page.getByText('重新生成').click()
await expect(page.locator('.bubble__failed')).toHaveCount(0)
await expect(page.locator('.bubble.assistant').last()).toContainText('重试成功后的回答内容')
```

> 这种确定性是手工测试给不了的——让真后端挂一次再恢复，麻烦且不稳定。

## helpers

每条用例都要做的前置抽进 `e2e/helpers.ts`，保持用例聚焦于"它要验证的那件事"。

```ts
import type { Page } from '@playwright/test'
import { expect } from '@playwright/test'

export async function openPanel(page: Page): Promise<void> {
  await page.getByText('打开面板').click()
  await expect(page.locator('.panel.is--open')).toBeVisible()
}
```

## 进入特殊界面的前置

进入"需要外部条件才出现的界面"（如客户端下发数据、特定登录态），**复用 app 自己的 dev 调试入口**（dev 模式下渲染的调试面板），不要为测试在业务代码里硬塞后门。验证机制不该污染被验证对象。

## Cypress 换算

| Playwright | Cypress |
|------------|---------|
| `page.goto('/')` | `cy.visit('/')` |
| `page.route('**/api/x', ...)` | `cy.intercept('**/api/x', ...)` |
| `page.getByText('x').click()` | `cy.contains('x').click()` |
| `expect(locator).toBeVisible()` | `cy.get(sel).should('be.visible')` |
| 按 callIndex 编排 | `cy.intercept` 用计数闭包或多次 `cy.intercept` |

原则不变：网络层拦截、断言锁现状、失败路径优先、用例写人话。
