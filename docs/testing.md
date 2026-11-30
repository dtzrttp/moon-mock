# 验证范围与复现

2026-11-23 的本地验证使用固定编译器 `moonc v0.10.18+6c83a7f62`，覆盖 JS 与 Windows native。普通项目测试与微基准分开执行，基准不会增加普通测试的通过数量。

| 范围 | 每个后端的实际结果 | 复现 |
| --- | --- | --- |
| 主分支全仓测试 | JS 210/210；Windows native 210/210 | `moon test --target js --deny-warn` 或 `--target native` |
| 主分支静态检查/构建 | JS/native 各自成功，且 `--deny-warn` | `moon check`、`moon build`，指定 `--target` |
| 新增 CLI 检查/批量工作流 | JS/native 各执行29条子进程命令并通过 | `node tools/workflow-smoke.mjs js` 或 `native` |
| 主分支独立消费方 | JS/native 各1/1，实际生成并导入匹配器、调用历史 | `node tools/main-consumer-smoke.mjs js` 或 `native` |
| 主分支兼容消费方 | JS/native 各10/10，覆盖先前生成 API | `node tools/consumer-smoke.mjs js` 或 `native` |
| 主分支发行 ZIP 的全新消费方 | JS/native 各10/10；这是当前工作树打包，不是重新发布 | `node tools/package-smoke.mjs js` 或 `native` |
| 当前 CLI 兼容脚本 | JS/native 各23条命令通过 | `node tools/cli-smoke.mjs js` 或 `native` |
| 公开0.1.0历史验证 | 独立消费方、发行 ZIP 各10/10；注册表样例10/10 | 见 `release.md` 及 2026-11-22 提交记录 |
| 公开0.2.0注册表验证 | 公开安装CLI并生成/检查三份mock；JS/native消费方各10/10 | `node tools/registry-smoke.mjs 0.2.0`；证据见 `releases/0.2.0-install.json` |
| 公开0.2.1注册表验证 | RC1工具链下从公开注册表安装CLI并生成/检查三份mock；JS/native消费方各10/10 | `node tools/registry-smoke.mjs 0.2.1`；证据见 `releases/0.2.1-install.json` |
| 真实项目固定版本接入（历史） | Exa SDK 2/2；moondb 5/5 | 见 adoption.md；不代表本轮 main 新增API |

## 2026-11-24 本地复核补充

为本轮仓库文档自查，在 Windows 本地重新运行固定工具链和核心命令。`moon version --all` 报告 `moon 0.1.20261028`、`moonc v0.10.18+6c83a7f62`；`moon fmt --check`、JS/native 各自的 `moon check --deny-warn` 和 `moon build --deny-warn` 成功；`moon test --target js --deny-warn` 与 native 对应命令均为210/210通过、0失败。仓库结构、提交身份、Markdown 本地链接与许可证静态检查使用 `node tools/repository-check.mjs`，最终结果见[当前验收自查](acceptance.md)。本次复验未重新运行扩展 CLI、消费方、基准或公开注册表脚本；这些项目仍以表中和下文原有日期及证据为准。

截至2026-11-24，源码规模通过 `git ls-files '*.mbt'` 对 Git 跟踪文件逐行统计：84个文件、9248行。互斥分类为：实现与应用示例28个/3356行，测试38个/4646行，基准5个/245行，`tools/fixtures/` 中的解析器输入夹具5个/165行，首行带 `由 moon-mock 生成` 标记的示例 mock 8个/836行。非生成部分为8412行；此前把生成文件计入测试并将非生成代码误拆为6908/1504的口径已更正。统计包含注释与空行；按 LF 换行计数，非换行结尾的最后一行也计入；不含 `.mbti`、Markdown、JavaScript脚本、未跟踪文件和构建产物。分组规则及逐项仓库复核见[当前验收自查](acceptance.md)。

消费方脚本须先构建对应目标的 CLI。打包脚本自行创建 ZIP，并在新目录验证发行包构建。native 打包脚本进一步安装 CLI 到临时 bin 后运行帮助命令。ZIP 检查覆盖 LICENSE、清单、缓存排除和路径越界。发行包测试与源码消费方有相同的十项测试，表中分别记录两种分发方式。

验收复核将96种签名放进同一消费模块，经实际编译器检查生成的每个实现，并调用其中一个同步方法。该检查补充原有96种签名单测的解析及确定性验证。CLI 的额外用例检查路径规范化、Windows大小写及硬链接，确保输入源码不会被输出覆盖。

