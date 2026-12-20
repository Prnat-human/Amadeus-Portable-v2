# Amadeus Portable · Windows x64

<sub>by prnat</sub>

**最新版本：v1.2.0（2026-12-20）** · [先选后下 · 下载选择页](https://prnat-human.github.io/Amadeus-Portable-v2/) · [Gitee 说明页](https://gitee.com/natural-birth/amadeusxiazaibaozhenghebao)

Amadeus 桌面版 Windows x64 整合包的公开下载仓库。仓库只放下载选择页、使用说明与校验文件；安装包分卷在 Releases 中。仓库与安装包不包含任何人的 API Key、账号、聊天记录、长期记忆、个人设置、日志或个人文件。

## 选择下载

打开 **[下载选择页](https://prnat-human.github.io/Amadeus-Portable-v2/)**，按流程选择：

1. **语音方式**
   - **云端语音版（推荐）**：下载核心包；使用你自己的 SiliconFlow Key / 音色。体积较小。
   - **本地语音版**：下载核心包 + 本地语音模型包；使用本地 GPT-SoVITS，不需要云端 TTS Key。
2. **语音输出语言**（中文 / 日文 / 英文）与**是否启用语音输入**
3. 页面生成你的下载清单和一个小配置预设；按清单下载。

下载选择页完全静态：没有登录、充值、遥测或 API 调用，也不会消耗作者的模型额度。语言/ASR 选择只是预填配置向导，首次启动后仍可修改。

## 下载文件

安装包在 **[Releases](https://github.com/Prnat-human/Amadeus-Portable-v2/releases/latest)** 中。完整压缩包超过 GitHub 单文件限制，按 1.6 GB 分卷。`SHA256SUMS.txt` 同时校验完整 zip 与每个分卷。

### 核心包（云端语音版 / 本地语音版都需要）

约 4.28 GB，3 个分卷：

- [Amadeus-Portable-Windows-x64-Core.zip.part1](https://github.com/Prnat-human/Amadeus-Portable-v2/releases/latest/download/Amadeus-Portable-Windows-x64-Core.zip.part1) (1.60 GB)
- [Amadeus-Portable-Windows-x64-Core.zip.part2](https://github.com/Prnat-human/Amadeus-Portable-v2/releases/latest/download/Amadeus-Portable-Windows-x64-Core.zip.part2) (1.60 GB)
- [Amadeus-Portable-Windows-x64-Core.zip.part3](https://github.com/Prnat-human/Amadeus-Portable-v2/releases/latest/download/Amadeus-Portable-Windows-x64-Core.zip.part3) (1.08 GB)

### 本地语音模型包（仅本地语音版需要）

约 2.08 GB，2 个分卷：

- [Amadeus-Portable-Windows-x64-LocalVoice.zip.part1](https://github.com/Prnat-human/Amadeus-Portable-v2/releases/latest/download/Amadeus-Portable-Windows-x64-LocalVoice.zip.part1) (1.60 GB)
- [Amadeus-Portable-Windows-x64-LocalVoice.zip.part2](https://github.com/Prnat-human/Amadeus-Portable-v2/releases/latest/download/Amadeus-Portable-Windows-x64-LocalVoice.zip.part2) (483.2 MB)

如果你选择了本地语音，以上两组分卷都需要下载；下载页也会给出包含你语言/ASR 选择的 `presets/*.zip`。

## 合并与解压

把所有选中的分卷下载到**同一个文件夹**。在文件夹里打开 CMD：

```bat
copy /b Amadeus-Portable-Windows-x64-Core.zip.part1+Amadeus-Portable-Windows-x64-Core.zip.part2+Amadeus-Portable-Windows-x64-Core.zip.part3 Amadeus-Portable-Windows-x64-Core.zip
```

如果选了本地语音，再执行：

```bat
copy /b Amadeus-Portable-Windows-x64-LocalVoice.zip.part1+Amadeus-Portable-Windows-x64-LocalVoice.zip.part2 Amadeus-Portable-Windows-x64-LocalVoice.zip
```

用 PowerShell 校验完整文件；结果应与 `SHA256SUMS.txt` 一致：

```powershell
Get-FileHash .\Amadeus-Portable-Windows-x64-Core.zip -Algorithm SHA256
Get-FileHash .\Amadeus-Portable-Windows-x64-LocalVoice.zip -Algorithm SHA256
```

用 **7-Zip** 解压核心包，得到 `Amadeus-Portable-Windows-x64` 文件夹。若选了本地语音，把本地语音模型包解压到**这个文件夹的上一级目录**（7-Zip 选「解压到当前文件夹」），让它合并进已有的 `Amadeus-Portable-Windows-x64`（不会产生嵌套文件夹）；下载页生成的配置预设 zip 也同样解压到上一级目录（合并 `setup/preset.json`）。**不要**把它们解压进 `Amadeus-Portable-Windows-x64` 里面，否则会出现两层同名文件夹，向导读不到预设/模型。

## 首次运行

1. 进入解压后的文件夹，双击 **`配置向导.bat`**；
2. 按向导填写自己的模型与语音配置（API Key 只保存在本机 `app/.env`）；
3. 云端语音版中「本地语音」选项会自动禁用；本地语音版需先解压本地语音模型包；
4. 完成后双击 **`启动 Amadeus.bat`** 或使用向导创建的桌面快捷方式。

系统要求：Windows 10/11 x64；建议 16 GB 以上内存、至少 15 GB 磁盘空间（含解压后的程序）。不需要安装 Python、Node 或 Electron。详细说明见包内 `README-使用说明.md`。

## 隐私承诺

- 不包含任何人的 API Key、Token、登录 Cookie、聊天记录、长期记忆、个人设置或日志；
- 首次运行必须填写使用者自己的 Key，Key 只保存在使用者本机；
- 下载页与配置向导不会自动调用模型、不会上传配置；只有使用者主动点击测试或聊天时才使用使用者自己的额度；
- 不含作者的个人数据；作者署名仅为 `prnat`，不含私人邮箱、聊天内容或账号凭据。

## 关于作者

整合包整理、下载页与发布：**by prnat**。

- GitHub: [github.com/Prnat-human/Amadeus-Portable-v2](https://github.com/Prnat-human/Amadeus-Portable-v2)
- Gitee: [gitee.com/amadeusxiazaibaozhenghebao](https://gitee.com/natural-birth/amadeusxiazaibaozhenghebao)
- 下载选择页里留了几处不显眼的小字；整合包深处也有一张作者字条，找到它不必告诉别人。

程序源码、角色与第三方资源的版权/许可仍归各自作者，详见包内 `LICENSE`、`THIRD_PARTY_NOTICES.md` 与各资源许可说明。本仓库只分发安装包与说明，不包含 Amadeus 开发源码仓库。
