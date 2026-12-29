# Antigravity Dashboard v1.0.40

## v1.0.40 更新内容

- **Antigravity IDE 多窗口共享采集进程与窗口租约机制（[#390](https://github.com/wycocoyu/agy-context-dashboard/pull/390)，感谢 [@Breathe0503](https://github.com/Breathe0503)）**：修复在 Antigravity IDE 中多开窗口时，关闭最后打开的窗口会杀掉唯一采集进程并将其他仍在运行的窗口面板一并卸载的问题。新增 CJS/ESM 共用窗口租约注册表（`compat/sidecar-lease.cjs`）及同指纹复用机制（Desktop App 默认「新进程胜出」语义不变）：各 IDE 窗口独立持有租约，同版本指纹直接复用已有健康采集进程，关窗或单工作区禁用时仅释放本窗口租约而不终止共享进程，并内置 15 秒崩溃自愈看门狗与 Reload Window 3 秒宽限期，同时在 `Antigravity Dashboard: Show IDE Status` 中补充展示采集进程 PID 与活跃窗口数。

## 安装与升级

- **桌面端扩展包**：将 `antigrative-dashboard-1.0.40.zip` 解压到 `~/.gemini/config/plugins/` 之外的独立目录，运行 `python3 manage.py install`（Windows 用 `python manage.py install` 或 `./install.ps1`，已安装用户也可直接在面板点击「检查更新」，详情见 [README.md](README.md)）。
- **IDE 扩展包**：下载 `antigrative-dashboard-ide-1.0.40.vsix`，在 IDE 扩展视图选择「从 VSIX 安装」。
- **CLI 状态栏**：运行 `python3 manage.py install-cli`（或 `python3 manage.py install --with-cli`）。
- **右键菜单汉化（可选）**：安装后在设置页点击安装或运行 `python3 manage.py host-menu-patch --apply`（macOS 需终端有 App 管理权限，宿主更新后 sidecar 会尝试自动重装，完全重启 Antigravity 后生效）。

---

## What changed in v1.0.40

- **Share one Antigravity IDE collector across multiple windows via window leases ([#390](https://github.com/wycocoyu/agy-context-dashboard/pull/390), thanks [@Breathe0503](https://github.com/Breathe0503))**: Fixes the multi-window IDE issue where closing the last-opened window terminated the sole active collector and detached panels from all other open windows. Adds a shared CJS/ESM window-lease registry (`compat/sidecar-lease.cjs`) and optional same-fingerprint owner reuse in `compat/sidecar-owner.mjs` (preserving Desktop App's default newest-wins semantics). Each IDE window holds its own lease, reuses a healthy collector matching the extension fingerprint, releases only its own lease on close or per-workspace disable, includes a 15-second crash-recovery watchdog plus a 3-second grace period for single-window Reload Window, and reports collector PID and active window count in `Antigravity Dashboard: Show IDE Status`.

## Install or update

- **Desktop App bundle**: Extract `antigrative-dashboard-1.0.40.zip` to a standalone folder outside `~/.gemini/config/plugins/` and run `python3 manage.py install` (`python manage.py install` or `./install.ps1` on Windows, or use **Check for updates** in the panel, see [README.en.md](README.en.md)).
- **IDE extension**: Download `antigrative-dashboard-ide-1.0.40.vsix` and choose **Install from VSIX…** in the IDE Extensions view.
- **CLI status line**: Run `python3 manage.py install-cli` (or `python3 manage.py install --with-cli`).
- **Context-menu localization (optional)**: Install from settings or run `python3 manage.py host-menu-patch --apply` (on macOS the terminal needs App Management permission, after host updates the sidecar attempts to re-apply automatically, taking effect after a full relaunch).
