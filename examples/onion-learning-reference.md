# 真实落地参考 / Reference Implementation

这套 skill 的设计来自一个真实生产项目的测试基建落地。本文把它作为**参考案例**记录下来，帮助你理解 skill 背后的取舍。具体内部域名/包名已脱敏为占位符。

## 背景：为什么是 e2e，而不只是单测

AI 一个下午产出的代码量，搁过去够人写一周。过去保证质量靠"人来读"，前提是写的速度和读的速度在一个量级。这个前提塌了——AI 写代码的速度甩开人 review 好几条街。

结论很硬：当人没法逐行验证代码时，质量保证必须从"人来读"转移到"机器来验证"。**可验证性不再是加分项，而是工程目的本身。**

单测保零件，但前端绝大多数 bug 不是"算错了"，是"连错了"——数据从接口回来过 store、过一串 computed、落到某个组件的某个 class 上，中间任何一环假设错位，单测全绿，页面一跑就崩。AI 对代码的理解是局部的，特别容易制造"单点都对、连起来崩"。**e2e 补的就是这块**：学真实用户打开页面、点按钮、等结果、断言看到的对不对。

## 架构形态

monorepo（pnpm workspace + turbo）。一句话：**公共的抽进共享包 `@<scope>/test-kit`，各 app 只写自己的用例。**

共享包干三件事：
1. mock 层（基于 MSW），提供 handlers 和 fixtures，单测和 e2e 共用同一份假数据。
2. 配置 preset，Vitest 一份、Playwright 一份，各 app 直接调。
3. 测试助手，如带 pinia 的 Vue 组件挂载函数。

app 这边：单测跟着源码放 `src/**/__tests__/`，e2e 放 `apps/<app>/e2e/`。两套测试，一套基建。

## 双轨 mock，一份数据

- **单测轨**：MSW Node server，`onUnhandledRequest: 'error'`（漏 mock 当场红，杜绝"假通过"）。请求基址固定到 mock 域。
- **e2e 轨**：Playwright `page.route`。一开始也想用 MSW 浏览器 worker，但 app 跑在自签 https + 注入了 eruda/错误监控（包裹 `window.fetch`），Service Worker 注册与拦截不稳、自签证书下 worker 脚本拉取被卡。换成 `page.route` 在网络层拦截，不依赖 SW、不受证书与 fetch 包裹影响，最稳。还顺手给了按"第几次调用"返回不同结果的能力（失败重试序列）。
- **共用**：两轨都引 `fixtures/`，连断言用的回答正文都从 fixture 导出。改协议只改一处。

> 埋的坑：两个前缀相同的接口（`chat` 与 `chatAgain`）分两条 `page.route` 注册时，`chat*` 通配会把 `chatAgain` 也吞了，看注册顺序脸色。合并成一条、进来按 URL 分流解决。

## 断言锁现状，不锁理想规格

维护原则写进了注释：**断言锁"当前真实行为"，不是"产品理想规格"。** 举个真实例子，追问选项满 3 个时截不截断，产品期望与代码现状有出入，断言锁的是代码现在真实在做的事，并白纸黑字写明"产品若决定改成 XX，这里要同步改"。

为什么？e2e 第一职责是回归保护，拦"别让我无意间改坏现在能跑的东西"。按理想规格写，用例从第一天就红，红到大家麻木，测试就废了。先锁现状，产品真要改行为再连用例一起改——一个是"我不小心弄坏了"，一个是"我故意改了它"，e2e 要拦的是前者。AI 改代码语境下尤其关键。

## 进入特殊界面：复用 dev 调试入口

测试环境没有客户端，怎么进到需要客户端下发数据才出现的面板？复用 app 自己的 dev 调试入口（dev 模式下渲染的调试面板，点一下模拟下发数据并展开）。**没有为测试在业务代码里硬塞后门**——验证机制不该污染被验证对象。

## CI：别让测试拖慢所有人

- 只在两个时机跑：目标为 develop/master 的 MR + 合并后 push。feature 分支随便 push 不触发。
- `turbo run test:e2e --affected` 基于依赖图只跑受影响的 app；改公共包则下游自动补跑；无 affected 空跑通过。
- diff 基线：MR 用目标分支，合并后用合并提交父节点。
- e2e 用预装浏览器的 Playwright 官方镜像（国内集群拉不动官方源 → 同步 tag 到 `<your-internal-registry>`）。

## 接入清单（新 app）

1. `package.json` 加 `@<scope>/test-kit` + 补 test scripts。
2. 写 `vitest.config.ts`：`mergeConfig` 合 app vite 配置与 `defineVitestPreset()`。
3. 写 `playwright.config.ts`：`definePlaywrightPreset({ buildName, https })` 对齐 app vite。
4. mock 数据进 test-kit fixtures/handlers，单测 e2e 共用。
5. 单测放 `src/**/__tests__/`，e2e 放 `e2e/`，先覆盖核心链路与失败路径，断言锁现状。
6. CI 不用动，turbo `--affected` 自动发现。

## 收个尾

AI 写了那么多代码，谁来看？答案是：很多代码人不必再逐行看了，但"不看"的前提是它"可被验证"。我们不再做那个一行行读代码的人，我们做那个定义"什么样才算对"、然后让机器替我们一遍遍确认它没坏的人。e2e 是这道防线里最靠外、最接近真实用户的一层——它不保证代码优雅，但它保证代码能用。在 AI 能写一切的时代，"能用"比以前任何时候都金贵。
