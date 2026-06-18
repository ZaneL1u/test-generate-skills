# CI 模板 / CI Templates

GitHub Actions 与 GitLab CI 两套模板。核心诉求：**别让测试拖慢所有人。**

## 目录

- [设计要点](#设计要点)
- [GitHub Actions](#github-actions)
- [GitLab CI](#gitlab-ci)
- [monorepo 增量](#monorepo-增量)
- [Playwright 浏览器/镜像](#playwright-浏览器镜像)

## 设计要点

1. **只在该跑的时候跑**：PR/MR（目标为主干分支）+ 合并后 push。feature 分支随便 push 不必触发重测。
2. **monorepo 只跑改动相关的**：turbo/nx 的 `--affected` 基于依赖图算受影响包，未改动的不跑；改公共包则下游自动补跑。
3. **e2e 用预装浏览器的环境**：避免每次现装浏览器又慢又脆。

## GitHub Actions

`.github/workflows/test.yml`：

```yaml
name: test
on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main, develop]

jobs:
  unit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: pnpm/action-setup@v4         # npm/yarn 项目去掉
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm test:coverage            # monorepo: pnpm turbo run test:coverage --affected
      - uses: actions/upload-artifact@v4
        if: always()
        with: { name: coverage, path: '**/coverage/' }

  e2e:
    runs-on: ubuntu-latest
    container:
      image: mcr.microsoft.com/playwright:v1.60.0-jammy   # 预装浏览器 + 系统依赖
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm test:e2e                 # monorepo: pnpm turbo run test:e2e --affected --concurrency=1
      - uses: actions/upload-artifact@v4
        if: always()
        with: { name: playwright-report, path: '**/playwright-report/' }
```

## GitLab CI

`.gitlab-ci.yml`：

```yaml
stages: [test]

e2e:
  stage: test
  image: mcr.microsoft.com/playwright:v1.60.0-jammy  # 国内集群可同步到内部 registry
  variables: { GIT_DEPTH: '0' }
  before_script:
    - corepack enable && pnpm install --frozen-lockfile
  script:
    - pnpm test:e2e                 # monorepo 增量见下
  artifacts:
    when: always
    expire_in: 1 week
    paths: ['**/playwright-report/', '**/test-results/']
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event" && $CI_MERGE_REQUEST_TARGET_BRANCH_NAME =~ /^(develop|master|main)$/'
    - if: '$CI_PIPELINE_SOURCE == "push" && $CI_COMMIT_BRANCH =~ /^(develop|master|main)$/'

unit:
  stage: test
  image: node:22
  variables: { GIT_DEPTH: '0' }
  before_script:
    - corepack enable && pnpm install --frozen-lockfile
  script:
    - pnpm test:coverage
  coverage: '/All files\s+\|\s+([\d.]+)/'    # 覆盖率徽标
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura            # MR diff 行内覆盖率高亮
        path: '**/coverage/cobertura-coverage.xml'
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event" && $CI_MERGE_REQUEST_TARGET_BRANCH_NAME =~ /^(develop|master|main)$/'
    - if: '$CI_PIPELINE_SOURCE == "push" && $CI_COMMIT_BRANCH =~ /^(develop|master|main)$/'
```

## monorepo 增量

把 `script` 换成基于依赖图的增量命令，并设好 diff 基线：

```bash
# turbo（GitLab 示例）
if [ -n "$CI_MERGE_REQUEST_TARGET_BRANCH_NAME" ]; then
  git fetch --no-tags origin "$CI_MERGE_REQUEST_TARGET_BRANCH_NAME"
  export TURBO_SCM_BASE="origin/$CI_MERGE_REQUEST_TARGET_BRANCH_NAME"
elif [ -n "$CI_COMMIT_BEFORE_SHA" ] && [ "$CI_COMMIT_BEFORE_SHA" != "0000000000000000000000000000000000000000" ]; then
  export TURBO_SCM_BASE="$CI_COMMIT_BEFORE_SHA"
fi
pnpm turbo run test:e2e --affected --concurrency=1
```

GitHub Actions 下用 `turbo run ... --affected`（配 `TURBO_SCM_BASE` / `--filter=...[origin/main]`）或 nx 的 `nx affected`。

## Playwright 浏览器/镜像

- 官方镜像 `mcr.microsoft.com/playwright:<tag>` 预装浏览器 + 系统依赖，免去现装。
- 国内集群拉不动官方源时，同步 tag 到内部 registry：
  ```bash
  docker pull --platform linux/amd64 mcr.microsoft.com/playwright:<tag>
  docker tag mcr.microsoft.com/playwright:<tag> <your-registry>/playwright:<tag>
  docker push <your-registry>/playwright:<tag>
  ```
- 不用容器镜像时，CI 步骤里 `playwright install --with-deps chromium`。
- 覆盖率 reporter `['text','text-summary','html','lcov','cobertura']`：终端速览 / 本地逐行 / SonarQube / GitLab 徽标与行内高亮。
