# Antigravity Dashboard v1.0.41

## v1.0.41 更新内容

- **修复分屏状态栏共用顶部工具栏时的反复重挂与高 CPU 占用（[#393](https://github.com/wycocoyu/agy-context-dashboard/issues/393)，[#394](https://github.com/wycocoyu/agy-context-dashboard/pull/394)，感谢 [@sebelhot](https://github.com/sebelhot)）**：当多个输入框在「顶部栏」模式下共用同一个原生 `pane-titlebar-toolbar` 时，将紧邻原生工具栏的连续 Pulse 顶栏视为一组（`titlebarGroup()`），消除每帧反复 `insertBefore` 与 `MutationObserver` 死循环导致的 Renderer 高 CPU 与发热，同时保留插入原生按钮时的自动归位能力，并在密度自适应计算中以真实工具栏宽度均分剩余空间防止裁切。
- **Antigravity IDE 多窗口共享采集进程与窗口租约机制（[#390](https://github.com/wycocoyu/agy-context-dashboard/pull/390)，感谢 [@Breathe0503](https://github.com/Breathe0503)，合并自未公开发布的 `v1.0.40`）**：修复在 Antigravity IDE 中多开窗口时，关闭最后打开的窗口会杀掉唯一采集进程并将其他仍在运行的窗口面板一并卸载的问题。新增 CJS/ESM 共用窗口租约注册表（`compat/sidecar-lease.cjs`）及同指纹复用机制（Desktop App 默认「新进程胜出」语义不变）：各 IDE 窗口独立持有租约，同版本指纹直接复用已有健康采集进程，关窗或单工作区禁用时仅释放本窗口租约而不终止共享进程，并内置 15 秒崩溃自愈看门狗与 Reload Window 3 秒宽限期，同时在 `Antigravity Dashboard: Show IDE Status` 中补充展示采集进程 PID 与活跃窗口数。

## 安装与升级

- **桌面端扩展包**：将 `antigrative-dashboard-1.0.41.zip` 解压到 `~/.gemini/config/plugins/` 之外的独立目录，运行 `python3 manage.py install`（Windows 用 `python manage.py install` 或 `./install.ps1`，已安装用户也可直接在面板点击「检查更新」，详情见 [README.md](README.md)）。
- **IDE 扩展包**：下载 `antigrative-dashboard-ide-1.0.41.vsix`，在 IDE 扩展视图选择「从 VSIX 安装」。
- **CLI 状态栏**：运行 `python3 manage.py install-cli`（或 `python3 manage.py install --with-cli`）。
- **右键菜单汉化（可选）**：安装后在设置页点击安装或运行 `python3 manage.py host-menu-patch --apply`（macOS 需终端有 App 管理权限，宿主更新后 sidecar 会尝试自动重装，完全重启 Antigravity 后生效）。

---

## What changed in v1.0.41

- **Prevent split-pane topbar status bars from remounting every frame before a shared toolbar ([#393](https://github.com/wycocoyu/agy-context-dashboard/issues/393), [#394](https://github.com/wycocoyu/agy-context-dashboard/pull/394), thanks [@sebelhot](https://github.com/sebelhot))**: Treats consecutive topbar Pulse bars immediately before a shared native `pane-titlebar-toolbar` as a single group (`titlebarGroup()`), eliminating the per-frame `insertBefore` / `MutationObserver` remount loop that caused sustained high renderer CPU usage while still re-anchoring if a native host control is inserted. Density fitting now measures the real native toolbar width and splits remaining space across peer bars without clipping.
- **Share one Antigravity IDE collector across multiple windows via window leases ([#390](https://github.com/wycocoyu/agy-context-dashboard/pull/390), thanks [@Breathe0503](https://github.com/Breathe0503), carried from unpublished `v1.0.40`)**: Fixes the multi-window IDE issue where closing the last-opened window terminated the sole active collector and detached panels from all other open windows. Adds a shared CJS/ESM window-lease registry (`compat/sidecar-lease.cjs`) and optional same-fingerprint owner reuse in `compat/sidecar-owner.mjs` (preserving Desktop App's default newest-wins semantics). Each IDE window holds its own lease, reuses a healthy collector matching the extension fingerprint, releases only its own lease on close or per-workspace disable, includes a 15-second crash-recovery watchdog plus a 3-second grace period for single-window Reload Window, and reports collector PID and active window count in `Antigravity Dashboard: Show IDE Status`.

## Install or update

- **Desktop App bundle**: Extract `antigrative-dashboard-1.0.41.zip` to a standalone folder outside `~/.gemini/config/plugins/` and run `python3 manage.py install` (`python manage.py install` or `./install.ps1` on Windows, or use **Check for updates** in the panel, see [README.en.md](README.en.md)).
- **IDE extension**: Download `antigrative-dashboard-ide-1.0.41.vsix` and choose **Install from VSIX…** in the IDE Extensions view.
- **CLI status line**: Run `python3 manage.py install-cli` (or `python3 manage.py install --with-cli`).
- **Context-menu localization (optional)**: Install from settings or run `python3 manage.py host-menu-patch --apply` (on macOS the terminal needs App Management permission, after host updates the sidecar attempts to re-apply automatically, taking effect after a full relaunch).
