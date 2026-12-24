# 独立执行与窗口融合设计

2026-12-24 · 静态研究，未运行桌面实验 · [全景图](architecture.svg) · [需求与权限](workspace-control.md) · [首轮验证](w0-a0.md) · [路线图](../ROADMAP.md)

## 1. 一次任务如何穿过系统

用户在工作区 1 看视频，交给 Agent 一个离线资料整理任务。工作区 2 显示一个浏览器和一份草稿。用户切过去检查草稿，AI 仍能更新浏览器。用户关闭浏览器的观察窗口，浏览器继续留在内部显示上。用户接管草稿后，依赖这份草稿的导出暂停，独立资料收集仍可继续。

**已确定的体验**是默认自主执行、观看无副作用、可指导与局部接管，最终将原生应用和隔离应用放在同一个 COSMIC 工作区。允许第一步先呈现整桌面。工作区编号只是示例。具体后端、Linux 账号边界、动态工作区策略和长期无人值守权限尚待决定。

| 对象 | 谁持有 | 终止与恢复规则 |
| --- | --- | --- |
| 任务 | 拟由 baimo-agent 的任务服务持有 | Harness 退出时保留检查点。需要模型的新决策暂停。取消阻止后续动作，已提交结果另行对账 |
| 执行会话 | 工作区服务持有内部合成器和应用进程组 | 观察端退出不释放会话。合成器重启换世代，禁止沿用旧窗口引用。应用存活与任务可恢复分别记录 |
| 观察订阅 | COSMIC 上的查看器 | 打开时核对目标并请求完整首帧，关闭时仅取消订阅。外层拖放、缩放、全屏均只改本地呈现 |
| 业务对象 | 应用或其受信适配器 | 由实例、账号范围、稳定对象 ID、世代和版本标识。重新导航、替换、撤权或事件断档后重新观察 |

任务请求经过调用方认证、授权与版本检查，再按[应用协议](native-apps.md)选择执行路径。可定向操作的应用直接用 API。需焦点的操作只进入独立环境。回执写入任务检查点，获准的摘要可送入[记忆中心](memory.md)。历史记忆不授予权限。现有 AI-1 只提供问答入口，这些服务仍待开发。

## 2. 四步呈现路径

| 体验阶段 | 执行端和显示端 | 退出条件 |
| --- | --- | --- |
| F0 整桌面 | 内层 Sway 无头输出，外层工作区手动放置只读查看器。业务动作走独立接口 | 断开查看器仍有业务进展，用户输入与音视频无干扰 |
| F1 单窗口观察 | 读取内层窗口标识，每个获准窗口单独订阅。先用 WayVNC，必要时再做本地代理 | 两个同名窗口可区分，关闭重建不误连，未授权窗口和弹窗不泄漏 |
| F2 显式接管 | 本地控制器撤销对象写入权、核对在途动作，再授予人类控制。查看通道保持只读 | 用户让出后重读权限、对象和版本。若只能独占单焦点，按窗口或实例交接 |
| F3 融合 | COSMIC 原生窗口与受控代理共存。按真实实例分组，显示来源、任务和控制状态 | 首次映射不闪现，标题、图标、父子窗、模态、缩放、多屏及退出行为通过验证 |

F0/F1 先在 W0 对照，W1 才评估产品接入。F2/F3 随 W2、W3 逐应用推进。整桌面授权能看到整个内层会话，只用于专用测试环境或明确授权的会话。单窗失败不得自动扩大为整桌面。观察代理不转发任意激活、关闭或全屏请求。

## 3. 已找到的复用路径

以下为源码快照，不代表已引入依赖。复用优先走现有程序和公开协议。移植实现前另审许可、依赖和维护成本。

### Sway 与 WayVNC

