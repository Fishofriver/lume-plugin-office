# Lume LibreOffice 办公文件插件

插件 ID：`lume.office.libreoffice` · 版本：`1.0.0` · 支持架构：`arm64`、`x86_64`
依赖：`lume.runtime.linux>=1.0.1`

使用 LibreOffice headless（Writer / Calc / Impress）进行 Office 文档读取与格式转换，
以及复杂排版 PDF/Office 文档导出。插件只包含 LibreOffice 及所需脚本、字体、配置的
overlay，不重复内置 Ubuntu Base；安装时由应用把虚拟运行环境 Base 合并到插件 rootfs。

## 发布物

Release `v1.0.0` 提供以下安装包：

- `lume.office.libreoffice-1.0.0-arm64.zip`（约 231 MB）
- `lume.office.libreoffice-1.0.0-x86_64.zip`（约 234 MB）

安装后占用约 600–640 MB。转换入口为受控的 `soffice --headless --convert-to`，不向
对话暴露终端。

## 兼容性说明

Android 应用沙箱中 Debian 的 postinst 不会执行，因此 overlay 在
`/etc/libreoffice/registry` 下补齐指向 `/usr/lib/libreoffice/share/.registry` 的
符号链接；同时运行 PRoot 时会把应用生成的版本文件绑定到 `/proc/version`，避免
LibreOffice 启动脚本因 Android 的 `/proc` 限制退出。

## 组成与许可

- LibreOffice 24.2.2（Ubuntu 24.04 包，MPL-2.0）
- Noto CJK 字体（OFL-1.1）与 DejaVu 字体（Bitstream Vera 许可）
- 其他 Ubuntu 软件包遵循其各自许可，许可证文本保存在 rootfs 的 `/usr/share/doc` 中。

## 构建

安装包由 Lume Android 仓库的 `scripts/build-plugins.mjs` 用统一 Ed25519 私钥签名构建
（构建密钥、Ubuntu Base 与 overlay tarball 等构建素材不提交到本仓库）。本仓库保存各
ABI 的 `plugin.json` 清单与许可证说明；`lume-chat-plugins` 管理仓库通过 git submodule
引用本仓库。

公钥（Base64，32 字节原始公钥）：
`Kq5liwoM/Z050Tyt7hVmzWpXkO/oQ5k2ynjThV+Bp/4=`

> 本仓库是 `lume-chat-plugins` 的子仓库，仅用于公开托管插件说明与 Release 安装包。
> 不要在本仓库中提交私钥或包含用户数据的文件。
