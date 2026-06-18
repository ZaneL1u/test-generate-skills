# Playwright 配置模板 / Playwright Config Templates

可复制模板。版本以目标仓库 lockfile 为准。

## 目录

- [app playwright.config.ts](#app-playwrightconfigts)
- [共享 e2e preset](#共享-e2e-preset)
- [package.json scripts](#packagejson-scripts)

## app playwright.config.ts

```ts
import { definePlaywrightPreset } from '@your-scope/test-kit/playwright/preset'
import { defineConfig } from '@playwright/test'

export default defineConfig(
  definePlaywrightPreset({
    buildName: '<app-name>',  // 用于拼 baseURL 部署前缀，按项目改
    https: false,             // app 的 dev server 开了 https 就同步开
  }),
)
```

## 共享 e2e preset

```ts
import type { PlaywrightTestConfig } from '@playwright/test'
import process from 'node:process'
import { devices } from '@playwright/test'

export interface PlaywrightPresetOptions {
  buildName: string
  port?: number
  command?: string
  testDir?: string
  https?: boolean
  /** baseURL 路径前缀，默认 `/<buildName>/`，按部署改 */
  basePath?: string
}

export function definePlaywrightPreset(options: PlaywrightPresetOptions): PlaywrightTestConfig {
  const {
    buildName,
    port = 5173,
    command = `npm run dev -- --port ${port} --strictPort`, // pnpm/yarn 按项目改
    testDir = 'e2e',
    https = false,
    basePath = `/${buildName}/`,
  } = options

  const isCI = !!process.env.CI
  const protocol = https ? 'https' : 'http'
  const baseURL = `${protocol}://localhost:${port}${basePath}`

  return {
    testDir,
    fullyParallel: true,
    forbidOnly: isCI,
    retries: isCI ? 2 : 0,
    workers: isCI ? 1 : undefined,
    reporter: isCI ? [['list'], ['html', { open: 'never' }]] : 'list',
    use: {
      baseURL,
      headless: !process.env.HEADED, // 本地 HEADED=1 有头跑，无需改命令
      trace: 'on-first-retry',
      ignoreHTTPSErrors: https,
    },
    projects: [{
      name: 'chromium',
      use: {
        ...devices['Desktop Chrome'],
        // 自签 https 下 SW 脚本拉取不受 ignoreHTTPSErrors 影响，需浏览器级 flag
        ...(https ? { launchOptions: { args: ['--ignore-certificate-errors'] } } : {}),
      },
    }],
    webServer: {
      command,
      url: baseURL,
      reuseExistingServer: !isCI, // 本地复用已开 server，CI 每次新起
      timeout: 120 * 1000,
      ignoreHTTPSErrors: https,
    },
  }
}
```

> dev server 由 `webServer` 自动拉起，无需手动 `npm run dev`。

## package.json scripts

```jsonc
{
  "scripts": {
    "test": "vitest run",
    "test:unit": "vitest",
    "test:coverage": "vitest run --coverage",
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "test:e2e:headed": "playwright test --headed",
    "test:e2e:debug": "playwright test --debug",
    "test:e2e:report": "playwright show-report",
    "test:e2e:codegen": "playwright codegen",
    "test:e2e:install": "playwright install --with-deps chromium"
  }
}
```

monorepo 用 turbo/nx 时，再把 `test`、`test:coverage`、`test:e2e` 注册成任务（`test:e2e` 不缓存、透传 `PLAYWRIGHT_BROWSERS_PATH`）。
