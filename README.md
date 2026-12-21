# YuxiWork 桌面版

在 [Releases](https://github.com/SmaZone2020/YuxiWork-Releases/releases) 下载 YuxiWork 桌面安装包。

| 系统 | 安装包 |
| --- | --- |
| Windows | 选择 x64 或 ARM64 对应的 `.exe` |
| macOS | Apple 芯片选 arm64，Intel 芯片选 x64，可下载 `.dmg` 或 `.zip` |
| Linux | 选择 x64 或 ARM64 对应的 `.AppImage` 或 `.tar.gz` |

## 验证下载文件

将安装包与 `SHA256SUMS`、`SHA256SUMS.sig`、`YuxiWork-Ed25519.pem` 放在同一目录。v0.1.11 起使用的 Ed25519 公钥 SPKI 内容为 `MCowBQYDK2VwAyEAorM0QFMPjvIZfqPr01VSBVOpPBh8DVMA4A81JL5Cnt4=`。

在安装了 OpenSSL 3 和 GNU sha256sum 的终端中，先验证签名，再检查已下载的安装包。

```sh
openssl pkeyutl -verify -pubin -inkey YuxiWork-Ed25519.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
sha256sum -c --ignore-missing SHA256SUMS
```

本仓库用于分发桌面版。GitHub 自动生成的 Source code 归档只包含本仓库的发布说明。
