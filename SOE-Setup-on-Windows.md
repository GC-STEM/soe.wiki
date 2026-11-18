<!-- markdownlint-disable-file MD041 -->

This document provides step-by-step instructions for setting up the STEM Standard Operating Environment (SOE) on a Windows system.

If you have installed the SOE on another computer or are comfortable installing applications from the command line, [Quick Setup](#quick-setup) provides an all-at-once setup option.

## Table of Contents <!-- omit from toc -->

1. [Meet system requirements](#meet-system-requirements)
2. [Prepare for SOE](#prepare-for-soe)
3. [Install SOE](#install-soe)
4. [Configure SOE](#configure-soe)
5. [Verify SOE](#verify-soe)
6. [Appendices](#appendices)

## Meet system requirements

The STEM Standard Operating Environment (SOE) and most Course Computing Environments (CCEs) support modern Windows desktop releases, provided the device permits installation of the required software. Devices running **Windows in S mode** or managed by an organization may have restrictions that prevent installation.

If you know your device meets the minimum system requirements, you can skip this step and proceed to [Prepare for SOE](#prepare-for-soe). Otherwise, review the table below to ensure your device is compatible with the STEM Standard Operating Environment (SOE).

### Check Windows info

**Procedure**:

1. Press **Windows** (⊞) + **R** to open the **Run** dialog.
2. Type `ms-settings:about` and press **Enter**.
3. Scroll down to **Windows info** and compare against the table below.

| ✔ | **Field** | **Minimum** | **Recommended** |
| -- | --- | --- | --- |
| ☐ | **Product** | Windows 10 | Windows 11 |
| ☐ | **Edition** | Any not in S mode | Pro |
| ☐ | **Version** | 2004 | Latest available |
| ☐ | **OS build** | 19041 | Latest available |

| ✔ | **Field** | **Windows 10 (min)** | **Windows 11 (min)** | **Recommended** |
| -- | --- | --- | --- |
| ☐ | **Edition** | Windows 10 Home | Windows 11 Home | Windows 11 Pro |
| ☐ | **Version** | 2004 | 21H2 | Latest supported |
| ☐ | **OS build** | 19041 | 22000 | Latest available |

> [!WARNING]
> Older Windows versions may still run the SOE or CCE even after reaching their End of updates date. However, versions that no longer receive security updates may expose your device and personal information to security risks.
>
> We strongly recommend using a Windows version that is still receiving updates. Check Microsoft's [Supported versions of Windows client](https://learn.microsoft.com/en-us/windows/release-health/supported-versions-windows-client) under **General Availability Channel** column to determine whether your Windows version is still supported.

### Check for Windows S Mode

If you know that your device is **NOT** running in Windows S mode, you can skip this section.

**Windows S mode** is a streamlined version of Windows that is designed for security and performance, but it restricts the installation of applications to those available in the Microsoft Store. Windows S mode is incompatible with the STEM Standard Operating Environment (SOE) and course computing environments (CCE). [Learn more](https://support.microsoft.com/en-us/windows/experience/platform-variants/windows-10-and-windows-11-in-s-mode-faq).

1. Open [**Microsoft Store**: *S Mode Support*](ms-windows-store://pdp/?productid=BF712690PMLF&OCID=windowssmodesupportpage).
2. If prompted in your browser, click the **Open Microsoft Store** button.
3. Carefully read the information on the *S Mode Support* page.
   - If it indicates that your device is **NOT running in S Mode**, skip this step.
   - If it indicates that your device is **running in S Mode**, follow the instructions to **switch out of S mode**. Normally, this involves clicking a **Get** button and following the prompts to complete the process. [Learn more](https://support.microsoft.com/en-us/windows/experience/platform-variants/switching-out-of-s-mode-in-windows)
4. Close the **Microsoft Store** window.

> [!WARNING]
> Switching out of Windows S mode is **permanent**. If you remain in S mode, you cannot install the software required for the STEM Standard Operating Environment (SOE) or individual Course Computing Environments (CCEs) on your Windows device.
>
> **Alternative remote computing options may be available**. Check your [Brightspace](https://learn.snhu.edu) course for university-provided virtual desktops, such as Codio. The SOE and many CCEs may also be available through third-party cloud computing services, subject to availability and usage limits. [Learn more](Remote-Computing-Options.md).

### Check for administrative privileges

If you know you have administrator privileges on your Windows device, you can skip this section.

Some software required by the STEM Standard Operating Environment (SOE) and individual Course Computing Environments (CCEs) requires administrator approval during installation.

1. Press **Windows + S**, type **Control Panel**, and open it.
2. Navigate to **User Accounts > User Accounts**.
3. Check your account type:
   - **Administrator:** You can approve software installations yourself.
   - **Standard User:** You may need assistance from someone with administrator privileges.

**If you have a standard user account:**

1. Ask the device's administrator (such as a parent or partner) to assist with the SOE installation.
2. Remain signed in to your own Windows account.
3. When Windows requests administrator credentials, have the administrator review the request and enter their credentials.
4. Continue the installation using your own account.

> [!IMPORTANT]
> Do not sign in to Windows using someone else's account to complete your SOE setup. Some software, settings, and files are specific to individual Windows accounts. The administrator should approve required system changes while your personal development tools and course files remain associated with your account.

If administrator approval is unavailable, **alternative remote computing options may be available**. Check your [Brightspace](https://learn.snhu.edu) course for university-provided virtual desktops, such as Codio. The SOE and many CCEs may also be available through third-party cloud computing services, subject to availability and usage limits. [Learn more](Remote-Computing-Options.md).

## Prepare for SOE

This section provides instructions for preparing your Windows system for the STEM Standard Operating Environment (SOE). Follow the steps in order to ensure your system is ready for a smooth installation.

### Update Windows

We recommend updating Windows before installing the STEM Standard Operating Environment (SOE) or your Course Computing Environment (CCE). Windows updates can improve security, compatibility, and reliability.

1. Save your work, connect to the internet, and plug in your device if it is a laptop.
2. Press **Windows + R** to open Run.
3. Type `ms-settings:windowsupdate` and press **Enter**.
4. Select **Check for updates**.
5. If updates are available, select **Download & install** (if prompted).
6. Restart your device if prompted. Repeat steps 4–6 until no additional updates are available.

You can check your Windows version by opening Run again, entering `ms-settings:about`, and locating **Windows specifications**.

> [!NOTE]
> Updating to a newer Windows release is recommended but not required to attempt SOE installation. If your device cannot install a newer release, you may continue with the SOE installation, provided it meets the minimum requirements.

### Create a restore point

We recommend creating a Windows restore point before installing the STEM Standard Operating Environment (SOE). A restore point lets you undo certain system changes if something goes wrong during installation.

1. Press **Windows + R** to open Run.
2. Type `systempropertiesprotection.exe` and press **Enter**.
3. Under **Protection Settings**, select your Windows drive (usually **C:**).
4. Check its **Protection** status:
   - **On:** Continue to step 5.
   - **Off:** Select **Configure**, choose **Turn on system protection**, and select **Apply**, then **OK**.
5. Select **Create**.
6. Enter `Before SOE Installation` as the description.
7. Select **Create** and wait for Windows to confirm that the restore point was created successfully.
8. Select **Close**, then **OK**.

> [!NOTE]
>
> - You may need administrator approval to enable System Protection or create a restore point.
> - A restore point is not a backup of your personal files. Back up important files separately.
> - If your device does not allow you to create a restore point, you may still attempt SOE installation.

## Install SOE

This section provides step-by-step instructions for installing or updating the STEM Standard Operating Environment (SOE) using a terminal and Windows PowerShell on a system [prepared for the SOE](#prepare-for-soe).

### Open a Terminal

A terminal is a program that provides a text-based interface for interacting with your computer. In this guide, we will use a terminal to enter and run shell commands for installing and updating the SOE.

If this is your first time using a terminal, follow this guide in order. It walks you through each step and provides the exact commands to enter. For more background, you can review [Terminal Basics](Terminal-Basics) at any time.

**Procedure**.

1. Open the **Power User menu** by pressing **Windows key (⊞) + X** or right-clicking **Start (⊞)**.
2. Select **Terminal** or **PowerShell**, depending on which is available on your system.
3. Check the **command prompt**, the line where you enter commands. If it does not start with `PS`, type `powershell` and press **Enter**.

**Expected Output**. You should see a PowerShell command prompt similar to `PS C:\Users\penmen>`. In this example, `penmen` is the Windows username. Your prompt may show your username. Once you have a prompt that starts with `PS`, you are ready to type or paste the commands from this guide. The prompt path is not critical; it simply shows the current working directory.

### Check for WinGet

If you know that WinGet is already installed on your system, you can skip this section and proceed to [**Update WinGet sources**](#update-winget-sources). Otherwise, follow the instructions below to check for its presence and install it if necessary.

**WinGet** is the command-line interface (CLI) for the Windows Package Manager service. WinGet simplifies application management by allowing users to discover, install, upgrade, and configure software efficiently.

**Procedure**. Type the following command at the prompt in the terminal and press **Enter**.

<!-- ci:command-test id=check-winget-installed fixture=empty-repos expect=repo -->
```shell
winget --version
```

> [!TIP]
> Manually type short commands. Doing so reinforces command syntax and helps you remember them. In addition, it is often faster to type them than to copy and paste.

**Expected Output**. If WinGet is installed, you should see the version number displayed, for example `v1.5.10271`. If it is not installed, you will see an error indicating that the command is not recognized.

**If WinGet is installed:** Skip to [**Update WinGet sources**](#update-winget-sources).

**If WinGet is not installed:**

This step installs the **Microsoft App Installer** and the **Windows Package Manager**. The command , also called **WinGet**, which downloads and installs applications through the `winget` command. Its **sources** are software catalogs. Updating them refreshes the package information used to find your STEM tools.

**Procedure**. Click the copy icon (two squares overlapping) on the right side of the command block to copy the entire command to your clipboard. Then paste it into your terminal and press **Enter** to run the command.

<!-- ci:command-test id=install-winget fixture=empty-repos expect=repo -->
```powershell
$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User') + ";$env:LOCALAPPDATA\Microsoft\WindowsApps"; if (-not (Get-Command winget -ErrorAction SilentlyContinue)) { Start-Process "ms-windows-store://pdp/?ProductId=9NBLGGH4NNS1"; Read-Host "In Microsoft Store, click Get button to install App Installer. When finished, return here and press Enter" | Out-Null; Add-AppxPackage -RegisterByFamilyName -MainPackage Microsoft.DesktopAppInstaller_8wekyb3d8bbwe -ErrorAction SilentlyContinue }; if (Get-Command winget -ErrorAction SilentlyContinue) { winget --version; if ($LASTEXITCODE -eq 0) { winget source update --name winget } } else { Write-Warning "WinGet is unavailable. Verify that App Installer finished installing." }
```

> [!TIP]
> Copy and paste long commands. This reduces the chance of errors and saves time compared to typing them manually. Many websites and documentation provide a copy button for copying command blocks. When provided, use them to ensure you copy the entire command block correctly.

### Update WinGet sources

WinGet sources provide catalogs of available applications and fonts for installation or upgrade through WinGet. The three default source names are `msstore`, `winget`,and `winget-font`. [Learn more](https://learn.microsoft.com/windows/package-manager/winget/source).

**Procedure**. Type the command into the terminal and press **Enter** to run the command.

<!-- ci:command-test id=update-winget-sources fixture=empty-repos expect=repo -->
```shell
winget source update
```

**Expected Output**. WinGet lists the sources it updates and shows completion messages, often ending in `Done`. Each source finishes without an error, and the PowerShell prompt returns. [Learn more](https://learn.microsoft.com/windows/package-manager/winget/source).

### Install or Update Windows Terminal

**Windows Terminal** holds command-line sessions in tabs, much like a browser holds web pages in tabs. It lets you keep separate PowerShell sessions open for different projects. This step installs or updates Windows Terminal so it is available for later coursework. [Learn more](https://learn.microsoft.com/windows/terminal/).

**Procedure**. Click the copy icon (two squares overlapping) on the right side of the command block to copy the entire command to your clipboard. Then paste it into your terminal and press **Enter** to run the command.

<!-- ci:command-test id=install-windows-terminal fixture=empty-repos expect=repo -->
```shell
winget install --id Microsoft.WindowsTerminal -e --source winget --accept-source-agreements --accept-package-agreements
```

**Expected Output**. WinGet identifies Windows Terminal and reports a successful installation, or says it is already installed with no available update. The PowerShell prompt returns.

### Install or Update Git for Windows

**Git for Windows** provides Git, Git Bash, and other supporting tools for Windows. [Learn more](https://gitforwindows.org/).

**Git** is a version control system that records changes to files so you can review earlier work, track changes, and restore previous versions, if needed. [Learn more](https://git-scm.com/).

**Git Bash** provides GNU Bash (Bourne Again SHell) emulation environment for Windows, allowing you to run bash commands and other Unix-like utilities from the terminal, similar to a Linux or macOS environment. Bash is the primary command-line shell used in the STEM Standard Operating Environment (SOE). [Learn more](https://www.gnu.org/software/bash/).

**Procedure**. Click the copy icon (two squares overlapping) on the right side of the command block to copy the entire command to your clipboard. Then paste it into your terminal and press **Enter** to run the command.

<!-- ci:command-test id=install-git fixture=empty-repos expect=repo -->
```powershell
winget install --id Git.Git -e --source winget --accept-source-agreements --accept-package-agreements
if ((($gitUserPath = [Environment]::GetEnvironmentVariable('Path', 'User')) -split ';') -notcontains 'C:\Program Files\Git') { [Environment]::SetEnvironmentVariable('Path', ($gitUserPath + ';C:\Program Files\Git').Trim(';'), 'User') }
```

If a User Account Control (UAC) prompt appears, click **Yes** to allow the installation to proceed. [Learn more](https://learn.microsoft.com/windows/security/application-security/application-control/user-account-control/).

**Expected Output**. WinGet identifies Git and reports a successful installation, or says it is already installed with no available update. The PowerShell prompt returns.

### Install or Update GitHub CLI

**GitHub CLI** provides the `gh` command-line interface (CLI) for working with GitHub from your terminal. This CLI tool lets you manage repositories, report issues, and change settings on GitHub without leaving your terminal. [Learn more](https://cli.github.com/).

**Procedure**. Click the copy icon (two squares overlapping) on the right side of the command block to copy the entire command to your clipboard. Then paste it into your terminal and press **Enter** to run the command.

<!-- ci:command-test id=install-github-cli fixture=empty-repos expect=repo -->
```shell
winget install --id GitHub.cli -e --source winget --accept-source-agreements --accept-package-agreements
```

**Expected Output**. WinGet identifies GitHub CLI and reports a successful installation, or says it is already installed with no available update. The PowerShell prompt returns.

### Install or Update PowerShell 7

**PowerShell** is a command-line shell and scripting language. A **script** is a saved set of commands that automates tasks, such as setting up a course repository. [Learn more](https://learn.microsoft.com/powershell/scripting/overview).

Windows includes **Windows PowerShell 5.1** (`powershell.exe`), which runs only on Windows. **PowerShell 7+** (`pwsh.exe`) is the newer, cross-platform edition for Windows, macOS, and Linux. We install PowerShell 7 to provide a consistent environment for the STEM setup and automation scripts used in this course. On Windows, PowerShell 7+ installs alongside PowerShell 5.1. [Learn more](https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows).

**Procedure**. Click the copy icon (two squares overlapping) on the right side of the command block to copy the entire command to your clipboard. Then paste it into your terminal and press **Enter** to run the command.

<!-- ci:command-test id=install-powershell fixture=empty-repos expect=repo -->
```shell
winget install --id Microsoft.PowerShell -e --source winget --accept-source-agreements --accept-package-agreements
```

**Expected Output**. WinGet identifies PowerShell and reports a successful installation, or says it is already installed with no available update. The PowerShell prompt returns.

### Install or Update Python Install Manager

**Python Install Manager** (PIM) installs and manages Python interpreters—the software that runs Python code. Its `pymanager` command lets you install, list, update, and remove Python versions. As you progress to more advanced courses or projects, you may need more than one Python version. PIM helps you manage those versions when the need arises. [Learn more](https://docs.python.org/3/using/windows.html#python-install-manager).

**Procedure**. Click the copy icon (two squares overlapping) on the right side of the command block to copy the entire command to your clipboard. Then paste it into your terminal and press **Enter** to run the command.

<!-- ci:command-test id=install-python-install-manager fixture=empty-repos expect=repo -->
```shell
winget install --id Python.PythonInstallManager -e --source winget --accept-source-agreements --accept-package-agreements
```

**Expected Output**. WinGet identifies Python Install Manager and reports a successful installation, or says it is already installed with no available update. The PowerShell prompt returns.

### Install or Update Visual Studio Code

**Visual Studio Code** (VS Code) is the most popular extensible code editor. A code editor is an application for writing and editing code and related documents. Extensible means it can be enhanced with extensions to support additional languages, tools, and workflows, allowing you to complete all your development tasks in one place. [Learn more](https://code.visualstudio.com/docs/setup/windows).

**Procedure**. Click the copy icon (two squares overlapping) on the right side of the command block to copy the entire command to your clipboard. Then paste it into your terminal and press **Enter** to run the command.

<!-- ci:command-test id=install-visual-studio-code fixture=empty-repos expect=repo -->
```shell
winget install --id Microsoft.VisualStudioCode -e --source winget --accept-source-agreements --accept-package-agreements
```

**Expected Output**. WinGet identifies Visual Studio Code and reports a successful installation, or says it is already installed with no available update. The PowerShell prompt returns.

### Refresh Terminal Path

When you type a command such as `git` or `pymanager`, PowerShell uses **PATH** to find the program. PATH is a Windows setting that lists the folders to search.

The installers updated Windows’ saved PATH, but your terminal may still be using an older copy. This step refreshes it and checks your installation progress before you continue. [Learn more](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_environment_variables).

**Procedure**. Click the copy icon (two squares overlapping) on the right side of the command block to copy the entire command to your clipboard. Then paste it into your terminal and press **Enter** to run the command.

<!-- ci:command-test id=refresh-session-path fixture=empty-repos expect=repo -->
```powershell
$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User'); Get-Command git, git-bash, gh, pwsh, pymanager, code
```

**Expected Output**. PowerShell displays a table listing all six commands without errors, as in the example below. The example uses `penmen` as the Windows username. Your output will show current version numbers or `0.0.0.0`. In addition, your source paths may vary. Your output will also show your own username instead of `penmen`. This is normal and expected. The key indicator of success is that all six commands appear without errors.

```text
CommandType Name           Version   Source
----------- ----           -------   ------
Application git.exe        2.56.0.4  C:\Program Files\Git\cmd\git.exe
Application git-bash.exe   2.56.0.4  C:\Program Files\Git\git-bash.exe
Application gh.exe         0.0.0.0   C:\Program Files\GitHub CLI\gh.exe
Application pwsh.exe       0.0.0.0   C:\Users\penmen\AppData\Local\Microsoft\...
Application pymanager.exe  0.0.0.0   C:\Users\penmen\AppData\Local\Microsoft\...
Application code.cmd       0.0.0.0   C:\Users\penmen\AppData\Local\Programs\...
```

If a command is not recognized, repeat that tool’s installation step. Then run this command block again. **Do not continue until all six commands appear without errors.**

---

### Install or Update Python Interpreter

The **Python interpreter** is the program that reads and runs Python code. You will use it for tasks such as calculations, data analysis, and automation. The command below uses Python Install Manager to install the SOE Python version. [Learn more](https://docs.python.org/3/using/windows.html#installing-runtimes).

**Procedure**. Click the copy icon (two squares overlapping) on the right side of the command block to copy the entire command to your clipboard. Then paste it into your terminal and press **Enter** to run the command.

<!-- ci:command-test id=install-python-interpreter fixture=empty-repos expect=repo -->
```shell
pymanager exec -V:3.12 --version
```

**Expected Output**. Look for a line beginning with `Python 3.12`, followed by a patch number. The patch number will vary; the important part is that the interpreter reports version **3.12**. The PowerShell prompt returns.

### Install or Update VS Code Extensions

**Extensions** are add-ons that give VS Code extra features. The extensions below provide support for Python and PowerShell, check code and spelling, keep formatting consistent, create diagrams, and preview or export Markdown documents. These features help you write and review course assignments. [Learn more](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace).

**Procedure**. Click the copy icon (two squares overlapping) on the right side of the command block to copy the entire command to your clipboard. Then paste it into your terminal and press **Enter** to run the command.

<!-- ci:command-test id=install-vscode-extensions fixture=empty-repos expect=repo -->
```powershell
& { $soeNodeOptions = $env:NODE_OPTIONS; try { $env:NODE_OPTIONS = "$soeNodeOptions --disable-warning=DEP0169".Trim(); (Invoke-RestMethod "https://raw.githubusercontent.com/GC-STEM/SOE/main/.vscode/extensions.json").recommendations | ForEach-Object { code --install-extension $_ --force } } finally { $env:NODE_OPTIONS = $soeNodeOptions } }
```

**Expected Output**. Each command names an extension and reports that it was successfully installed or is already installed. All commands should finish without an error.

### Next Steps

Congratulations on completing the step-by-step installation of the STEM Standard Operating Environment (SOE) on Windows. If you need to re-install the SOE on the same machine or a different one, consider following the [**Quick Setup**](#quick-setup) guide for faster installation.

You have not completed the SOE setup process yet. The next setup phase is to [**Configure the SOE**](Configure) with your personal information.

## Configure SOE

This section provides step-by-step instructions for configuring the STEM Standard Operating Environment (SOE) using a terminal and Windows PowerShell.

### Configure GitHub CLI

**Procedure**. Click the copy icon (two squares overlapping) on the right side of the command block to copy the entire command to your clipboard. Then paste it into your terminal and press **Enter** to run the command. Follow the on-screen instructions to complete the authentication process.

<!-- ci:command-test id=gh-auth-login fixture=empty-repos expect=repo -->
```shell
gh auth login --clipboard --hostname github.com --git-protocol https --web
```

### Configure Git

**Procedure**. Click the copy icon (two squares overlapping) on the right side of the command block to copy the entire command to your clipboard. Then paste it into your terminal and press **Enter** to run the command.

<!-- ci:command-test id=git-config fixture=empty-repos expect=repo -->
```powershell
$user = gh api user | ConvertFrom-Json
git config --global user.name $(if ($user.name) { $user.name } else { $user.login })
git config --global user.email "$($user.id)+$($user.login)@users.noreply.github.com"
gh auth setup-git
git config --global --get-regexp '^user\.(name|email)$'
```

### Configure VS Code

1. Sign-in/authorize GitHub
2. Set default Python interpreter to version 3.12

## Verify SOE

This section provides instructions for verifying the STEM Standard Operating Environment (SOE) using a terminal and Windows PowerShell.

**Procedure**. Copy the command block into the terminal and press **Enter**.

<!-- ci:command-test id=verify-soe-windows fixture=empty-repos expect=repo -->
```shell
winget --version
git --version
gh --version
pwsh --version
pymanager exec -V:3.12 --version
code --version
code --list-extensions
git config --global user.name
git config --global user.email
gh auth status --hostname github.com
```

**Expected Output**. Example output is shown below. Square brackets identify information specific to your computer or account. Version numbers, authentication details, and additional extensions may differ. Check that PowerShell is version 7 or later, Python is version 3.12, your account details are correct, and all required extensions appear for the STEM Standard Operating Environment (SOE).

```text
[PS C:\Users\username]> winget --version
v1.29.380
[PS C:\Users\username]> git --version
git version 2.56.0.windows.4
[PS C:\Users\username]> gh --version
gh version 2.103.3 (2026-10-26)
https://github.com/cli/cli/releases/tag/v2.103.3
[PS C:\Users\username]> pwsh --version
PowerShell 7.6.9
[PS C:\Users\username]> pymanager exec -V:3.12 --version
Python 3.12.10
[PS C:\Users\username]> code --version
1.144.1
261c84cb1eddf11235f9e2c921425e9663fbe556
x64
[PS C:\Users\username]> git config --global user.name
[Your GitHub Username]
[PS C:\Users\username]> git config --global user.email
[Your GitHub UserID + Username]@users.noreply.github.com
[PS C:\Users\username]> gh auth status --hostname github.com
github.com
  ✓ Logged in to github.com account [Your GitHub Username] (keyring)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
[PS C:\Users\username]> code --list-extensions
bierner.github-markdown-preview
bierner.markdown-checkbox
bierner.markdown-emoji
bierner.markdown-footnotes
bierner.markdown-preview-github-styles
charliermarsh.ruff
editorconfig.editorconfig
hediet.vscode-drawio
ms-python.debugpy
ms-python.python
ms-python.vscode-pylance
ms-python.vscode-python-envs
ms-vscode.powershell
streetsidesoftware.code-spell-checker
yzane.markdown-pdf
```

## Appendices

### Quick Setup

This section provides a single command block for setting up the STEM Standard Operating Environment (SOE) using a terminal and Windows PowerShell on a system [prepared for the SOE](#prepare-for-soe).

**Procedure**. Copy the command block into the terminal and press **Enter** to run the commands. Follow any prompts that appear during the installation process.

```powershell
winget source update
winget install --id Microsoft.WindowsTerminal -e --source winget --accept-source-agreements --accept-package-agreements
winget install --id Git.Git -e --source winget --accept-source-agreements --accept-package-agreements
winget install --id GitHub.cli -e --source winget --accept-source-agreements --accept-package-agreements
winget install --id Microsoft.PowerShell -e --source winget --accept-source-agreements --accept-package-agreements
winget install --id Python.PythonInstallManager -e --source winget --accept-source-agreements --accept-package-agreements
winget install --id Microsoft.VisualStudioCode -e --source winget --accept-source-agreements --accept-package-agreements
$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')
pymanager install 3.12 --quiet
git clone https://github.com/GC-STEM/SOE.git "$HOME/Repos/_shared/SOE"
(Get-Content "$HOME/Repos/_shared/SOE/.vscode/extensions.json" -Raw | ConvertFrom-Json).recommendations | ForEach-Object { code --install-extension $_ }
gh auth login --clipboard --hostname github.com --git-protocol https --web
$user = gh api user | ConvertFrom-Json
git config --global user.name $(if ($user.name) { $user.name } else { $user.login })
git config --global user.email "$($user.id)+$($user.login)@users.noreply.github.com"
gh auth setup-git
git config --global --get-regexp '^user\.(name|email)$'
```

### Terminal Basics

### Update SOE
