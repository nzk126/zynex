<p>
<picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="media/orbit-en-dark-still.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="media/orbit-en-light-still.png">
  <source media="(prefers-color-scheme: dark)" srcset="media/orbit-en-dark.gif">
  <img src="media/orbit-en-light.gif" alt="ZYNEX. A new agent. The same project. Five dots follow the workstations’ orbits into the ZYNEX icon." width="1360">
</picture>
</p>

<a href="https://github.com/nzk126/zynex/releases/download/v1.4.0-preview.3.12/ZYNEX-Setup.exe"><picture><source media="(max-width: 640px)" srcset="media/download-en-phone.png"><source media="(min-width: 641px)" srcset="media/download-en.png 3x"><img src="media/download-en-base.png" alt="Download ZYNEX-Setup.exe for Windows" align="middle"></picture></a> [Preview 3.12 release notes](https://github.com/nzk126/zynex/releases/tag/v1.4.0-preview.3.12) · [Set up](#get-started) · [中文](README.md)

**Updating?** Back up the project. Wait for shifts and verification jobs to finish, then quit from the system tray. [Check the installer hash](https://github.com/nzk126/zynex/releases/download/v1.4.0-preview.3.12/SHA256SUMS.txt) and run setup in the existing installation directory.

**ZYNEX is a Windows workbench for AI agents.** It keeps the project brief, assignments and delivery history in one place. When a new agent takes over, it can pick up where the previous one left off.

## Four workstations, one product manual

The writer can revise the installation steps while the fact-checker fixes citations at the end of the same file. Both workstations need permission to edit it. ZYNEX protects each changed range and blocks overlapping edits.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/workbench-dark.png">
  <img src="media/workbench-light.png" alt="ZYNEX workbench showing a sample product manual. The writing and illustration workstations are active." width="1360">
</picture>
</p>

<sub>Sample project · Two workstations are active. The latest submission adds installation steps and image credits to chapter two. The interface shown is in Chinese.</sub>

- **Assign work.** Set the modules and files each workstation may edit. Long-term workstations run in a dedicated Linux environment.
- **Hand it over.** The next agent can read the project documents and submission history without needing the previous chat.
- **Review the result.** Open a review step to inspect the decision, evidence and original errors. Make the call yourself or ask an AI for a recommendation.

## Temporary chats

To turn a shot list into a spreadsheet, open a temporary workstation, select a model and send your notes. Use the copy button on the table to paste the shots into separate columns in Excel. You can archive the chat and reopen it later to continue.

<details>
<summary><strong>See an example · Five shots in a storyboard</strong></summary>

![Temporary chat with columns for shot number, timecode, visuals and transition.](media/preview-3.12-chat.png)

<sub>Offline demo in Chinese. Your model provider may charge for live requests.</sub>

</details>

Set permissions on the left of the composer. Use **＋** for attachments, extensions and MCP connections. Temporary chats use Windows tools for local files. Check what you share with the model. Actions such as deleting caches require separate confirmation.

## Get started

You will need Windows 10 or 11 with WSL 2 support, a USB drive to hold the key and network access to GitHub. Keep a separate project backup while using the preview.

1. Download **[ZYNEX-Setup.exe](https://github.com/nzk126/zynex/releases/download/v1.4.0-preview.3.12/ZYNEX-Setup.exe)** (about 157 KiB). The installer is unsigned. Check its [SHA-256](https://github.com/nzk126/zynex/releases/download/v1.4.0-preview.3.12/SHA256SUMS.txt) before running it. GitHub’s automatic source archives are not installers.
2. For a new installation, choose an empty directory. The installer detects your architecture and verifies the components it downloads. Windows may ask for administrator approval or a restart.
3. Follow setup to select your key drive, encrypted storage, management password and review mode. **打开设置** also works before the first import.
4. Give the one-time import command only to a project agent you trust. Check the index, assignments and writable files. When inviting agents, **each workstation has its own command**.

> **1.4 Preview 3.12**　A first install downloads about 191.8 MiB on x64 or 183.2 MiB on ARM64, excluding Windows components and optional tools. We tested upgrading and launching on x64. We checked the ARM64 components but have not tested this revision on ARM64 hardware.

## Help

<details>
<summary><strong>My key drive is connected. Why is management still locked?</strong></summary>

Choose **直接观测** on the waiting screen to check progress. **← 返回等待现场** takes you back to the selected project. Narrow windows show just the arrow. The control disappears when the drive is verified and the workspace is ready.

Observation and management have separate permissions. Minimizing the app or letting a management session expire does not stop work. Check the key drive, data drive and management indicators. If the workspace is ready but management is locked, choose **解锁管理**, verify the local password, then choose **解锁加密空间**. There is no need to reimport the project or enable full Max access. If a drive is missing, check which one the message names, connect it and choose **重新检测**.

</details>

<details>
<summary><strong>Who reviews the work? What goes to an external service?</strong></summary>

By default, you review requests to start work and to deliver changes. In **设置 → AI 审核**, choose the review mode for each workstation. An AI can review on its own or make a recommendation for you to decide. Direct approval requires explicit confirmation. File boundaries and version checks still apply.

You can use the same API profile for chat and review. Give profiles distinct names to tell providers apart when they offer the same model. Each workstation can have a separate review prompt. External AI review sends relevant materials to the service you select and may incur charges. Check what will be shared and whether the model accepts images.

</details>

<details>
<summary><strong>How do I update, uninstall or export my project?</strong></summary>

**Update** — Back up your project, wait for shifts and checks to finish, quit the app from the tray and run the [new installer](https://github.com/nzk126/zynex/releases/download/v1.4.0-preview.3.12/ZYNEX-Setup.exe). Preview 3 updates reuse verified components. If a directory conflicts with an older environment, keep the old data intact.

**Remove only the app** — Use Windows Installed apps or **打开设置 → 直接卸载** in first-time setup. If an earlier uninstall failed, open the new installer and choose **卸载 ZYNEX**. You do not need to sign in or connect the key drive. This preserves data without exporting a decrypted archive. Keep the paths shown at the end, the original Windows account, the paired device and the password.

**Export a readable project before removing the app** — End active shifts and keep your paired device connected. Choose **设置 → 外观与行为 → 卸载 ZYNEX** or **解密导出并卸载** during first-time setup. ZYNEX checks the ZIP before removing this installation’s dedicated environment and pairing files. The ZIP is **unencrypted**. Keep it somewhere trusted and leave the drive connected until the process finishes. Extract it and open `Files`.

Both options preserve external projects, Git repositories and other WSL distributions.

</details>

[Report a problem](https://github.com/nzk126/zynex/issues/new) with the version, Windows architecture, steps to reproduce and expected and actual behavior. Redact screenshots first. Never post passwords, keys, work tickets, import commands or private project material.

---

<sub>This repository provides preview downloads and instructions. ZYNEX’s own source code and open-source license have not been published. See THIRD-PARTY-NOTICES.txt in the distribution for third-party terms.</sub>
