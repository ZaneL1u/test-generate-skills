# Vitest 配置模板 / Vitest Config Templates

可复制模板。版本以目标仓库 lockfile / 现有依赖为准，**不要臆造**。

## 目录

- [app vitest.config.ts](#app-vitestconfigts)
- [共享 unit preset](#共享-unit-preset)
- [setup-env（必须最先执行）](#setup-env必须最先执行)
- [setup（MSW 生命周期）](#setupmsw-生命周期)
- [Jest 项目](#jest-项目)

## app vitest.config.ts

复用 app 自身 bundler 配置（含别名/插件等），再合并共享 unit preset：

```ts
import { defineVitestPreset } from '@your-scope/test-kit/vitest/preset'
import { defineConfig, mergeConfig } from 'vitest/config'
import viteConfig from './vite.config'

export default defineConfig(env => mergeConfig(
  viteConfig(env),
  {
    test: defineVitestPreset({
      coverageExclude: [
        // app 特有的第三方重度集成层 / 生成产物
        // 'src/editor/**',
        'src/**/*.d.ts',
      ],
    }),
  },
))
```

## 共享 unit preset

```ts
import type { InlineConfig } from 'vitest/node'

export interface VitestPresetOptions {
  setup?: boolean
  setupFiles?: string[]
  coverageInclude?: string[]
  coverageExclude?: string[]
}

export function defineVitestPreset(options: VitestPresetOptions = {}): InlineConfig {
  const { setup = true, setupFiles = [], coverageInclude = ['src/**'], coverageExclude = [] } = options
  return {
    environment: 'jsdom', // React 也可用 'happy-dom'
    globals: true,
    clearMocks: true,
    include: ['src/**/*.{test,spec}.?(c|m)[jt]s?(x)'], // 只跑 src，避免误收 e2e
    setupFiles: [
      ...(setup ? ['@your-scope/test-kit/vitest/setup-env', '@your-scope/test-kit/vitest/setup'] : []),
      ...setupFiles,
    ],
    server: {
      deps: {
        // 让 workspace 源码包走转译（含 .scss/.vue 等），按目标仓库别名调整
        inline: [/^@your-scope\//],
      },
    },
    coverage: {
      provider: 'v8',
      reporter: ['text', 'text-summary', 'html', 'lcov', 'cobertura'],
      reportsDirectory: 'coverage',
      include: coverageInclude,
      exclude: ['**/*.d.ts', '**/__tests__/**', '**/*.{test,spec}.?(c|m)[jt]s?(x)', 'src/main.*', 'src/**/*.stories.*', ...coverageExclude],
    },
  }
}
```

## setup-env（必须最先执行）

jsdom 不实现 matchMedia / IntersectionObserver / ResizeObserver，而部分依赖在模块顶层就实例化它们，故纯副作用兜底、排在 setupFiles 最前：

```ts
function ensureMatchMedia(): void {
  if (typeof window === 'undefined' || window.matchMedia) return
  window.matchMedia = (query: string) => ({
    matches: false, media: query, onchange: null,
    addListener: () => {}, removeListener: () => {},
    addEventListener: () => {}, removeEventListener: () => {}, dispatchEvent: () => false,
  }) as MediaQueryList
}
function ensureObserver(name: 'IntersectionObserver' | 'ResizeObserver'): void {
  if (typeof globalThis !== 'undefined' && (globalThis as any)[name]) return
  class ObserverStub { observe() {} unobserve() {} disconnect() {} takeRecords() { return [] } }
  ;(globalThis as any)[name] = ObserverStub
  if (typeof window !== 'undefined') (window as any)[name] = ObserverStub
}
ensureMatchMedia()
ensureObserver('IntersectionObserver')
ensureObserver('ResizeObserver')
```

## setup（MSW 生命周期）

```ts
import { afterAll, afterEach, beforeAll } from 'vitest'
import { MOCK_API_BASE } from '../mocks/base'
import { server } from '../mocks/node'

// 把请求层基址指向 mock 域（按项目请求层调整注入方式）
// 例：configGlobal.api = MOCK_API_BASE / axios.defaults.baseURL = MOCK_API_BASE

beforeAll(() => server.listen({ onUnhandledRequest: 'error' })) // 漏 mock 当场红
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

## Jest 项目

项目已用 Jest 时不强行换 Vitest。等价做法：`jest.config` 设 `testEnvironment: 'jsdom'`、`setupFilesAfterEnv` 放 MSW 生命周期与 env 兜底、`collectCoverageFrom` 对齐 include/exclude。MSW 用法相同。
