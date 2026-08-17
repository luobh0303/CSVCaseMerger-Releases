# CSV 用例合并工具——公开下载

本仓库仅用于公开发布和下载 `CSVCaseMerger.exe`、校验文件及使用说明，不包含工具源代码或私有项目数据。

## 下载最新版

- [打开最新 Release](https://github.com/luobh0303/CSVCaseMerger-Releases/releases/latest)
- [直接下载 CSVCaseMerger.exe](https://github.com/luobh0303/CSVCaseMerger-Releases/releases/latest/download/CSVCaseMerger.exe)
- [下载 SHA-256 校验文件](https://github.com/luobh0303/CSVCaseMerger-Releases/releases/latest/download/SHA256SUMS.txt)
- [查看 Markdown 使用说明](docs/CSVCaseMerger_UserGuide.md)

公开仓库无需登录 GitHub 即可访问和下载。发布版为 Windows 单文件程序，下载后双击运行，无需安装 Python。

## 快速使用

1. 下载 `CSVCaseMerger.exe` 和 `SHA256SUMS.txt`。
2. 校验 EXE 的 SHA-256 值。
3. 双击运行工具。
4. 选择旧版 CSV 和新版 CSV。
5. 按需填写版本号并选择新版源码；这些项目均可留空。
6. 点击蓝色开始按钮，等待主合并 CSV 和可选的 Beyond Compare 对比包生成。

详细说明见 [CSVCaseMerger_UserGuide.md](docs/CSVCaseMerger_UserGuide.md)。

## 文件校验

在 PowerShell 中执行：

```powershell
Get-FileHash .\CSVCaseMerger.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

两处 SHA-256 值应完全一致。若不一致，请删除文件并从本仓库 Release 重新下载。

## 当前版本

当前公开版本：`v1.3.0`。版本变化见 [CHANGELOG.md](CHANGELOG.md)。