1. 受信服务连接内层 Sway 1.12 IPC，订阅变化并与窗口树快照对账。[窗口树字段](https://github.com/swaywm/sway/blob/88869399f421d9180dd8b6ed0b5a1f4a3585d252/sway/ipc-json.c#L582-L595)提供 `foreign_toplevel_identifier`，允许为空。按会话世代和[标准标识](https://wayland.app/protocols/ext-foreign-toplevel-list-v1)关联窗口。标题、PID、工作区序号只辅助展示。标识缺失时停用精确捕获。
2. [Sway 捕获源](https://github.com/swaywm/sway/blob/88869399f421d9180dd8b6ed0b5a1f4a3585d252/sway/server.c#L230-L243)挂在窗口场景节点。[xdg popup](https://github.com/swaywm/sway/blob/88869399f421d9180dd8b6ed0b5a1f4a3585d252/sway/desktop/xdg_shell.c#L80-L123)还有捕获树。菜单可能随父窗出现，单独顶层的文件选择器、模态对话框和 XWayland 另测。无法过滤敏感内容时停用该观察路径。
3. WayVNC [v0.10.2 参数](https://github.com/any1/wayvnc/blob/bb837459c75fd3c267d48af170ac7ed2566f67e5/src/main.c#L2470-L2520)支持 `--toplevel`、`--disable-input`、`--disable-resizing`、`--unix-socket`、`--socket`、`--max-fps`。显示和管理套接字分开，限制访问者，查看器不持有控制套接字。按窗口分配独立路径，不开放网络监听。[TigerVNC Viewer](https://man.archlinux.org/man/vncviewer.1.en)列出本地套接字连接方式，需实测兼容、焦点和客户端剪贴板行为。
4. [输入协议注册](https://github.com/any1/wayvnc/blob/bb837459c75fd3c267d48af170ac7ed2566f67e5/src/wayland.c#L63-L107)将虚拟输入和数据控制置于同一开关下。双向剪贴板、主选区和尺寸仍要实测。[找不到目标](https://github.com/any1/wayvnc/blob/bb837459c75fd3c267d48af170ac7ed2566f67e5/src/main.c#L2361-L2369)应失败，[目标关闭](https://github.com/any1/wayvnc/blob/bb837459c75fd3c267d48af170ac7ed2566f67e5/src/main.c#L2152-L2157)会退出捕获进程。重连必须再次鉴权。
5. 若 VNC 开销或窗口语义无法接受，再试 [COSMIC Client Toolkit](https://github.com/pop-os/cosmic-protocols/blob/7410f60f26c711ee4b69e42453cb913fbfeb1922/client-toolkit/src/screencopy/capture_source.rs#L30-L80) 的 Toplevel 捕获与 SCTK 外层窗口。内层枚举标准句柄，外层只接收获准画面。先 SHM 后 DMA-BUF，按[协议](https://wayland.app/protocols/ext-image-copy-capture-v1)为每个缓冲区跟踪累计变化，首次或不确定时完整刷新。限制在途帧，慢消费者只取最新完整状态。输出变化作废旧坐标和缓冲区。

### wprs、Waypipe 与 Xpra 的边界

| 上游证据 | 可借鉴 | 本项目必须处理 |
| --- | --- | --- |
| wprs [Surface 状态](https://github.com/wayland-transpositor/wprs/blob/12b864dc5b308e63edede4714f664afa88507fce/src/serialization/wayland.rs#L665-L692)、[窗口重建](https://github.com/wayland-transpositor/wprs/blob/12b864dc5b308e63edede4714f664afa88507fce/src/client/xdg_shell.rs#L59-L155)、[重连快照](https://github.com/wayland-transpositor/wprs/blob/12b864dc5b308e63edede4714f664afa88507fce/src/server/client_handlers.rs#L618-L655) | 标题、父子关系、Popup、Subsurface、重连时重建现场 | 运行期 Surface ID 不充当持久授权。外层窗口操作不得直接改变内层应用 |
| wprs [客户端事件](https://github.com/wayland-transpositor/wprs/blob/12b864dc5b308e63edede4714f664afa88507fce/src/server/client_handlers.rs#L476-L617)、[帧回调](https://github.com/wayland-transpositor/wprs/blob/12b864dc5b308e63edede4714f664afa88507fce/src/server/smithay_handlers.rs#L781-L820) | 研究配置、关闭、输出同步和断连 | 回调依赖对端连接。执行端必须独立持有输出、焦点和帧时钟。先不叠加两个合成器，另测断线排队、压缩开销及服务端崩溃 |
| [Waypipe 快照](https://gitlab.freedesktop.org/mstoeckl/waypipe/-/tree/a656988d69e05f6f568158ab9cf7c9e2bc70571b) | 跨进程或远端转发 Wayland 协议 | 窗口由目标合成器管理。独立 Seat、观察断开存活与控制权仍需另证 |
| Xpra [v7.0.3 帧模型](https://github.com/Xpra-org/xpra/blob/7e2005eac357f3770e876002a03cd7f575f07b05/xpra/wayland/server/models/frame.py) | 每个 Surface 单独回调，受损帧按最早等待计时，默认 1000 ms 超时，空提交默认合并 16 ms | 这些默认值属于 Xpra。外部观察器不能替 Sway 回答应用帧请求。Wayland 路径单独评估，不能沿用 X11 的成熟度结论 |

### 从移动端到 Linux 桌面

- dsh-Go 的 [显示创建](https://github.com/ccch1mneyyy/dsh-Go/blob/da15c4d81b3c56b58c070838898fcb7a3df33d73/app/android/app/src/main/kotlin/io/github/ccch1mneyyy/dsh_app/phone/background/PrivilegedDisplayCore.kt#L894-L924)要求独立焦点等能力齐备。[任务交接](https://github.com/ccch1mneyyy/dsh-Go/blob/da15c4d81b3c56b58c070838898fcb7a3df33d73/app/android/app/src/main/kotlin/io/github/ccch1mneyyy/dsh_app/phone/background/OwnedTaskHandoff.kt)核对同一任务，区分未转移、已转移和结果不明。借鉴目标绑定和不盲重试，Android 特权显示接口不能直接移植。
- Niri 的[初始放置](https://github.com/niri-wm/niri/blob/7ad955d730e45ebe9eb1401e8101018522630cbb/src/handlers/xdg_shell.rs#L1117-L1197)与[映射时激活](https://github.com/niri-wm/niri/blob/7ad955d730e45ebe9eb1401e8101018522630cbb/src/handlers/compositor.rs#L152-L222)分开处理。借鉴时目标消失必须拒绝回落到前台。其测试用 headless 后端不能直接当生产执行环境。
- [Smithay Seat](https://github.com/Smithay/smithay/blob/8a270232f1bfc416c781273c98a3f52a812a0bba/src/wayland/seat/mod.rs)和[帧分发](https://github.com/Smithay/smithay/blob/8a270232f1bfc416c781273c98a3f52a812a0bba/src/desktop/wayland/utils.rs#L210)提供基础能力。COSMIC 1.12 的 [Seat 选择](https://github.com/pop-os/cosmic-comp/blob/0681eaf68324d2afd8cac175d1e10a22b7d34cdf/src/shell/seats.rs#L84-L105)、[映射策略](https://github.com/pop-os/cosmic-comp/blob/0681eaf68324d2afd8cac175d1e10a22b7d34cdf/src/shell/mod.rs#L3038-L3090)和[节流](https://github.com/pop-os/cosmic-comp/blob/0681eaf68324d2afd8cac175d1e10a22b7d34cdf/src/state.rs#L1348)仍需按实际客户端验证。不能将虚拟键盘直接连到用户的活动 Seat。
- COSMIC [虚拟输出讨论](https://github.com/pop-os/cosmic-comp/issues/2878)和两个社区快照可作备选。[AlexisCubilla](https://github.com/AlexisCubilla/cosmic-comp/blob/9dc247cd24db730c90c9ee9b92bd1cfd510a73ca/src/wayland/protocols/virtual_output.rs#L190)的输出生命周期与创建者有关，应由服务持有。[alucardatem](https://github.com/alucardatem/cosmic-comp/blob/aed11e531dfe0a32a254f72833f932d4fe2aa11a/src/dbus/virtual_output.rs)的输出控制和焦点切换要分开审查。两者不能单靠输出完成输入隔离。仅在复现具体缺口后考虑最小补丁。

## 4. 后台调度和隔离边界

分别记录业务版本、应用提交与帧回调、观察端呈现时间。内层任务窗先保持可见，[Sway 输出调度](https://github.com/swaywm/sway/blob/88869399f421d9180dd8b6ed0b5a1f4a3585d252/sway/desktop/output.c#L313-L374)会遍历可见场景。外层关闭查看器时停止观察传输。只有内层遮挡才卡顿时，先测分屏、独立输出、独立会话。只有浏览器后台页卡顿时先查应用策略。业务已完成但画面慢，先调整观察链路。

建议观察端对照预算为无人观看 0、概览 1–3、普通 10–15、实时 24–30、接管 30–60 FPS。静态场景按变化更新。内部刷新率单独记录。前台受损时先减少捕获与编码，再用 [systemd 资源控制](https://man.archlinux.org/man/systemd.resource-control.5.en)调整执行进程组并复测业务吞吐。

| 边界 | 第一轮 | 开放给真实任务前 |
| --- | --- | --- |
| 显示和输入 | 独立运行目录、内部 Wayland 与 Sway IPC、显式 Seat。关闭非必要 XWayland，禁用外层输入转发 | [Sway 协议过滤](https://github.com/swaywm/sway/blob/88869399f421d9180dd8b6ed0b5a1f4a3585d252/sway/server.c#L98-L149)与实际客户端权限逐项对照。Harness 不持有合成器管理连接 |
| 单实例与账号 | 独立总线、临时配置和浏览器 Profile。检查 [GApplication 主实例](https://docs.gtk.org/gio/method.Application.register.html)及门户是否回到外层 | 同一 UID 可共享[用户级运行资源](https://www.freedesktop.org/software/systemd/man/latest/pam_systemd.html)。比较独立用户与沙箱，只向受限进程提供授权对象 |
| 文件与网络 | 仅合成样本，阻断外发，不继承凭据、个人目录或真实账号 | 文件代理、按目的地授权、独立审计。拥有完整宿主 Shell 的 Harness 可绕过工具限制，不能据此宣称强隔离 |
| 桌面副作用 | 剪贴板与主选区不桥接，隔离 IME、通知、音频和门户，未证明隔离时禁用对应功能 | 分测 PipeWire、Fcitx5、XWayland、文件选择器和单实例激活。锁屏停止输入和展示，解锁后重新鉴权 |

首轮保留可独立操作的本地停止入口。先撤权和停止新动作，再核对在途结果，最后释放本次实验的查看器、应用、内部合成器及临时资源。用户现有桌面和离线回退基线不参与清理。
