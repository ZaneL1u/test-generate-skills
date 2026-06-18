# 单测编写规范 / Unit Test Conventions

按**项目实际探测到的栈**选对应模板（Step 0）。先复用项目已有的 helper/mount 工具与命名，再考虑新写。

## 目录

- [通用约定](#通用约定)
- [纯逻辑 / store / composable·hook](#纯逻辑--store--composablehook)
- [Vue 组件（Vitest）](#vue-组件vitest)
- [React 组件（Vitest / Jest + Testing Library）](#react-组件vitest--jest--testing-library)
- [网络数据](#网络数据)
- [命名与落点](#命名与落点)

## 通用约定

- 单测环境 jsdom / happy-dom；逻辑无 DOM 时用 node 环境更快。
- 用例间状态隔离：每个用例新建 store/pinia/容器，`clearMocks`。
- 断言用稳定信号（语义文本、稳定 class/testid），别依赖易变 DOM 结构。
- 网络由 mock 接管（见 `mocking.md`），**不要**直接 mock `axios`/`fetch` 本体——那样会绕过真实请求链路。

## 纯逻辑 / store / composable·hook

```ts
import { describe, expect, it } from 'vitest' // Jest 下从全局取，无需 import

describe('parseAnswer', () => {
  it('把响应文本解析为结构化对象', () => {
    const result = parseAnswer('{"type":"explain"}#<end>#\nbody')
    expect(result.type).toBe('explain')
    expect(result.content).toContain('body')
  })
})
```

Pinia store：`setActivePinia(createPinia())` 后直接用 store；或在组件场景用挂载助手。
Vue composable / React hook：用框架对应的测试方式触发状态变化后断言（React 用 `@testing-library/react` 的 `renderHook`）。

## Vue 组件（Vitest）

优先复用项目里的挂载助手（自动装 pinia/router/i18n）。没有就用 `@vue/test-utils`：

```ts
import { mount } from '@vue/test-utils'
import { createPinia } from 'pinia'
import { describe, expect, it } from 'vitest'
import AnswerBubble from '../AnswerBubble.vue'

function mountWithPlugins(component, options = {}) {
  const { global, ...rest } = options
  return mount(component, { ...rest, global: { ...global, plugins: [createPinia(), ...(global?.plugins ?? [])] } })
}

describe('AnswerBubble', () => {
  it('failed 为 true 时展示失败态', () => {
    const wrapper = mountWithPlugins(AnswerBubble, { props: { failed: true } })
    expect(wrapper.find('.bubble__failed').exists()).toBe(true)
  })

  it('点击重试会 emit retry', async () => {
    const wrapper = mountWithPlugins(AnswerBubble, { props: { failed: true } })
    await wrapper.find('.retry-btn').trigger('click')
    expect(wrapper.emitted('retry')).toBeTruthy()
  })
})
```

## React 组件（Vitest / Jest + Testing Library）

```tsx
import { fireEvent, render, screen } from '@testing-library/react'
import { describe, expect, it, vi } from 'vitest'
import { AnswerBubble } from '../AnswerBubble'

describe('AnswerBubble', () => {
  it('failed 为 true 时展示失败态', () => {
    render(<AnswerBubble failed />)
    expect(screen.getByText('生成失败')).toBeInTheDocument()
  })

  it('点击重试会调用 onRetry', () => {
    const onRetry = vi.fn() // Jest: jest.fn()
    render(<AnswerBubble failed onRetry={onRetry} />)
    fireEvent.click(screen.getByRole('button', { name: '重新生成' }))
    expect(onRetry).toHaveBeenCalled()
  })
})
```

> 用户交互优先用 Testing Library 的语义查询（role/text/label），少依赖 class。

## 网络数据

详见 `mocking.md`。单测推荐 MSW Node server，`onUnhandledRequest: 'error'`（漏 mock 当场红）。单个用例临时覆盖某接口用 `server.use(...)`，`afterEach` reset。

## 命名与落点

跟随项目现有约定；无约定时：

| 类型 | 位置 | 命名 |
|------|------|------|
| 单测 | `src/**/__tests__/` 或与源码同级 | `<name>.spec.ts(x)` / `.test.ts(x)` |
| mount/工具助手 | 共享测试包或 `test/` | 复用优先 |

单测 include 限定 `src/**`，避免误收 e2e 的 `*.spec.ts`（e2e 在独立目录）。
