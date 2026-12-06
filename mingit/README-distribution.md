# Windows x64 包中的 MinGit

指月使用 Git for Windows 的 MinGit 2.56.1.windows.1。Git 和 OpenSSH 作为独立程序运行。此包省去了 Git Credential Manager 及其依赖，默认凭据助手为 Git 自带的 wincred。工作台访问 GitHub API 时使用工作台保存的令牌、环境变量或 GitHub CLI 的登录。

## 随包材料

- `COMPONENTS.json` 按 SDK 软件包列出版本、上游报告的许可证、该包在 MinGit 中的文件和对应源码归档。标记 `excluded` 的条目记录从上游删去的文件。文件列表为空表示上游版本清单列出了该包，但未找到属于它的独立文件。
- `notices/<源码归档名>.txt` 收录该版本源码中的许可证、版权和作者文件。各文件中的版权标头、原始声明和例外条款也保留在源码中。上游 MinGit 自带的许可证沿用原路径。
- `sources/` 包含清单所列归档，可离线取得。MSYS2 和 Git for Windows 的源码包包含打包脚本、该版本的源文件及发行补丁。部分源码包用裸 Git 仓库存储源码，检出版本见包内 PKGBUILD。docx2txt 的 Rust 依赖按 Cargo.lock 收录，标准库取自该二进制构建记录指定的 Rust 软件包。
- `etc/package-versions.txt` 是上游原始记录。实际随指月分发的内容以 COMPONENTS.json 和压缩包为准。getopt.exe 所属的 util-linux 是通过 SDK 文件归属另外识别的组件。

## 核对依据

对照官方 MinGit 压缩包、Git for Windows SDK 的 pacman 软件包记录及文件清单，包含移动到 bin 的 Git 命令。源码按软件包的构建者区分 Git for Windows 和 MSYS2 的构建，归档地址和 SHA-256 见 COMPONENTS.json。

- [MinGit 原始发布](https://github.com/git-for-windows/git/releases/tag/v2.56.1.windows.1)
- [Git for Windows SDK](https://github.com/git-for-windows/git-sdk-64/tree/2b2b8daf4175b6ca6e8682ec3f39250952557b2f/var/lib/pacman/local)
- [Git for Windows 软件包](https://github.com/git-for-windows/pacman-repo/releases)
- [MSYS2 官方镜像与源码](https://www.msys2.org/dev/mirrors/)
- [移除的 NativeInterop 0.20.6 许可问题](https://github.com/AzureAD/microsoft-authentication-library-for-dotnet/issues/6118)
