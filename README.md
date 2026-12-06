# antigravity-context-viewer-0.9.2-fix

> **来源声明**：本项目基于官方仓库 [elviscjn-cjn/antigravity-context-viewer](https://github.com/elviscjn-cjn/antigravity-context-viewer) 的 **v0.9.2** 官方发布版制作，仅针对 Windows 下的已知问题做了补丁修复。原项目版权及开源协议归原作者所有（压缩包内已完整保留原版 `LICENSE` 与 `THIRD_PARTY_NOTICES.md`）。

## 修复内容（基于官方 v0.9.2）

1. **修复 Windows 窗口拖拽失效问题**（`meter-renderer.js`）
   - 移除顶层宿主样式上的 `-webkit-app-region: no-drag !important;`，恢复标题栏拖拽区域。
2. **修复切号 / Token 刷新网络超时问题**（`meter-proxy.js`）
   - 当插件内置代理未启用时，支持自动回退读取环境变量代理（`HTTPS_PROXY` / `HTTP_PROXY` / `NO_PROXY`），避免 `oauth2.googleapis.com` 强制直连导致切号或刷新 Token 超时。

## 安装与使用
因为本人特别喜欢这个版本的UI，就特此保留，然后跟着上游修复了对应的一些bug
1. 前往本仓库右侧 [**Releases**](https://github.com/Xuhang0607/antigravity-context-viewer-0.9.2-fix/releases) 下载 `antigravity-context-viewer_0.9.2_windows_amd64_patched.zip`。
2. 解压后，**双击运行 `install.bat`**（或在终端运行 `node cli.js install`）即可完成安装。
3. 安装完成后直接**正常启动 Antigravity** 即可（兼容直连、TUN 模式 VPN、插件内置“免 TUN 网络直连”代理、或 `HTTP_PROXY` / `HTTPS_PROXY` 环境变量代理）。

- 安装包 SHA-256：`4d8770c4e8d8e8ebf53cae164e8ffcbb0b5d5f10acdda815bb60feaba21d6c60`
