# WSL2 Troubleshooting on Windows 11

This guide covers common WSL 2 installation, startup, networking, and distribution problems on Windows 11, including Windows 11 Home. WSL 2 runs Linux in a lightweight virtual machine managed by Windows; its distributions are managed with `wsl.exe` and do not normally appear as ordinary virtual machines in Hyper-V Manager.

> **Before changing settings:** Save your work in Linux and Windows. Most repairs below are non-destructive, but avoid unregistering a distribution or deleting its virtual disk unless you have a verified backup. Commands that change Windows features or boot configuration may require an elevated PowerShell or Command Prompt and a Windows restart.

## How WSL 2 fits together

```mermaid
flowchart TB
    HW[PC hardware<br/>Intel VT-x or AMD-V enabled in firmware] --> WIN[Windows 11]
    WIN --> VMP[Virtual Machine Platform<br/>Windows virtualization support]
    VMP --> WSL[WSL service and lightweight managed VM]
    WSL --> DIST[Linux distributions<br/>Ubuntu, Debian, etc.]
    WIN --> CLI[WSL command-line tools<br/>wsl.exe]
    CLI --> DIST
```

WSL 2 requires hardware virtualization and the **Virtual Machine Platform** optional feature. The **Windows Subsystem for Linux** feature is also used for WSL installation and compatibility. Windows 11 Home supports WSL 2; the full Hyper-V role and Hyper-V Manager are not required. The separate **Windows Hypervisor Platform** feature is not generally required just to install or run WSL 2.

## Start with a safe diagnostic check

Open PowerShell and run:

```powershell
wsl --status
wsl --version
wsl --list --verbose
```

If `wsl --version` is not recognized, your WSL installation may use the inbox version of WSL. Continue with `wsl --status` and Windows Update, or update WSL if the command is available.

Check the Windows optional features:

```powershell
Get-WindowsOptionalFeature -Online |
  Where-Object FeatureName -in @(
    'Microsoft-Windows-Subsystem-Linux',
    'VirtualMachinePlatform'
  ) |
  Format-Table FeatureName, State
```

Check whether Windows detects a running hypervisor:

```powershell
Get-CimInstance Win32_ComputerSystem |
  Select-Object HypervisorPresent
```

`HypervisorPresent` is a system-level check, not a WSL health test by itself. Interpret it alongside `wsl --status`, the optional-feature states, firmware virtualization, and any error message.

## Installation and first launch

1. In Task Manager, open **Performance → CPU** and confirm **Virtualization: Enabled**. If it is disabled, enable Intel Virtualization Technology (VT-x) or AMD SVM in UEFI/BIOS; the exact menu varies by PC manufacturer.
2. Install or update WSL from an elevated PowerShell window:

   ```powershell
   wsl --install
   wsl --update
   wsl --set-default-version 2
   ```

3. Restart Windows if prompted. Launch the installed distribution from the Start menu or run `wsl -d Ubuntu` (replace `Ubuntu` with its exact name from `wsl --list --online`).
4. Check the installed distributions and their WSL versions:

   ```powershell
   wsl --list --verbose
   ```

To install a specific distribution, first list available names with `wsl --list --online`, then run `wsl --install -d <Name>`.

## Troubleshooting decision path

```mermaid
flowchart TD
    A[Run wsl --status and wsl -l -v] --> B{What is failing?}
    B -->|Install or error 0x80370102| C[Check firmware virtualization and Virtual Machine Platform]
    B -->|Distribution will not start| D[Run wsl --shutdown, then retry]
    B -->|Old WSL or kernel| E[Run wsl --update and Windows Update]
    B -->|Network or DNS| F[Check VPN, proxy, firewall, and WSL networking]
    C --> G[Restart Windows and test again]
    D --> G
    E --> G
    F --> G
```

## Common errors and fixes

### `0x80370102` or “The virtual machine could not be started”

This commonly means required virtualization support is unavailable or not active. Check, in order:

