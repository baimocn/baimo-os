# 上游复用方案与对照实验

2026-12-24 · 静态源码调研 · [记忆设计](memory.md) · [应用协议](native-apps.md) · [开发路线](../ROADMAP.md)

两个项目分别提供记忆处理和应用操作能力。先评估可独立替换的部分。下列链接固定到调研快照，主分支快照与正式发行包需分别验证。尚未安装、接入真实数据、运行适配器或新增子模块。

## 1. claude-mem 能承担哪些工作

调研基线为 [thedotmack/claude-mem 2bf55e6](https://github.com/thedotmack/claude-mem/tree/2bf55e6462a308027137e636b1c2732481784b53)。隔离试验先核对 [v17.19.0 发布说明](https://github.com/thedotmack/claude-mem/releases/tag/v17.19.0) 与实际包内容，记录包校验值和差异。优先试用独立 Worker，避免把上游数据库结构写入系统契约。

| 源码观察 | 复用方式 | 需要另行保证 |
| --- | --- | --- |
| [各平台适配器](https://github.com/thedotmack/claude-mem/tree/2bf55e6462a308027137e636b1c2732481784b53/src/cli/adapters) 将不同事件标准化 | 借鉴事件映射，逐个测试 Codex、Gemini CLI、ZCode 的采集、注入与查询 | 三项分开验收。仅注册 MCP 无法证明采集已工作。[ZCode 文档](https://github.com/thedotmack/claude-mem/blob/2bf55e6462a308027137e636b1c2732481784b53/docs/public/zcode-integration.mdx) 未验证 Linux |
| [Worker 和检索架构](https://github.com/thedotmack/claude-mem/blob/2bf55e6462a308027137e636b1c2732481784b53/README.md) 支持观察、总结、SQLite 和索引 | 用允许的合成事件评估生成质量，保留后端无关的证据 ID | 观察、存储、共享、云端推理分别授权，不能让原始 Hook 绕过过滤 |
| [MCP 检索](https://github.com/thedotmack/claude-mem/blob/2bf55e6462a308027137e636b1c2732481784b53/src/servers/mcp-server.ts) 可按索引、时间线、详情逐步读取 | 在系统侧限项目、页数、时间和上下文预算 | 每次取详情重验身份，禁止靠猜测记录 ID 越权 |
| [默认配置](https://github.com/thedotmack/claude-mem/blob/2bf55e6462a308027137e636b1c2732481784b53/src/shared/SettingsDefaultsManager.ts#L646) 和 [启动时的来源筛选](https://github.com/thedotmack/claude-mem/blob/2bf55e6462a308027137e636b1c2732481784b53/src/cli/handlers/context.ts#L703-L705) | 对比默认来源范围与明确授权的交接包 | 全来源开关不能表达对象权限。启动注入与主动搜索分别验证，不在真实环境全局打开 |
| [本地向量模型](https://github.com/thedotmack/claude-mem/blob/2bf55e6462a308027137e636b1c2732481784b53/src/services/vector/models.ts#L84-L97) 和 [兼容模型提供商](https://github.com/thedotmack/claude-mem/blob/2bf55e6462a308027137e636b1c2732481784b53/src/services/worker/OpenAICompatProvider.ts) | 对比全文检索、本地多语言向量、可选外部摘要 | CPU 设备先测离线基线。数据库留在本地时，外部摘要请求仍可能携带正文 |
| [Claude-Mem Lite](https://github.com/thedotmack/claude-mem/tree/2bf55e6462a308027137e636b1c2732481784b53/packages/openclaw-claude-mem-lite) 面向 OpenClaw 的有序决策记录 | 借鉴历史、回退、遗忘、导出和测试题型 | 不引入 OpenClaw 运行依赖。上游测试不能代替中文、跨身份和乱序验证 |

### 接入和退出

拟由本地服务管理项目映射、证据、有效版本、授权、删除和审计。候选后端只接收筛选后的事件，返回建议摘要和有出处的候选记录。先验证是否存在可用的受控入口。若上游必须直接读取完整会话，或客户端能绕过代理访问其他范围，只在独立身份下使用虚构数据。可降为单项目检索或仅借鉴设计。

使用临时用户和隔离配置，先限制网络，核对自动更新、遥测、同步、模型下载、历史导入和手动保存行为。关闭非必要功能并核验实际流量。不要把默认脱敏或私密标签当作完整过滤。卸载时恢复测试前的 Hook、MCP 和启动配置，确认后台进程退出。用中立导出重建索引，检查决策链、删除记录与证据引用，拒绝依赖只能由特定模型读取的状态。

### M1–M4 对照

1. **M1 隔离**。空白配置启动与移除各一次，比较前后文件、监听服务和外连。模拟私密标签、凭据占位符和第三方指令，检查输入、队列、日志和索引。任一路径泄漏即停止扩大范围。
2. **M2 检索**。固定一组中文问题与标准答案，覆盖同义词、项目代号、否定、已替代决定、历史时点和无答案。比较无长期记忆、关键词、混合检索和可选摘要。记录正确证据进入前五的比例、旧结论误用率、无依据回答、延迟分位数、内存与请求量。
3. **M3 交接**。虚构项目甲由 Codex 记录选择，ZCode 经授权读到并修改，Gemini CLI 复述当前与历史版本，Codex 回查。另设同名项目乙、私有笔记和无授权身份。检查新会话自动注入、主动查询和导出三条路径。接入不可用时分别标记，禁止手工粘贴冒充自动恢复。
4. **M4 撤销**。更正一条决定，打乱事件顺序，撤销其中一个客户端，再删除来源并从旧备份恢复。要求当前与历史答案符合预设，越权命中和已删除内容复活均为零。失败时保留项目隔离和手动交接，暂停共享。

## 2. CLI-Anything 如何接入应用协议

调研基线为 [HKUDS/CLI-Anything 34f5195](https://github.com/HKUDS/CLI-Anything/tree/34f519533bc175d2fe287ab8316b0dd99bb9cc43)。优先借鉴 [HARNESS 方法](https://github.com/HKUDS/CLI-Anything/blob/34f519533bc175d2fe287ab8316b0dd99bb9cc43/cli-anything-plugin/HARNESS.md) 的后端分析、动作映射、结构化输出和往返测试。将[注册表](https://github.com/HKUDS/CLI-Anything/blob/34f519533bc175d2fe287ab8316b0dd99bb9cc43/registry.json) 作为候选目录，按动作审查依赖与执行边界。

| 适配器证据 | 适合先试 | 不能据此承诺 |
| --- | --- | --- |
| [LibreOffice](https://github.com/HKUDS/CLI-Anything/blob/34f519533bc175d2fe287ab8316b0dd99bb9cc43/libreoffice/agent-harness/cli_anything/libreoffice/utils/lo_backend.py) 生成 ODF 后无头转换 | 独立目录导出 PDF，与原生转换对照 | 已打开文档会同步或能合并未保存内容 |
| [Blender](https://github.com/HKUDS/CLI-Anything/blob/34f519533bc175d2fe287ab8316b0dd99bb9cc43/blender/agent-harness/cli_anything/blender/utils/blender_backend.py) 后台渲染和 [GIMP](https://github.com/HKUDS/CLI-Anything/blob/34f519533bc175d2fe287ab8316b0dd99bb9cc43/gimp/agent-harness/cli_anything/gimp/utils/gimp_backend.py) 批处理 | 批量产物，输入只读、输出隔离 | 可操作用户正在编辑的场景或图层 |
| [思源笔记](https://github.com/HKUDS/CLI-Anything/blob/34f519533bc175d2fe287ab8316b0dd99bb9cc43/siyuan/agent-harness/cli_anything/siyuan/core/client.py#L212-L247) 支持按块读写 | 独立测试库中验证块 ID、回读和同步 | 已有原子版本检查或能保留用户未提交的修改 |
| [Obsidian](https://github.com/HKUDS/CLI-Anything/blob/34f519533bc175d2fe287ab8316b0dd99bb9cc43/obsidian/agent-harness/cli_anything/obsidian/utils/obsidian_backend.py) 依赖本地 REST 插件 | 核对目标库绑定、插件权限和更新事件 | 安装主应用就具备接口或天然隔离多个库 |

[会话文件锁](https://github.com/HKUDS/CLI-Anything/blob/34f519533bc175d2fe287ab8316b0dd99bb9cc43/cli-anything-plugin/guides/session-locking.md) 仅覆盖相应文件写入。[CLI-Hub 预览](https://github.com/HKUDS/CLI-Anything/blob/34f519533bc175d2fe287ab8316b0dd99bb9cc43/cli-hub/README.md) 展示会话和产物。两者都不能证明用户在真实窗口编辑时不会丢失修改。

### A1–A3 对照

1. **A1 只读与副本**。对同一合成文档分别用原生转换和候选 CLI 导出，独立回读页数、文本和布局样本，检查原件摘要、临时文件、窗口激活与资源消耗。CLI 缺少增益时保留原生路径。
2. **A2 实例与并发**。用两个同名测试库核对实例。分别编辑不同块和相同块，注入移动、撤销、断线和超时。记录实际窗口、业务版本、光标与两处文本。无法安全提交则只提供草稿。没有测试库时保留未验证标记。
3. **A3 分发与撤销**。对生成的候选适配器验证越界路径、参数类型、额外网络访问、过期版本和禁用后的排队操作。检查切回原生路径时没有重复写入。仅审查通过的动作可登记。

每次实验保存去标识的应用与适配器版本、输入样本摘要、预期、实测、失败条件和还原结果。两个快照根目录分别声明 [Apache-2.0](https://github.com/thedotmack/claude-mem/blob/2bf55e6462a308027137e636b1c2732481784b53/LICENSE) 和 [Apache-2.0](https://github.com/HKUDS/CLI-Anything/blob/34f519533bc175d2fe287ab8316b0dd99bb9cc43/LICENSE)。实际分发前逐包核对许可证、NOTICE、模型权重、依赖与目标应用条款。当前只引用公开资料。
