# Baimo OS

面向 Arch Linux / CachyOS 的 COSMIC 桌面定制项目。长期目标是让用户与 Codex、Gemini、ZCode 等现有 Agent 在同一台电脑上并行工作，能够观察、协作和接管。

**W1.3 / A1 实验版**　[Rust 工作空间管理器](components/baimo-agent)已接入独立 Sway 桌面、项目副本和[Files 原生操控](components/cosmic-files)。在单屏 COSMIC 上，切到工作区 2 可只读观察，观察器不注册普通任务窗口。[系统记忆中心](docs/memory.md)仍处于设计阶段。

[开发路线](ROADMAP.md) · [claude-mem 与 CLI-Anything 复用评估](docs/upstream-reuse.md) · [工作区验证计划](docs/workspace-validation.md) · [研发交接](docs/handoff.md)

**现有能力**　可以从源码构建带补丁的 `cosmic-comp`，另有 Files、IME 与 AI-1 问答入口。尚未发布系统镜像、二进制包或软件源。已有 COSMIC 桌面的用户可阅读 [补丁原理与手动验收](cosmic-comp/README.md)。

## 全景架构与复用进度

[![Baimo OS 架构图。已有 COSMIC 补丁、Files、IME、Agent 问答入口。计划由工作区、原生应用协议和记忆中心连接现有 Harness 与独立执行环境。](docs/architecture.svg)](docs/architecture.svg)

**绿色**为主仓已有补丁和三个子模块。**蓝色**为拟复用的外部工具或接口，**紫色**为待开发能力，**灰色**为设计参考。点击图片可放大。图中候选项目没有随仓库安装。

目标体验是用户在工作区 1 看视频时，AI 在独立会话工作。进入工作区 2 可以看整桌面或指定窗口，关闭观察后任务继续。应用支持定向接口时优先操作业务对象。需要焦点的应用留在内部显示，避免使用用户的全局键鼠。

| 设计路径 | 下一步要验证的内容 |
| --- | --- |
| [W · 执行与显示](docs/workspace-architecture.md) | Sway 无头输出 → WayVNC 整桌面或单窗 → 本地观察。验证断开存活、输入隔离和同名窗口 |
| [A · 原生操作](docs/native-apps.md) | Harness → 权限检查 → 浏览器、Files 或编辑器 → 业务回读和任务回执 |
| [M · 记忆与交接](docs/memory.md) | 获准的摘要进入可更正、可遗忘的记忆中心。任务检查点独立保存 |

从[W0 / A0 首轮验证手册](docs/w0-a0.md)查看样本、反例和通过条件。当前实现通过本地套接字传输整桌面画面。单窗口融合与接管仍待验证。

## 从哪里开始

| 需求 | 源码 | 目前覆盖的功能 |
| --- | --- | --- |
| 输入一个字符后锁定状态消失 | [cosmic-comp](cosmic-comp/) | 在 1.12.0 的物理键盘和输入法虚拟键盘切换时保留 Caps Lock、Num Lock |
| 找出磁盘空间占用、管理应用 | [cosmic-files](components/cosmic-files) | 存储总览、目录下钻、大文件筛选、分级清理和应用管理 |
| 在 Wayland 下使用中文输入 | [cosmic-ime](components/cosmic-ime) | Fcitx5、Rime、候选窗、面板与小键盘选词修正 |
| 可选的桌面 AI 服务 | [baimo-agent](components/baimo-agent/) | AI-1 全局入口、原生浮窗、流式问答与取消 |

后三项通过 Git 子模块固定快照。构建合成器不会安装这些组件。AI 服务需单独配置。安装后在 COSMIC Launcher 输入 `ai` 或 `ai 问题` 打开浮窗，核对目的地后按 Enter 发送。详见 [架构与复用决策](docs/agent.md)。若锁定灯保持亮而某个应用收不到数字，请先区分应用的按键处理与合成器的状态丢失。

## 获取源码

