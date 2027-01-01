<p>
<picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="media/orbit-dark-still.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="media/orbit-light-still.png">
  <source media="(prefers-color-scheme: dark)" srcset="media/orbit-dark.gif">
  <img src="media/orbit-light.gif" alt="ZYNEX · 换个 AI，接着做。五颗粒子沿着工位轨道汇入应用图标。" width="1360">
</picture>
</p>

<a href="https://github.com/nzk126/zynex/releases/download/v1.4.0-preview.3.12/ZYNEX-Setup.exe"><picture><source media="(max-width: 640px)" srcset="media/download-phone.png"><source media="(min-width: 641px)" srcset="media/download.png 3x"><img src="media/download-base.png" alt="下载 Windows 安装器 ZYNEX-Setup.exe" align="middle"></picture></a> [Preview 3.12 发行说明](https://github.com/nzk126/zynex/releases/tag/v1.4.0-preview.3.12) · [首次使用](#首次使用) · [English](README.en.md)

**从旧版更新**　备份项目，等工位下工、验检结束后，从系统托盘退出。核对[安装器校验值](https://github.com/nzk126/zynex/releases/download/v1.4.0-preview.3.12/SHA256SUMS.txt)，再运行上方安装器，选择原安装位置。

**ZYNEX 是一款运行在 Windows 上的多智能体工作台。** 项目的目标、分工和交付记录留在工作台里。换一个 AI 接班，它也能查到上次做到了哪一步。

## 四个工位，一本产品手册

写作者改第二章的安装步骤，校对员核对同一文件末尾的引用。两个工位都拿到相应权限后，可以同时修改互不重叠的段落。要是两边改到了同一处，工作台会拦住覆盖。

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/workbench-dark.png">
  <img src="media/workbench-light.png" alt="产品手册项目的示例工作台。章节编写和插图设计正在工作，最近的提交补齐了安装步骤和插图出处。" width="1360">
</picture>
</p>

<sub>示例项目「产品手册」　·　两个工位正在工作。上一次提交补齐了第二章的安装步骤和插图出处。</sub>

- **分工**　给工位划定可写的模块和文件。长期工位在专用 Linux 环境里工作。
- **交接**　换班时，下一位 AI 可以查看项目文档和提交记录，接着上次的进度做。
- **验收**　点开审核步骤，看判词、交付证据和原始报错。你可以自己审核，也可以让 AI 先给意见。

## 临时会话

要把一段分镜整理成 Excel 表格？新建临时工位，选好模型，直接发给它。点表格右上角的复制按钮，粘贴到 Excel 后就能分列。归档后还可以调回原会话继续。

<details>
<summary><strong>查看示例 · 把五个镜头整理成分镜表</strong></summary>

![临时会话中的分镜表，包含镜头、时间码、画面和转场四列。](media/preview-3.12-chat.png)

<sub>离线演示数据。实际使用时，模型服务可能按请求计费。</sub>

</details>

输入框左侧可调整访问权限，点「＋」可添加附件、扩展或接入 MCP。临时会话通过 Windows 工具处理本机文件。请确认哪些内容可以发给模型，删除缓存等操作会单独请求确认。

## 首次使用

准备一台支持 WSL 2 的 Windows 10 或 11 电脑、一只用来保存钥匙的 U 盘，以及能访问 GitHub 的网络。使用预览版前请独立备份项目。

1. 下载 **[ZYNEX-Setup.exe](https://github.com/nzk126/zynex/releases/download/v1.4.0-preview.3.12/ZYNEX-Setup.exe)**。安装器约 157 KiB，尚未签名，运行前请核对 [SHA-256](https://github.com/nzk126/zynex/releases/download/v1.4.0-preview.3.12/SHA256SUMS.txt)。GitHub 自动生成的源码压缩包不能用来安装。
2. 首次安装时选择空目录。安装器会识别系统架构，下载并校验缺少的组件。若 Windows 要求管理员确认或重启，请先保存工作。
3. 跟随向导选择钥匙盘，设置加密空间、管理密码和审核方式。还没有项目时，也能用右上角的「打开设置」。
4. 把导入用的一次性命令交给你信任的项目 AI。核对工位分工、索引和可写范围。邀请 AI 上工时，**每个工位使用自己的命令**。

> **1.4 Preview 3.12**　首次安装约需下载 191.8 MiB（x64）或 183.2 MiB（ARM64），Windows 系统组件和按需安装的工具另计。已在 Windows x64 验证原地更新和启动。ARM64 组件已校验，这一版尚未在 ARM64 真机上验证。

## 使用中遇到问题

<details>
<summary><strong>钥匙盘插着，为什么还要解锁管理？</strong></summary>

等钥匙盘时可以先点「直接观测」。看完点右上角「← 返回等待现场」，当前项目会保留。窄窗口里只有左箭头。一旦钥匙盘验证通过、工作区就绪，箭头就会消失。

「AI 目标」「邀请 AI」和「档案库」分别显示钥匙盘、数据盘和管理状态。收起窗口或管理验证到期后，工位仍可工作。看到「工位已就绪，管理已锁定」，请在当前页面点「解锁管理」，验证本机密码后再点「解锁加密空间」。不需要重新导入或开启全量 Max。如果提示未接入，先看提示指的是哪块盘，接好后点「重新检测」。

</details>

<details>
<summary><strong>审核由谁决定？哪些材料会发给外部服务？</strong></summary>

默认由你审核开工申请和交付。打开「设置 → AI 审核」，可以按工位单独选用 AI 全权审核、人机混合或直接通过。人机混合时，AI 给意见，你做决定。直接通过需要明确确认，文件范围和版本检查仍然有效。

同一个 API 配置可以用于工位会话和审核。给不同服务起名，即使模型名称相同也能分清。可以给每个工位写不同的审核提示。例如，编写工位核对安装顺序，校对工位检查引用。启用外部 AI 审核会把相关材料发送给所选服务，可能产生费用。请先确认发送范围以及模型是否支持图片。

</details>

<details>
<summary><strong>如何更新、卸载或取回项目文件？</strong></summary>

**更新**　先备份，等工位下工、验检结束后，从系统托盘退出，再运行[新版安装器](https://github.com/nzk126/zynex/releases/download/v1.4.0-preview.3.12/ZYNEX-Setup.exe)。同一代 Preview 3 可复用校验通过的组件。遇到目录冲突时请保留旧数据。

**只卸载应用**　从 Windows「已安装的应用」卸载，或在首次设置页选「打开设置 → 直接卸载」。无需登录、插盘或先启动工作区。旧版卸载中断时，可直接运行新版安装器并选择「卸载 ZYNEX」。直接卸载会保留工作数据，**不会导出明文 ZIP**。能核验的工作盘会单独保存，无法核验时留在原位。请记好完成页上的路径，保留原 Windows 账户、配对设备和密码。

**取回明文项目再卸载**　先让工位下工，保持配对设备连接。在「设置 → 外观与行为」中点「卸载 ZYNEX」，或在首次设置页选「解密导出并卸载」。系统核对 ZIP 后移除专用环境和配对文件。**ZIP 没有加密，请妥善保管，完成前不要拔盘。** 解压后在 `Files` 中查看工作文件。

两种卸载方式都会保留外部项目、Git 仓库和其他 WSL 发行版。

</details>

[反馈问题](https://github.com/nzk126/zynex/issues/new)时请附版本号、Windows 架构、复现步骤、预期结果和实际表现。截图请先脱敏。请勿附上密码、密钥、工票、导入命令或未公开的项目资料。

---

<sub>本仓库提供预览版下载和使用说明。ZYNEX 自有源码和开源许可尚未发布。第三方许可见发行包中的 THIRD-PARTY-NOTICES.txt。</sub>