2026-11-24已实际执行 `node tools/registry-smoke.mjs 0.2.0`，从公开注册表独立下载 CLI 与运行库，生成并检查三份 mock，再对同一组十项测试执行 JS/native 验证，各10/10通过。消费工作区没有本地模块替换；元数据、依赖树和输出见[发行记录](release.md)及脱敏证据文件。0.1.0的同类结果保留为历史记录。Linux CI另实际执行每后端22条CLI命令，比Windows少一项大小写别名检查。

## 参考模型和变更测试

- `runtime/model_test.mbt` 为64个固定种子分别登记24条区间预期，然后进行300次调用，总计19200次，与独立数组模型对照选择结果、错误码、上下限和实际次数。
- 同文件另用32个固定种子构造16步顺序组，每个进行400次调用，共12800次，对照顺序游标、次数上限和可选步骤。
- `generator/robustness_test.mbt` 构造同步/异步、标签/位置参数、六类参数与四类返回的96种签名，检查确定性输出。60次损坏输入后均接着生成合法接口，验证错误不会污染下次调用。
- 菱形继承的辅助文件排列变化应得到相同源码。循环和缺失父 trait 返回可定位诊断。同名方法冲突须包含两个声明的位置。

以上方法属于固定种子的参考模型测试与输入变更测试。它们覆盖明确列出的状态组合，持续的覆盖率引导模糊测试仍是后续工程方向。

## 生命周期和极值

- 可选次数、零次禁止、区间上下限、无上限、Int32 上界计数饱和。
- 参数不符、调用过多和顺序阻塞均不会记录捕获。或组合只通知实际选中的分支。
- 32个异步协作任务共享方法，选择及计数发生在回调挂起前。错误、取消和关闭作用域继续沿用原来的传播规则。
- 控制器登记失败不改变已有预期或序列。跨控制器共享顺序组会被明确拒绝。
- 128层继承限制、空/损坏声明、非法生成类型名、辅助源码语法错误及对应来源位置。
- main后续优化增加64层类型嵌套边界：64层参数和返回值可生成，65层及函数/可选类型混合超限返回resource_limit；随后合法生成正常。该限制约束解析后AST转译，未宣称限制官方解析器的所有资源消耗。
- 延迟诊断保留完整说明顺序，不重复调用谓词；顺序/次数错误不渲染参数，失败调用不增加次数。
- Unicode、引号和换行可通过标准 JSON 编码输出。统计快照和捕获数组副本不随之后的计数或数组修改而变化。
- 通用匹配器覆盖空/边界区间、Unicode 标量长度、前后缀和子串、Option/Result、元组投影、重复值的一一无序分配、空数组、数量上限、短路选择及数组修改通知回归。
- 调用历史覆盖默认关闭、缓冲区覆盖/丢弃计数、清理后的序号连续、独立快照、成功与拒绝错误码、异步作用域核对和固定种子参考模型。历史结构没有原始实参字段。
- CLI 工作流覆盖重复JSON键、浮点舍入版本号、未知字段、资源上限、绝对/逃逸路径、重复输出、内容相同的硬链接别名、Windows非法文件名、缺失辅助源码、单项生成失败不落盘、第二输出只读时的部分写入状态报告、损坏语法 JSON 诊断、缺失文件诊断、无效 UTF-8 与超过4MiB输入。上述脚本是有限场景测试，不是模糊测试。

## 已知验证边界

JS 与 native 均覆盖协作式异步执行。操作系统多线程共享 mock 的同步语义尚未支持。moondb 自身使用较新的 `#derive`，接入用隔离的0.10.20编译器运行，并接受本运行库两条旧式 derive 弃用警告。Windows native 的上游 async C 文件会产生 EINVAL 宏重定义警告。

同步 `moonbitlang/x/fs@0.5.1` 没有文件大小元数据或有界流式读取 API；CLI 在读入后检查4MiB上限，不能防止超大不可信文件在读取阶段造成峰值内存消耗。批次多文件写入也不是事务，部分状态由 JSON 报告暴露。

真实项目接入固定了源码版本，验证的是使用方业务调用和生成的替身是否互相兼容。外部接口的长期网络服务可用性不属于这组离线测试的验收条件。

## 2026-11-30：MoonBit 1.0 RC1 工具链复核

