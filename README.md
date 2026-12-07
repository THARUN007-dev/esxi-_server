# esxi-_server

Educational documentation for installing and troubleshooting VMware Workstation, VMware ESXi 7.0.3, Windows 11 virtualization, WSL 2, and nested virtualization.

## Virtualization documentation

- [WSL 2 troubleshooting](Documentation/WSL2-Troubleshooting.md)
- [Existing VMware ESXi installation guide](#download-and-install-vmware-esxi)
- [VMware VT-x troubleshooting](#intel-vt-x-error-in-vmware-workstation)

## Lab environment

- Windows 11
- Intel Core i7 12th Generation
- VMware Workstation
- VMware ESXi 7.0.3
- WSL 2 with Ubuntu or Debian
- Nested virtual machines

---

## Download and install VMware ESXi

### Download VMware Workstation

Download VMware Workstation from a source you trust and verify it against official or vendor-provided information. The repository previously linked to Softpedia:

https://www.softpedia.com/get/System/OS-Enhancements/VMware-Workstation.shtml

![VMware download](images/Vmaredownload.png)

### Download VMware ESXi

The repository previously used an Internet Archive entry for VMware ESXi 7:

https://archive.org/details/vmware-esxi-7

![ESXi download](images/esxidownload.png)

---

## Install VMware Workstation and create an ESXi virtual machine

1. Install VMware Workstation Pro.
2. Open VMware Workstation and select **Create a New Virtual Machine**.
3. Select **Custom (advanced)**.
4. Select the ESXi ISO.
5. Set the guest operating system family and version appropriately for the ESXi release.
6. Configure CPU, memory, storage, and networking.

![Step 1](images/vm1.png)

![Step 2](images/vm2.png)

![Step 3](images/vm3.png)

![Step 4](images/vm4.png)

![Step 5](images/vm5.png)

![Step 6](images/vm6.png)

For nested ESXi testing, shut down the ESXi virtual machine and enable **Virtualize Intel VT-x/EPT or AMD-V/RVI** in VMware Workstation's **VM Settings → Processors** section. Repeatedly use too little memory or oversized virtual hardware without checking the host resources can cause ESXi or nested VM failures.

---

## Install ESXi Server

Start the ESXi virtual machine and follow the ESXi installer prompts.

![ESXi installation](images/vm11.png)

At the ESXi console, press `F2`, then enter the configured username and password. The default account is `root`; choose a strong password during setup.

![ESXi console](images/vm12.png)

![ESXi login](images/vm13.png)

Open the network configuration menu and verify the IPv4 settings. Confirm that the desired configuration is selected, then save and return to the main page to view the assigned IP address.

![ESXi network configuration](images/vm14.png)

![ESXi network settings](images/vm15.png)

![ESXi IP address](images/vm16.png)

Open the address shown by ESXi in a browser to access the ESXi web interface, usually using HTTPS:

```text
https://<ESXi-IP-address>/
```

Sign in using the account configured during installation. In ESXi, use **Virtual Machines → Create/Register VM** to create a virtual machine. Select **Create a new virtual machine**, enter a name, choose the datastore and guest operating system, assign CPU and memory, configure storage and networking, and finish the wizard.

### Insufficient physical memory

An ESXi message such as:

```text
Expected system overhead exceeds amount of installed physical memory
```

means the nested ESXi environment may not have enough usable memory. Increase the ESXi VM's memory in VMware only after leaving sufficient memory for Windows and VMware. The minimum and practical memory requirements differ between ESXi versions and nested workloads.

![Memory troubleshooting 1](images/vm21.png)

![Memory troubleshooting 2](images/vm22.png)

![Memory troubleshooting 3](images/vm23.png)

![Memory troubleshooting 4](images/vm24.png)

![Memory troubleshooting 5](images/vm25.png)

![Memory troubleshooting 6](images/vm26.png)

![Memory troubleshooting 7](images/vm27.png)

![Memory troubleshooting 8](images/vm28.png)

---

## Intel VT-x error in VMware Workstation

Intel VT-x allows the processor to provide hardware virtualization. If VMware reports that VT-x is unavailable or nested virtualization is unsupported, inspect the complete virtual machine and Windows configuration.

Check Windows and CPU virtualization information:

```powershell
systeminfo
```

In Task Manager, open **Performance → CPU** and check **Virtualization**.

### 1. Enable virtualization in BIOS or UEFI

Restart the PC and enter firmware setup, commonly using `F2`, `Delete`, `Esc`, or `F10`. Look for an option named **Intel Virtualization Technology**, **Intel VT-x**, or **Virtualization** and enable it. Save and restart Windows.

### 2. Check Windows virtualization features

Open **Turn Windows features on or off**:

```powershell
optionalfeatures
```

Relevant features include:

- Virtual Machine Platform
- Windows Subsystem for Linux
- Windows Hypervisor Platform
- Microsoft Hyper-V, where it is available

Do not disable features or security protections merely to force VMware to work. WSL 2 needs Virtual Machine Platform and the Windows hypervisor. Disabling security features can reduce protection.

### 3. Check and repair the hypervisor boot setting

Display the current boot configuration:

```powershell
bcdedit /enum {current}
```

Enable the Windows hypervisor at boot:

```powershell
bcdedit /set hypervisorlaunchtype auto
```

Then restart Windows. Disabling the hypervisor is not a first-line repair and can prevent WSL 2 from starting:

```powershell
bcdedit /set hypervisorlaunchtype off
```

Only use this mode for controlled VMware troubleshooting, record the original configuration, and re-enable it afterward.

### 4. Enable nested virtualization in VMware

1. Shut down the ESXi virtual machine.
2. Open VMware Workstation **VM Settings**.
3. Select **Processors**.
4. Enable **Virtualize Intel VT-x/EPT or AMD-V/RVI**.
5. Save and start the VM.

For VMware and nested ESXi limitations, also review the VMware compatibility and hardware-virtualization documentation provided by VMware/Broadcom.

---

## Bridged network configuration

For an ESXi VM using a bridged network:

1. In VMware Workstation, open **Edit → Virtual Network Editor**.
2. Change settings as administrator if VMware requests elevation.
3. Select `VMnet0`.
4. Choose **Bridged** and select the physical network adapter that provides the host's LAN connection.

![VMware network editor](images/vm31.png)

![VMnet0 device selection](images/vm32.png)

Ensure the ESXi VM receives a valid IPv4 address from the same network or configure an appropriate static address. Test reachability from another device and verify no duplicate IPv4 address is in use.

---

## WSL 2 troubleshooting

For WSL installation, error `0x80370102`, WSL 1/2 conversion, Hyper-V Manager visibility, networking, VMware compatibility, and recovery commands, see:

[Documentation/WSL2-Troubleshooting.md](Documentation/WSL2-Troubleshooting.md)

Quick checks:

```powershell
wsl --status
wsl --list --verbose
wsl --update
wsl --shutdown
```

WSL distributions are managed by WSL and do not normally appear as ordinary Hyper-V Manager virtual machines. Windows 11 Home supports WSL 2 through Virtual Machine Platform without the full Hyper-V role.

---

## Virtualization learning objectives

1. Understand Type 1 and Type 2 hypervisors.
2. Learn nested virtualization.
3. Configure VMware ESXi.
4. Understand Windows virtualization infrastructure.
5. Troubleshoot WSL 2.
6. Compare Hyper-V-enabled and direct VMware configurations.
7. Learn virtual networking and server administration.

## Author

Tharun

## Purpose

Educational virtualization laboratory and technical documentation.
