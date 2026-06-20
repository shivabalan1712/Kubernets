# WSL 2 and Ubuntu Installation Guide

This document logs the step-by-step installation and verification of the Windows Subsystem for Linux (WSL 2) and the Ubuntu distribution.

---

## 1. Checking Current WSL Distribution Status

Before setting up, we verified the WSL status and active distributions.

```cmd
C:\Users\Shiva Balan K>wsl -l -v
Windows Subsystem for Linux has no installed distributions.
You can resolve this by installing a distribution with the instructions below:

Use 'wsl.exe --list --online' to list available distributions
and 'wsl.exe --install <Distro>' to install.
```

> [!NOTE]
> The message `WSL1 is not supported with your current machine configuration` indicates that WSL 2 is configured as the default and only supported version on this Windows 11 system.

---

## 2. Installing Ubuntu Distribution

To install the default Ubuntu distribution, run the following command in Command Prompt (CMD) or PowerShell:

```cmd
wsl --install -d Ubuntu
```

### Installation Workflow
1. Run the command and wait for WSL to download and install the package.
2. Restart the system if prompted to complete the installation.
3. Upon reboot, the Ubuntu terminal opens automatically and prompts for UNIX credentials:
   - **Enter new UNIX username**: `shiva` (example)
   - **Enter new UNIX password**: `********`

---

## 3. Verifying the Installation

After installing Ubuntu, verify that it is registered under WSL 2 by running:

```cmd
wsl -l -v
```

### Expected Output
```text
  NAME      STATE           VERSION
* Ubuntu    Stopped         2
```
This confirms that Ubuntu is installed, configured as Version 2 (WSL 2), and currently stopped.