本轮将独立安装的官方工具链固定为 `moon 0.1.20261126` / `moonc v1.0.0-rc1+3c0520448`，没有覆盖原全局工具链。更新至官方 `moonbitlang/parser@0.4.9`、`moonbitlang/lexer@0.4.5`，以兼容 RC1 的语法树与传递依赖。

| 实际命令 | 结果 |
| --- | --- |
| `moon version --all` | 报告 Moon `0.1.20261126`、编译器 `v1.0.0-rc1+3c0520448` |
| `moon update` | 成功，依赖索引与符号更新完成 |
| `moon fmt --check` | 成功 |
| `moon check --target js --deny-warn`；`moon check --target native --deny-warn` | 两个命令均成功，无 MoonBit 警告 |
| `moon test --target js --deny-warn`；`moon test --target native --deny-warn` | 每个目标 211/211 通过，0 失败 |
| `moon build --target js --deny-warn`；`moon build --target native --deny-warn` | 两个命令均成功 |
| `node tools/repository-check.mjs` | 检查 147 个跟踪文件及 64 个本地文档链接，通过 |
| `node tools/cli-smoke.mjs js` / `native` | 每个目标 23 条命令通过 |
| `node tools/workflow-smoke.mjs js` / `native` | 每个目标 29 条命令通过 |
| `node tools/main-consumer-smoke.mjs js` / `native` | 每个目标 1/1 通过 |
| `node tools/consumer-smoke.mjs js` / `native` | 每个目标 10/10 通过 |
| `moon bench runtime generator --target js --release --deny-warn --build-only`；相同命令使用 `--target native` | 两后端基准构建成功；native 编译上游 async C 文件有 `EINVAL` 宏重定义警告 |
| `node tools/package-smoke.mjs js` / `native` | 每个目标从源码 ZIP 解压后构建与消费 10/10 通过 |

首次独立 JS 消费方运行在下载既有依赖时遇到 TLS 连接提前关闭；不改源码重试后通过，随后 JS/native 消费方及打包测试均通过。Windows native 编译上游 async C 代码仍输出原有 `EINVAL` 宏重定义提示；MoonBit `--deny-warn` 检查和测试均无警告。公开 Mooncakes `0.2.0` 保留为先前 `0.10.18` 工具链下的历史发行证据；当前版本 `0.2.1` 已使用 RC1 工具链发布，元数据和独立消费测试见 `release.md`。

同一提交 `22b77bcb79a03383f3bbb795a75554a22d408b37` 的 [GitHub Actions 运行 46378321250](https://github.com/dtzrttp/moon-mock/actions/runs/46378321250) 已在 Ubuntu 完成：JS job 用时 1分02秒，native job 用时 3分18秒，两个 job 均成功。远程工作流实际执行了固定版本安装、格式检查、JS/native 静态检查、全量测试、构建、CLI/批量流程、消费方、基准构建及 ZIP 消费检查。

同日，版本更新提交 `d049513c4468255734c8e858154ed8967c1fd63b` 的 [GitHub Actions 运行 46380537158](https://github.com/dtzrttp/moon-mock/actions/runs/46380537158) 也已完成，JS/native 两个 job 均成功。该提交把 `moon.mod` 更新为 `0.2.1` 并固定 RC1 兼容依赖；`moon publish` 正式发布后，`node tools/registry-smoke.mjs 0.2.1` 从公开注册表重新安装包，双后端消费测试各10/10通过，原始证据见 `releases/0.2.1-install.json`。

## 2026-11-30：0.2.2 安装说明修复验证

把 `moon.mod` 升至 `0.2.2` 后，仓库检查捕获了 README 中旧的 `0.2.1` 安装版本。统一版本后检查通过。Windows 本地实际运行了 `moon fmt --check` 和 JS/native 的 `moon check`、`moon test`、`moon build`（加 `--deny-warn`），两个目标各 211/211 通过。对事务、传输、订单和缓存四个示例包分别执行 `moon test`，每个目标合计 30/30 通过。这 30 项包含在全仓 211 项中。[发行源码 CI](https://github.com/dtzrttp/moon-mock/actions/runs/46448868891)

正式发布后，`node tools/registry-smoke.mjs 0.2.2` 的 JS/native 独立消费测试各 10/10 通过。实际执行 README 的 `moon add dtzrttp/moon-mock@0.2.2`，并核对下载包中的两条安装命令和许可文件。[安装证据](releases/0.2.2-install.json)
