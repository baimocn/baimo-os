# Baimo Agent · AI-0 与 AI-1 实现记录

[开发顺序](../ROADMAP.md) · [AI-1 运行与验证](https://github.com/baimocn/baimo-agent/blob/f5b87d306343cecc6b85493cb1348c3c3b6b3a31/README.md) · [独立仓库](https://github.com/baimocn/baimo-agent)

本文保留问答入口的历史设计与复用评估。后续以 [独立工作区和原生操控](workspace-control.md) 为主线。下述文件、输入法和诊断场景尚未实现。

## 从一次明确操作开始

用户在 Files 选中若干 PDF，要求统一命名。先列出要读取的文件、拟发送的字段和模型目的地。仅文件名足够时不传正文。模型只返回命名建议，Files 在本机校验路径、冲突和文件是否变动，展示逐项差异。用户确认后才执行，保留原名与结果用于撤销。若部分失败，列出已成功、跳过与失败的条目。

输入法同样由用户触发，只提交选中的文本，结果作为候选。上屏前复核焦点，密码框、焦点变化或无法判断输入环境时禁用。系统诊断首先使用维护工具的只读状态，单独预览脱敏后的信息。升级和回退仍走现有人工流程。

## 组件边界

- AI-0 采用独立 Rust 进程、Tokio 和 zbus。CLI 通过会话总线调用 Status 和 Ask，后者经权限检查后才请求单个配置好的模型。默认关闭，无云端自动回退，不记录提示词。
- AI-1 复用 COSMIC Launcher 和 pop-launcher 的用户插件协议。输入 `ai 问题` 后按 Enter 打开 libcosmic 图层浮窗。Destination 提供模型、地址和云端标记，确认后调用 OpenStream。每个请求独享一个 Unix 套接字，关闭时取消，客户端用序号忽略迟到回复。桌面、输入法和合成器不等待模型才能启动。状态可见，用户能立即停用。
- 同一会话的客户端能自行声明远程同意。接入文件、IME 或付费服务前，引入独立可信确认界面，绑定调用来源、具体内容、目的地和有效期，防止确认后换内容。回环代理也可能外发，使用云端网关必须配置 `BAIMO_CLOUD_GATEWAY=1`。已发送的文字无法撤回。
- 后续模型设置放在用户配置中，密钥迁移到 Secret Service。远程发送与本地读写分别授权。模型和文档中的指令均无权提升权限。仅开放有类型的工具，不提供任意 shell，不让模型持有管理员凭据。
- 先做无记忆问答。需要持久化时分开会话、项目、用户偏好和已验证的系统变更记录，默认不留正文。索引仅覆盖主动选择的目录，支持撤销授权后删除数据。后续按[系统记忆设计](memory.md)评估候选后端，现有服务不自动接入。

## Mosu 源码复查

基于 [Mosu b802671](https://github.com/baimocn/mosu/tree/b802671a361ebf2b9541025671bdd36b376f6922) 静态阅读。AI-0 无 Mosu 运行依赖，也未复制源码。

| 模块与定位 | 判断和取舍 |
| --- | --- |
| [mosu-ai](https://github.com/baimocn/mosu/blob/b802671a361ebf2b9541025671bdd36b376f6922/crates/mosu-ai/src/lib.rs#L216-L338) | AiClient 支持四类协议，独立性最好。现阶段只需一种。保留其 mock HTTP 测试方法，避免引入配置数据库和多套手写解析器。第 267 行逐块有损解码 UTF-8，有跨块乱码风险。错误正文最多保留 2000 字符，不适合直接展示在桌面通知中。 |
| [task.rs](https://github.com/baimocn/mosu/blob/b802671a361ebf2b9541025671bdd36b376f6922/crates/mosu-agent/src/task.rs#L219-L240) 与 runs.rs | 借鉴取消、恢复和步骤事件。按文本拆分且最多取六个工作步骤的计划器不能保证覆盖文件操作。恢复前重新检查目标，避免重复写入。 |
| [tools.rs](https://github.com/baimocn/mosu/blob/b802671a361ebf2b9541025671bdd36b376f6922/crates/mosu-agent/src/tools.rs) 与 audit.rs | EvidenceItem 的来源标注适合系统诊断。聊天索引、统计引擎及数字审计和 IM 数据结构耦合，不纳入核心。 |
| [mosu-mcp](https://github.com/baimocn/mosu/blob/b802671a361ebf2b9541025671bdd36b376f6922/crates/mosu-mcp/src/server.rs) | 现有 stdio 服务暴露聊天查询工具，未来按需作为外部服务连接，默认不接触聊天记录。 |

## GitHub 选型

| 项目 | 决策 |
| --- | --- |
| [async-openai](https://github.com/64bit/async-openai) 与 [zbus](https://github.com/dbus2/zbus) | AI-0 实际依赖。复用 Chat Completions 类型、客户端和 D-Bus 服务注册。Baimo 负责端点配置、输入限制、授权和错误处理。 |
| [pop-os/launcher](https://github.com/pop-os/launcher) | AI-1 已使用 1.12 的 plugin.ron 与 JSON 行协议。插件禁用历史，搜索阶段不请求模型。 |
| [Rig](https://github.com/0xPlaygrounds/rig) | 若出现多模型工具循环或检索需求，先试其 Rust 库，验证是否能在每次工具执行前拦截和取消。 |
| [goose / oi-kit](https://github.com/block/goose) | 如需评估，用相同的只读任务对比完整后端与嵌入式方案，测冷启动、内存、工具白名单、取消和离线行为。未通过授权测试前不接管桌面。 |
| [RMCP](https://github.com/modelcontextprotocol/rust-sdk) | 若选择 MCP，评估官方 Rust SDK 连接白名单服务，避免自行维护 JSON-RPC 协议。 |

后三项仅完成选型调研，没有做运行性能对比。后续若已有项目满足所需权限、可取消与部署要求，优先使用其适配器。