```bash
git clone --recurse-submodules https://github.com/baimocn/baimo-os.git
cd baimo-os
git submodule status
```

已有主仓库时运行 `git submodule update --init --recursive`。Files 和 IME 两个子仓库均提供 `baimo-os-public` 分支，主仓库固定到具体提交。GitHub 下载的主仓库 ZIP 不含子模块内容。

## 构建合成器

使用 x86_64 Arch 系环境和普通用户账号。准备 Python 3.11+、base-devel、git、patch、lld、Rust 1.95 或兼容工具链，以及 [PKGBUILD](cosmic-comp/PKGBUILD) 列出的系统依赖。首次构建需要网络。

```bash
./baimo-os build
```

命令获取 [COSMIC 1.12.0 固定提交](https://github.com/pop-os/cosmic-comp/tree/0681eaf68324d2afd8cac175d1e10a22b7d34cdf)，校验源码归档和补丁，使用 Cargo.lock 和 makepkg 生成本地包。产物保存在终端打印的 `.local/build-*` 目录。构建完成后不会更换当前桌面。当前配方使用 `--nocheck`，实际键盘行为需要在新会话中确认。

## 本机维护与恢复

| 命令 | 行为 |
| --- | --- |
| `./baimo-os status` | 在已安装 COSMIC 和 Fcitx5 的主机查看包版本、文件管理器路径与离线包数量 |
| `./baimo-os prepare` | 只读检查两套本地包、签名、版本和锁版配置 |
| `./baimo-os upgrade` | 预检两套包，再用 pacman 切换到固定的 1.12 修复版 |
| `./baimo-os rollback` | 仅依赖 1.10 基线，回退 28 个桌面组件 |

**公开仓库只提供清单。** 后三个命令依赖本机离线包。新克隆缺少包时预检会停止。重新编译的包即使版本相同，哈希也可能不同，不会自动纳入基线。

1. 在 `.local/offline/1.10/` 和 `.local/offline/1.12/` 分别保存 [1.10 清单](manifests/1.10.sha256) 和 [1.12 清单](manifests/1.12.sha256) 对应的原文件。保存发行版包的同名 `.sig` 和可信密钥环。自制合成器包只按固定 SHA-256 校验。
2. 核对主机的 CPU 和库兼容性。1.12 清单包含 CachyOS 的 `x86_64_v4` 包。工具要求这 28 个包已列入 pacman 的 `IgnorePkg`，不会自行修改系统配置。长期固定版本可能与滚动更新后的库不兼容。
3. 切换前备份 `.local/` 和桌面配置到仓库外，运行 `./baimo-os prepare`。核对 pacman 事务后再确认。保存工作并重新登录以加载新合成器。

如果图形会话无法启动，按 Ctrl+Alt+F3 登录 TTY，进入本仓库后执行 `./baimo-os rollback`。回退范围仅限清单中的包。内核、系统库、个人配置和用户级安装需要单独恢复。切勿用 `git clean -fdx` 清理存有离线包的工作区。

## 参与开发

提交问题时请附桌面版本、输入法、应用类型、复现步骤和预期结果。请移除个人路径、设备标识、词库内容及令牌。更新子模块时先在对应仓库准备可公开的提交，再在主仓库提交指针与变更说明。详见 [开发计划和验收标准](ROADMAP.md)。

## 来源与许可证

主仓库原创代码与文档采用 [GPL-3.0-only](LICENSE)。合成器补丁源自 [System76 COSMIC](https://github.com/pop-os/cosmic-comp) 与 [withcoresystem 的社区修复](https://github.com/withcoresystem/EL10-COSMIC/blob/ca927cd8523e27d4c0d6cf03a82c6a5d21c062c7/cosmic-comp-capslock-keymap.patch)。打包配方改自 [Arch Linux](https://gitlab.archlinux.org/archlinux/packaging/packages/cosmic-comp/-/raw/1-1.12.0-1/PKGBUILD)。子模块和第三方材料保留各自的许可与署名，主仓库许可不覆盖它们。
