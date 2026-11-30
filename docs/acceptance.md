# 仓库结构与开源项目自查

本报告记录 2026-11-30（北京时间）的验收自查。九项标准来自用户提供的十一月黑客松验收指南。仓库自查方法参照 [osc2026-guide](https://github.com/Milky2018/osc2026-guide)。

## 结论

仓库与 CI 使用 `moonc v1.0.0-rc1+3c0520448`。公开发行版 `0.2.2` 已修正安装命令和依赖版本说明，双后端 CI 和独立消费测试均通过。Git 提交身份、GitHub 和 Mooncakes 活动账号均为 `dtzrttp`。GitHub 默认分支为 `main`。以下九项自查均有对应的仓库或发行证据。

2026-11-24 的自查快照记录过 README 版本状态与源码统计问题；本轮将当前编译器要求、公开发行版的历史工具链、测试结果和准确源码口径同步到 README 与本报告。旧的 2026-11-22 验收文档仍作为当时快照保存在[历史记录](acceptance-2026-11-22.md)，不再充当当前状态说明。

## 组委会验收标准对照

| 条款 | 当前证据与结果 |
| --- | --- |
| 1. MoonBit 为主要实现语言，`moonc` 不低于 1.0.0-rc1 | 核心生成器、运行库、匹配器和 CLI 均为 MoonBit；CI 固定 `moonc v1.0.0-rc1+3c0520448`，本次本地复核也使用独立安装的同版工具链。 |
| 2. GitHub 仓库公开，提交记录清晰 | [`dtzrttp/moon-mock`](https://github.com/dtzrttp/moon-mock) 为 public，默认分支 `main`；本机 GitHub 与 Mooncakes 活动账号、提交 author/committer 均核对为 `dtzrttp`。 |
| 3. 源码结构清晰并实现核心功能 | 生成器、运行时、匹配器、CLI、示例及工具分层见下文；本地和 CI 的检查、测试、构建均成功。 |
| 4. README 说明目标、安装、使用和示例 | GitHub 上的 README 与 Mooncakes 包内 README 均使用 `0.2.2` 安装命令。含最小示例、生成、检查、批量命令及可运行场景。 |
| 5. CI 覆盖检查、构建、测试 | `.github/workflows/ci.yml` 固定 RC1，检查格式、安装版本和仓库结构，在 JS/native 各执行检查、构建、测试及消费验证。[0.2.2 发行源码 CI](https://github.com/dtzrttp/moon-mock/actions/runs/46448868891) |
| 6. 至少一个可运行示例 | README 给出事务示例的 `moon run --target native ...` 和对应测试命令；`examples/` 中还有异步重试、订单补偿和缓存回源完整样例。 |
| 7. 完整测试覆盖核心路径 | 固定 RC1 下 JS/native 各 211/211 项通过；另有 CLI、工作流、独立消费、ZIP 及公开注册表消费验证，细节见[测试记录](testing.md)。 |
| 8. 发布至 mooncakes.io | `dtzrttp/moon-mock@0.2.2` 已公开发布并为最新版本。注册表元数据、校验值及双后端独立消费结果见[发行记录](release.md)和[安装证据](releases/0.2.2-install.json)。 |
| 9. 使用 OSI 认可许可证并遵守来源许可 | 根目录 `LICENSE` 为 Apache-2.0；`NOTICE.md` 记录依赖、来源、参考项目和真实 SDK 样例的许可信息，发行包保留 LICENSE/NOTICE。 |

以上是按现有证据进行的仓库本地自查，不代表组委会的最终验收决定。

## 仓库与发布状态

| 项目 | 复核结果 |
| --- | --- |
| 公开仓库 | [`dtzrttp/moon-mock`](https://github.com/dtzrttp/moon-mock)，GitHub 元数据标记为 public |
| GitHub 默认分支 | `main`；由 GitHub 仓库元数据确认 |
| MoonBit 兼容修复 | `22b77bcb79a03383f3bbb795a75554a22d408b37` 已推送至 `main`，由后续的 `0.2.1` 与 `0.2.2` 发行包含。 |
| 提交历史 | 截至 `v0.2.2` 发行源码共 38 条提交，均使用下列指定身份。 |
| 提交身份 | 当前仓库提交记录均使用 `dtzrttp <313799694+dtzrttp@users.noreply.github.com>` 作为 author 和 committer，未发现共同作者署名 |
| 当前公开发行 | Mooncakes `dtzrttp/moon-mock@0.2.2` 与 Git 标签 [`v0.2.2`](https://github.com/dtzrttp/moon-mock/tree/v0.2.2) 对应源码提交 `6bb20d971a8ca43c87a458e1a8943d5a5d5abe29`。 |
| 工具链 | `moon 0.1.20261126`，`moonc v1.0.0-rc1+3c0520448`；本地 `moon version --all` 实际输出 |
| 已验证后端 | Windows 本地与 Ubuntu CI 的 JS/native 格式、检查、211 项测试和构建。[发行源码 CI](https://github.com/dtzrttp/moon-mock/actions/runs/46448868891) |

`0.2.1` 的 Mooncakes 包内 README 曾保留 `0.2.0` 安装命令，NOTICE 列出的依赖版本也滞后。`0.2.2` 已修复这两处问题，下载包的核对结果见[安装证据](releases/0.2.2-install.json)。

## 结构检查

| 路径 | 职责与检查结果 |
| --- | --- |
| `generator/` | 读取 MoonBit 官方语法树，分析 trait、继承及诊断，并生成普通 mock 源码 |
| `runtime/` | 管理调用预期、次数、顺序、参数匹配、可选调用历史和结构化诊断 |
| `matchers/` | 提供值、组合、区间、变体、元组投影、数组及无序匹配器 |
| `cmd/moon-mock/` | 提供 `generate`、`inspect` 和 `batch` CLI |
| `examples/` | 展示事务回滚、异步传输重试、订单补偿和缓存回源 |
| `tools/` | 执行仓库静态检查、CLI/消费方/发行包验证及基准编排；脚本不替代 MoonBit 核心实现 |
| `docs/` | 收录使用说明、版本决策、测试口径、发行记录、采用和基准证据 |
| `.github/workflows/ci.yml` | 固定工具链，对 JS/native 检查格式、构建、测试、CLI 和独立消费流程 |

根目录的 `moon.mod` 声明模块名 `dtzrttp/moon-mock`、版本 `0.2.2`、仓库地址和 `Apache-2.0`，并固定依赖版本。仓库静态检查脚本检查安装命令版本、文件布局、文档链接、缓存排除、提交身份、许可证字段和常见凭证模式。

## README 与使用说明

README 说明当前公开发行版 `0.2.2`、RC1 工具链要求和已验证后端，并以表格说明源码规模和统计方法。主要内容包括以下几部分。

- 安装 CLI 与运行库、最小 mock 预期示例，以及 `generate`、`inspect`、`batch` 的用法；
- 数据库事务、异步 SDK 重试和 CI 生成文件检查三个完整场景，另有四组可运行业务示例；
- 生成器支持的签名范围、资源限制、失败行为和暂不支持能力；
- 公开版本与当前主分支的区别、双后端验证范围、真实项目接入和发行证据链接；
- 历史基准的复现入口、结果波动限制、许可证与第三方来源说明。

更详细的参数和边界见[使用指南](usage.md)、[测试口径](testing.md)和[发行记录](release.md)。

## 许可证与来源

根目录包含完整 Apache License 2.0 文本，`moon.mod` 声明同一 SPDX 标识。NOTICE 说明项目版权、MoonBit parser/lexer、`moonbitlang/x`、async、传递依赖、标准库以及用于设计参考的 GoMock/Mockall，并列出真实 SDK 接入样例的固定上游提交与许可证。已发布包的注册表元数据报告 `Apache-2.0`，发行 ZIP 保留 LICENSE 和 NOTICE。该检查确认文件和记录相符，不构成对所有依赖未来变更的自动许可监控。

## MoonBit 源码规模

以下数字以本轮修改后的 Git 跟踪源码为准。统计输入为 `git ls-files '*.mbt'`；逐文件按 LF 换行计数，末行若无换行符仍计一行。空行和注释均计入。分类互斥：先按首行生成标记识别生成 mock，再识别基准、测试后缀、非测试夹具，其余列为实现与应用示例。

| 类别 | 文件数 | 行数 | 识别规则 |
| --- | ---: | ---: | --- |
| 实现与应用示例 | 28 | 3,400 | 生成器、运行库、匹配器、CLI 和手写示例 |
| 测试 | 38 | 4,659 | `*_test.mbt` 与 `*_wbtest.mbt`，排除基准及生成 mock |
| 基准 | 5 | 245 | `*_bench_test.mbt` |
| 解析器输入夹具 | 5 | 165 | `tools/fixtures/` 中非测试后缀的 `.mbt` 源输入 |
| 生成 mock 示例 | 8 | 836 | 首行包含 `由 moon-mock 生成`，单独统计，不视为手写实现 |
| **总计** | **84** | **9,305** | 以上类别相加 |

非生成 MoonBit 源码共8,469行。`.mbti`、Markdown、JavaScript 工具、未跟踪文件和构建产物不计入。统计包括测试与空白注释，因此不能把9,305行描述成手写产品实现规模，也不能用行数替代测试质量或实际功能。

## 实际本地复核

本轮在当前工作树实际运行了以下命令：

| 命令 | 结果 |
| --- | --- |
| `moon version --all` | `moon 0.1.20261126`、`moonc v1.0.0-rc1+3c0520448` |
| `moon fmt --check` | 成功 |
| `moon check --target js --deny-warn`；`moon check --target native --deny-warn` | 两目标均成功 |
| `moon test --target js --deny-warn`；`moon test --target native --deny-warn` | 每目标 211/211 通过，0 失败 |
| `moon build --target js --deny-warn`；`moon build --target native --deny-warn` | 两目标均成功 |
| CI 扩展脚本 | CLI 每目标23条、工作流每目标29条、主分支消费1/1、兼容消费10/10、源码ZIP消费10/10 均通过 |
| `node tools/repository-check.mjs` | 通过，检查 149 个已跟踪文件和 66 个本地文档链接 |

发行源码在 GitHub Actions 运行了 CLI、批量工作流、独立消费方、基准构建和源码 ZIP 检查。Windows native 编译上游 async C 文件时有 `EINVAL` 宏重定义提示，MoonBit `--deny-warn` 检查与测试无警告。公开 `0.2.2` 的 JS/native 消费测试各通过 10 项。[测试记录](testing.md) · [发行源码 CI](https://github.com/dtzrttp/moon-mock/actions/runs/46448868891)

## 范围与剩余事项

自查未发现仓库身份、默认分支、许可证声明或本轮本地 MoonBit 检查方面的阻断项。以下事项仍需如实披露：

- 生成器暂不支持跨包 trait 类型解析、方法泛型、条件错误及 `nocancel`；具体边界见 README 和使用指南。
- JS 与 native 有验证证据；macOS 和其他后端尚未完成独立验证。
- 测试包含固定种子模型对照、签名组合、损坏输入变更和多后端消费流程；这不等于覆盖率引导 fuzzing 或独立安全审计。
- 基准是指定机器、提交和输入下的观测值，不承诺跨机器性能结论。
- 本文是工程自查记录，不预测或保证组委会最终验收结果。