1. Firmware virtualization (Intel VT-x/AMD SVM) is enabled.
2. **Virtual Machine Platform** is enabled.
3. Windows has been restarted after enabling features or changing firmware settings.
4. The Windows hypervisor is configured to launch at boot if WSL still reports that it cannot start.

To enable the WSL and Virtual Machine Platform features from **PowerShell as Administrator**:

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

Restart Windows after the commands. If a hypervisor boot setting needs repair, first inspect the current setting with `bcdedit /enum {current}`. From an elevated terminal, `bcdedit /set hypervisorlaunchtype auto` configures the Windows hypervisor to launch at boot; restart afterward. On managed or work devices, check with the administrator before changing boot settings.

### `wsl` is not recognized

- Install or update WSL through Windows Update or the Microsoft Store, if available.
- Restart Windows, open a new terminal, and retry `wsl --status`.
- Confirm that the Windows Subsystem for Linux optional feature is enabled.

### WSL opens but a distribution will not start

Try a clean shutdown of WSL, then start the distribution again:

```powershell
wsl --shutdown
wsl -d Ubuntu
```

Use the distribution's exact registered name from `wsl --list --verbose`. If the issue persists, update WSL with `wsl --update` and restart Windows.

### A distribution is using WSL 1 instead of WSL 2

Check the `VERSION` column with `wsl --list --verbose`. Convert an existing distribution only if you intend to use WSL 2 and have backed up important data:

```powershell
wsl --set-version <DistributionName> 2
```

For example: `wsl --set-version Ubuntu 2`. Conversion can take time. Do not use `wsl --unregister` as a troubleshooting shortcut: it deletes that distribution and its Linux files.

### WSL does not appear in Hyper-V Manager

That is expected. WSL manages its lightweight VM and distributions; they are not normally listed as user-managed Hyper-V VMs. Use these commands instead:

```powershell
wsl --list --verbose
wsl --status
```

### WSL networking or DNS is broken

- Check whether a VPN, proxy, endpoint security product, or firewall policy is affecting connectivity. If this is a managed computer, ask the administrator before changing those settings.
- Restart WSL with `wsl --shutdown`, then reopen the distribution.
- Check whether Windows itself can reach the same network or DNS service.
- If the problem began after a Windows or WSL update, install current updates and restart.

Avoid copying random `/etc/resolv.conf` or firewall workarounds from the internet; the right fix depends on the Windows and WSL networking configuration.

## WSL and VMware Workstation / nested ESXi

WSL 2 and VMware Workstation both rely on Windows virtualization capabilities. Their compatibility and nested-virtualization behavior can depend on Windows, WSL, VMware Workstation, firmware, and security settings. A normal VMware VM working does not necessarily mean nested VT-x/EPT is available to an ESXi guest.

Do not disable **Virtual Machine Platform**, the Windows hypervisor, VBS, or Memory Integrity as a first-line WSL fix. Turning off the Windows hypervisor can prevent WSL 2 from starting and may reduce Windows security. If you are deliberately testing a VMware configuration that requires the hypervisor off, record the original boot and security settings, understand the trade-offs, and expect to restart and re-enable the hypervisor before using WSL 2 again.

## Useful WSL commands

| Purpose | Command |
|---|---|
| Show status | `wsl --status` |
| Show WSL package/kernel versions | `wsl --version` |
| List installed distributions and versions | `wsl --list --verbose` |
| List distributions available to install | `wsl --list --online` |
| Install a distribution | `wsl --install -d <Name>` |
| Update WSL | `wsl --update` |
| Stop WSL instances | `wsl --shutdown` |
| Start a distribution | `wsl -d <Name>` |
| Set default WSL version for new installs | `wsl --set-default-version 2` |

## References

- [Install WSL](https://learn.microsoft.com/windows/wsl/install)
- [Basic commands for WSL](https://learn.microsoft.com/windows/wsl/basic-commands)
- [WSL troubleshooting](https://learn.microsoft.com/windows/wsl/troubleshooting)
- [Frequently asked questions about WSL](https://learn.microsoft.com/windows/wsl/faq)
