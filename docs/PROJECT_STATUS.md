# FretVela 项目状态与交接报告

## 当前状态

2026-12-16 · MVP 0.2.5 在几何指型、按弦查找和 Explorer 补充三全音的增四度、减五度名称。几何页按方向显示常规弦组及跨 G–B 分界的品差，含隔弦示例。每方向仍为 27 图，判题及存储不变。

2026-12-15 · MVP 0.2.4 已发布。[6d9b2d5](https://github.com/xyang2316/fretvela/commit/6d9b2d5d7594f4a6ea3ab13aed4447eabea016cb) 引入双向几何指型、落日紫主题和首页快捷入口。Pages 首页显示 0.2.4，四项运行资源逐字节匹配本地测试版本。详见 [设计与测试](INTERVAL_UI.md)。原定 0.2.4 修复项尚未完成，后续版本号待定。

## 0.2.3 历史交接摘要

- 2026-12-13 完成首次全库审查。审查基准为 [main 的 506e93e](https://github.com/xyang2316/fretvela/tree/506e93ec659ee03b2996ba8bb655dedeff77ceb6)，应用版本为 MVP 0.2.3。下文源码链接固定到该提交。
- 音名、音程、Explorer、速查、音名统计和设置已有实现。GitHub Pages 四个运行文件与基准一致。浏览器及真机验收仍待完成。
- 优先处理综合题型覆盖不足、刷新后统计失真、提前结束丢记录和备份无法恢复。此次只增加报告，未修复上述问题。
- 建议首个开发 PR 使用 `fix/mixed-interval-distribution`，同时提交出题覆盖率回归测试。版本规划均为建议，尚未确定发布日程。

### 后续开发者与 AI Agent 的维护约定

1. 开工前阅读本文及 [当前 README](../README.md)，核对最新 main、相关 PR 和实际源码。历史审查结果以所列提交为准。
2. 项目所有者已授权测试通过后直接合并到 main、部署并核对线上版本，无需等待人工评审或另开 PR。
3. 重要改动随代码同步更新交接摘要、受影响章节及下方记录。用户可见功能、运行或部署方式变化时同步更新 README。
4. 记录日期、提交或 PR、已完成内容、设计决策及理由、兼容性影响、验证结果和遗留事项。区分建议、已采纳、已实现、已验证及已部署。待办完成后关联证据，保留历史基准。
5. 提交或 PR 说明包含目的、涉及文件、测试结果、已知限制及必要的回滚方法。数据结构变动需说明旧数据迁移和恢复方式。

| 日期 | 进展与决策 | 依据 | 后续事项 |
|---|---|---|---|
| 2026-12-15 | 发布几何图及新版主题，更新自主合并授权 | [#2](https://github.com/xyang2316/fretvela/pull/2) | 真机、离线升级与历史 P1 待办 |
| 2026-12-13 | 建立审查基线。项目所有者要求独立分支、PR 和持续更新文档 | [506e93e](https://github.com/xyang2316/fretvela/commit/506e93ec659ee03b2996ba8bb655dedeff77ceb6) 及本次交接要求 | 以下 P1–P3 均待处理 |

## 1. 仓库与架构

[基准文件树](https://github.com/xyang2316/fretvela/tree/506e93ec659ee03b2996ba8bb655dedeff77ceb6) 共 5 个受管文件，已全部检查。没有 package.json、构建配置、后端、数据库配置、测试目录或 GitHub Actions 工作流。

| 文件 | 职责 |
|---|---|
| [index.html](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html) | HTML、CSS、全部练习逻辑、统计、设置、音频及更新 |
| [sw.js](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/sw.js) | Service Worker、Cache API、离线回退 |
| [manifest.webmanifest](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/manifest.webmanifest) | 启动路径、作用域、独立窗口及主题 |
| [icon.svg](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/icon.svg) | 应用图标 |
| [README.md](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/README.md) | 功能、限制、运行与部署说明 |

应用以原生 HTML、CSS 变量、媒体查询和 JavaScript 实现。未发现第三方运行时依赖。[go() 和 render()](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L8-L9) 通过隐藏或显示 DOM 容器切换 Practice、Intervals、Reference、Progress、Settings，使用 innerHTML 和内联事件构建界面。Explorer 属于 Intervals。指板由 SVG 绘制，数据保存在浏览器 localStorage。

[单音](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L5) 与 [双音](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L26) 均即时生成 22050 Hz、16 位单声道 PCM WAV，通过 Blob URL 和 HTML Audio 播放。单音按 MIDI 缓存，音程依次播放两个音。

## 2. 功能清单

以下“已实现”表示有对应源码。运行验证范围见第 6 节。

### 音名练习 Practice

[配置与出题](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L4-L6) 使用标准调弦，从第 1 到第 6 弦的 MIDI 值为 `[64,59,55,50,45,40]`。音级按 `(midi[p.s] + p.f) % 12` 计算。每根选中琴弦覆盖 1–12 品，全选共 72 个位置。可全局打乱或逐弦打乱。

[答题界面与计时](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L7-L10) 高亮位置并标注弦、品。支持自然音、升降号及等音判定。默认 10 秒，0 表示不限时。超时标记首次失败，仍允许重试或揭示答案。记录首次正确与用时，支持自动播放和答对后自动前进。[会话恢复](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L43) 可接续进度，当前题状态有缺口，见 P1-02。

### 音程练习 Intervals

[题库与生成器](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L14-L22) 使用六弦 0–12 品共 78 个位置。位置题筛选 1–12 半音，支持上行、下行、双向。难度包括同弦、相邻同品、相邻错品、隔一弦、跨 G–B、综合。题数可选 10、20、30、50，默认 20。

| 模式 | 任务 | [判题规则](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L27-L28) |
|---|---|---|
| A | 识别两位置的音程 | 比较绝对半音距离 |
| B | 点击目标位置 | 比较完整 MIDI 音高，同音高的其他位置也接受 |
| C | 从根音、方向和音程推导音名 | 比较目标音级，独立生成，不受位置难度限制 |
| D | 根据根音及两个位置推导音名 | 比较目标音级 |
| Mixed | 循环 A、B、C、D | 沿用对应判题规则，覆盖偏差见 P1-01 |

[练习界面](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L26-L32) 支持计时、重试、反馈、揭示、双音播放及自动前进。A/D 可以切换指板，B 始终显示，C 不显示。音程首页展示已归档答案数。

### Explorer 与 Reference

- [Explorer](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L23-L31) 可点选根音、音程及方向，切换指型、音程图、音名图，查看音程速查表。
- [Reference](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L35-L41) 提供六弦 0–12 品音名表，突出自然音，支持升号、降号或两者并列。12 张指型卡覆盖小二度至纯八度，可切换根音弦及方向。参考根音固定第 6 品，目标限于前后 4 品。同品上行跨一弦通常为纯四度，跨两弦为小七度，跨 G–B 减一半音。

### Progress 与 Settings

[stats()](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L11) 汇总音名历史与当前轮记录，显示今日题数、累计题数、首次正确率、平均用时、分弦正确率、指板热力图和最近 14 轮已完成练习。今日题数按会话开始日期归类。

[音程历史](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L27-L31) 每题仅存 `mode, n, ok, seconds`。可据此计算分题型、分音程正确率与平均用时，当前进度页尚未实现。缺少日期、方向、难度、具体位置与批次标识，历史数据无法可靠还原按日、逐轮或分弦统计。

[外观与设置](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L1-L4) 使用 tr() 提供英文、简体中文，支持浅色、深色、跟随系统、图标导航和紧凑横屏布局。[设置页](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L12) 提供选弦、顺序、0–120 秒计时、自动音频、自动下一题及 JSON 导出。部分文本仍为英文，例如 [音程退出确认](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L31) 的 “End session?”。

## 3. 数据与恢复边界

| localStorage 键 | 内容 | JSON 导出 |
|---|---|---|
| fv-config | 通用与音名配置 | 是 |
| fv-history | 已完成音名会话 | 是 |
| fv-session | 当前音名会话 | 是 |
| fv-interval-config | 音程配置 | 否 |
| fv-interval-history | 已归档音程答案 | 否 |
| fv-interval-session | 当前音程会话 | 否 |

依据为 [音名读写](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L4-L6)、[backup()](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L12)、[音程读写](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L16-L17) 和 [归档逻辑](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L29-L30)。没有导入界面、恢复处理或备份格式版本。仓库未实现账户、云端存储和跨设备同步，是否需要这些能力尚待产品决策。

## 4. 问题清单与验收建议

优先级为审查建议。前三项通过原始逻辑复现，其余依据静态检查，未在真机触发。

### P1-01 综合练习中题型与音程固定配对

[ivStart()](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L21) 用同一个全局序号 i 选择题型和音程。题型取 i 对 4 的余数，C 取 i 对 12 的余数加 1，位置题取 i 对可用音程桶数量的余数。默认同弦难度有 12 个桶。选择 Mixed、双向、50 题，按题型汇总生成结果如下。

| 题型 | 半音数 | 音程 |
|---|---|---|
| A | 1、5、9 | m2、P4、M6 |
| B | 2、6、10 | M2、TT、m7 |
| C | 3、7、11 | m3、P5、M7 |
| D | 4、8、12 | M3、m6、P8 |

重复开局只会改变位置等随机项。建议各题型独立维护可用音程队列，用完再打乱。验收时默认配置 48 题应覆盖 4 × 12 个组合，限制难度下按实际可用集合检查，并测试短轮次。

### P1-02 刷新后答错标记和耗时重置

[音名状态](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L4-L6) 将 wrong、elapsed 放在 session 外，persist() 只写 session。[恢复逻辑](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L43) 未恢复这两个变量。模拟第 0 题已用 5 秒并答错，重新载入后索引仍为 0，wrong 从 true 变为 false，elapsed 从 5 变为 0。再次答对可能计为首次正确。[音程](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L16-L17) 保存 wrong，但 ivElapsed 仍独立于会话。

建议持久化当前题的答题阶段、错误状态及有效用时。验证重载前后计分一致、已答题不重复归档，并覆盖旧会话兼容。

### P1-03 提前结束音程练习丢失本轮答案

[ivNext() 与 ivExit()](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L27-L30) 仅在整轮结束时将 records 追加至 ihist。空历史下揭示第一题答案、前进再退出，历史长度为 0，会话为 null。建议默认保存已完成题目，明确提供放弃选项，区分提前结束与正常结束，验证两种路径均不重复计数。

### P1-04 备份不完整，无法从应用恢复

[backup()](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L12) 只序列化 `{cfg, hist, session}`。建议覆盖第 3 节全部六项、加入格式版本和导入前校验。验证导出再导入内容一致、旧版文件可识别、无效文件不会覆盖已有记录。

### P2 与 P3

| 编号 | 发现与依据 | 建议和验证方式 |
|---|---|---|
| P2-01 | [write()](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L4) 忽略写入异常，[设置页](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L12) 固定显示自动保存 | 模拟禁用存储及配额不足，明确告知用户哪些数据未保存 |
| P2-02 | [sw.js](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/sw.js) 缓存名为 fretvela-v013，应用为 0.2.3。安装缓存 ./ 和 ./index.html，导航更新后者，离线优先匹配原请求，根路径可能回退旧内容 | 统一 HTML 缓存键，定义升级策略。测试旧版安装、联网升级、断网后由两个路径重启。缓存名差异本身不能证明线上缓存过期 |
| P2-03 | [音名计时](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L10) 未检查 document.hidden，[音程计时](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L32) 有检查 | 明确后台计时规则，验证切换应用、锁屏与返回 |
| P2-04 | [音程播放](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L26) 忽略 play() 异常，[单音播放](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L5) 有提示 | 统一错误反馈，测试浏览器拒绝播放 |
| P3-01 | [index.html](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html) 仅 44 个物理行，第 6、12、31、43 行分别集中多个生命周期操作、设置与备份、音程界面及恢复与更新 | 先补测试，再分模块，减少单次审查涉及的无关逻辑 |

## 5. README 一致性

| 基准 README | 核对结果 |
|---|---|
| [版本及技术栈](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/README.md#L7-L11) | 页脚和 VERSION 均为 0.2.3，原生技术栈、本地存储与 WAV 描述准确 |
| [音名练习](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/README.md#L15-L22) | 位置数量、选弦、顺序、等音、计时、重试及自动前进一致。应注明刷新边界 |
| [音程与探索](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/README.md#L24-L32) | 四题型、综合轮换、六档难度及探索视图一致。未说明 P1-01 和提前退出行为 |
| [速查](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/README.md#L34-L39) | 音名、指型范围及跨弦规律一致 |
| [统计与设置](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/README.md#L41-L47) | 音名统计及导出范围准确。会话保存未涵盖全部题目状态 |
| [PWA](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/README.md#L49-L54) | 注册、预缓存、网络优先及更新检查有对应实现，离线升级待验收 |
| [剩余工作](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/README.md#L56-L63) | 缺少完整备份恢复、音程统计、自动化测试和 CI 的描述准确 |
| [部署与结构](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/README.md#L65-L78) | 静态运行方式和文件布局准确。此前未验证的线上文件已在本次核对 |

建议 README 补充已知限制、数据保留规则、部署验证日期及本文入口，并随测试、发布、缓存升级和贡献流程落地而更新。

## 6. 部署与验证范围

在仓库根目录运行 `python3 -m http.server 8000`，打开 <http://localhost:8000/>。无需 npm 安装或构建。Service Worker 需要 HTTPS 或 localhost。

[线上 GitHub Pages](https://xyang2316.github.io/fretvela/) 在 2026-12-13 的检查中可访问。逐个下载下列文件并与基准提交计算 SHA-256，四项均一致。仅证明检查时的文件内容。仓库未提供 Pages 后台发布分支或自动发布规则的证据。

| 线上文件 | 与仓库相同的 SHA-256 |
|---|---|
| index.html | 4b3545fb0ef045c1cb92fb9a8435e2fb5385ffa10e479f85e72891ec9d527574 |
| sw.js | 808aa89f4c92b9ce4bc27d8afa649b8c9778799a873da6cef1c6a2dc5fca856c |
| manifest.webmanifest | 7d067bad7b9a96bda4de6fc62a16d575e8920e6aba646f88a8ef44d9b621fcbd |
| icon.svg | 90764633468778ccceb1994ceaa36334a2c49f30956a4085a72e741219688f13 |

[更新逻辑](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/index.html#L43) 在启动、重新可见、恢复联网及手动操作时检查版本。请求带 check 参数的 HTML，提取 MVP 版本并与 VERSION 比较。发现不同版本后，手动检查直接重载，自动检查先请求用户确认。[Service Worker](https://github.com/xyang2316/fretvela/blob/506e93ec659ee03b2996ba8bb655dedeff77ceb6/sw.js) 预缓存静态文件、清理旧缓存、对同源 GET 网络优先，检查请求失败时返回 503。

**已验证**：完整文件树、README、脚本语法、72 个音名位置、P1-01 至 P1-03、线上文件散列及原审查工作区干净。逻辑验证使用 Node.js 执行原始脚本，在内存中模拟浏览器接口和存储，未向仓库添加测试。

**待验证**：浏览器端到端交互、iPhone/iPad/Android 真机、移动音频自动播放、PWA 安装、断网启动及跨版本更新、各尺寸横竖屏布局、长期大数据量历史记录。

## 7. 后续开发建议

| 建议阶段 | 内容与完成条件 |
|---|---|
| v0.2.4 正确性与稳定性 | 优先处理第 4 节 P1，再处理 P2。每个修复附复现用例及回归测试，建立 CI |
| v0.3.0 数据与进度 | 完成六项数据备份、校验恢复及旧数据迁移。为新音程记录增加日期、批次、难度和方向，支持分题型、分音程、每日统计及薄弱项分析。旧数据缺失字段标为未知 |
| v0.4.0 个性化训练 | 在统计可靠后评估错题、薄弱品位与音程专项、自定义范围、间隔重复和按历史表现调整权重。均未实现 |

### 架构演进建议

保留原生 JavaScript 和静态部署。优先提取 music.js（音高和位置）、storage.js（存储、备份与迁移）、intervals.js（生成、判题及会话）。每次拆分同步更新 Service Worker 预缓存并验证离线启动。以下为建议目录，尚未创建。

```text
css/
  base.css  practice.css  responsive.css
js/
  app.js  music.js  practice.js  intervals.js  reference.js
  statistics.js  storage.js  audio.js  i18n.js  update.js
tests/
  music.test.js  practice.test.js  intervals.test.js  storage.test.js
```

后续独立分支示例包括 `fix/session-persistence`、`feature/backup-restore`、`feature/interval-statistics`、`refactor/extract-music-engine`、`test/practice-regression` 和 `docs/update-development-status`。每个 PR 保持一个可单独验证的目标。
