# COSMIC 1.12 输入法锁定键修复

修复补丁 以 [epoch-1.12.0](https://github.com/pop-os/cosmic-comp/tree/0681eaf68324d2afd8cac175d1e10a22b7d34cdf) 为基线。参考 [withcoresystem 的 GPL-3.0-only 补丁](https://github.com/withcoresystem/EL10-COSMIC/blob/ca927cd8523e27d4c0d6cf03a82c6a5d21c062c7/cosmic-comp-capslock-keymap.patch) 和 [Arch 原始打包文件](https://gitlab.archlinux.org/archlinux/packaging/packages/cosmic-comp/-/raw/1-1.12.0-1/PKGBUILD)。

## 适用范围

Smithay 8a27023 在切换键盘映射时重放仍按住的键，已松开的锁定键可能丢失状态。这里沿用社区方案，在 evdev 58 和 69 对应的按键事件上跳过切换。其他按键触发映射切换时，只把旧映射的 XKB Lock 和 Mod2 两个位合并到新状态。保留新映射的其他修饰键和布局。切换失败时保留旧缓存，下一次事件仍可重试。

默认按标准 evdev 和 XKB 键位处理。交换 Caps 与 Ctrl、重定义 Mod2 等配置需要另行评估。显式的虚拟键盘 modifiers 消息仍按协议处理。若指示灯保持亮但某个应用无法输入小键盘数字，另见 [libcosmic 相关问题](https://github.com/pop-os/cosmic-epoch/issues/4041)。

## 重新打包

在 baimo-os 根目录执行 `./baimo-os build`。使用系统 cargo 或 rustup 提供的 Rust 1.95 及以上版本。需要 Arch 的 base-devel、git、patch、lld 和 PKGBUILD 所列依赖。上游源码归档和补丁由 makepkg 核对 SHA-256，Rust 依赖按 Cargo.lock 获取。

如需继续开发，在仓库根目录准备一个独立的源码目录。以下命令用于首次初始化，已有源码时请先确认分支和工作区状态。

```bash
git clone --depth 1 --branch epoch-1.12.0 https://github.com/pop-os/cosmic-comp.git .local/cosmic-comp
git -C .local/cosmic-comp switch -c fix/ime-locks-1.12
git -C .local/cosmic-comp apply ../../cosmic-comp/ime-locks.patch
```

修改后从主仓库导出差异。

```bash
git -C .local/cosmic-comp diff 0681eaf68324d2afd8cac175d1e10a22b7d34cdf -- src > cosmic-comp/ime-locks.patch
sha256sum cosmic-comp/ime-locks.patch
```

更新 PKGBUILD 第二个 SHA-256、pkgrel 和 GIT_HASH 后再构建。新包只留在新的构建目录，不自动替换离线基线。发布新基线时同步调整清单和命令中的自制包文件名与目标版本。仓库里的 community.patch 仅用于对照，不要叠加应用。

## 手动验收

在 1.12 试用会话中，分别检查 Caps 连续大写和再次关闭、Num 连续输入和再次关闭、两锁同时开启、Shift 中英文切换及 Rime 候选上屏。对照 COSMIC 终端和常用 Electron 应用。若需回退，可用之前准备的整套 1.10 包恢复，现有 IgnorePkg 已启用时应保留原条目。
