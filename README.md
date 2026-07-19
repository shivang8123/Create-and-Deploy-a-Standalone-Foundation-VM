# Standalone Foundation VM — Setup & Deployment Guide

 A comprehensive guide to creating, deploying, and configuring a **Standalone Nutanix Foundation VM** for imaging bare-metal nodes and unconfigured clusters.



##  Overview

**Foundation** is a Nutanix tool used to image, deploy, and configure a Nutanix cluster. While a CVM-based Foundation exists, a **Standalone Foundation VM** is often preferred when:
- Imaging nodes from bare metal
- Working in a completely unconfigured environment




##  Prerequisites

- Access to the [Nutanix Support Portal](https://portal.nutanix.com) (login required for downloads)
- A hypervisor to host the Foundation VM:
  - VMware ESXi
  - VMware Workstation
  - Nutanix AHV
  - VirtualBox
- Network connectivity to the same subnet/VLAN where the **IPMI (Out-of-Band management)** and **host data ports** reside



##  Step 1: Download the Foundation Image

1. Log in to the **Nutanix Support Portal**
2. Navigate to **Downloads → Foundation**
3. Download the appropriate standalone VM image format:

| Hypervisor | Format |
|---|---|
| VMware ESXi / Workstation | `.tar` / `.ovf` / `.ova` |
| Nutanix AHV | `.qcow2` |
| VirtualBox | Virtual Appliance |



##  Step 2: Deploy the Virtual Machine

Deployment steps vary depending on the hypervisor.

### For VMware ESXi / vCenter
1. Extract the downloaded `.tar` file (`tar -xf` on Mac/Linux, 7-Zip on Windows)
2. In vCenter/ESXi, select **Deploy OVF Template**
3. Follow the wizard — select the datastore and attach the VM's network adapter to the VLAN that can reach the Nutanix nodes' IPMI and host networks

### For Nutanix AHV
1. Upload the `.qcow2` file via **Prism → Image Configuration**
2. Create a new VM in Prism
3. Assign resources (e.g., **2 vCPUs / 4 GB RAM**)
4. Attach a disk using the `.qcow2` image via **Clone from Image Service**
5. Add a network interface on the correct VLAN



### For VirtualBox (Recommended Setup)

**Import the Appliance:**
1. Open **Oracle VM VirtualBox Manager**
2. **File → Import Appliance...**
3. Browse to the downloaded `.ova`/`.ovf` file
4. Click **Next**, review defaults (2 CPUs, 4 GB RAM), click **Import**

   

**Network Configuration:**
> Since Foundation must be exposed to a specific physical network configure bridged networking:

1. Right-click the imported Foundation VM → **Settings**
2. Go to the **Network** tab
3. Under **Adapter 1**, ensure **Enable Network Adapter** is checked
4. Change **Attached to:** from `NAT` → `Bridged Adapter`
5. Under **Name:**, select the physical NIC connected to the Nutanix nodes' switch
6. Click **Advanced** → set **Promiscuous Mode** to `Allow All`
   - (Required for Foundation's discovery protocols like IPv6 Link-Local)
7. Click **OK** to save



**Power On:**
- Select the Foundation VM → click the green **Start** arrow
- Once booted to the login prompt, proceed to **Step 3**



##  Step 3: Power On and Log In

1. Power on the Foundation VM and open the console
2. Log in with default credentials:

```
Username: nutanix
Password: nutanix/4u
```



##  Step 4: Configure the Network (IP Address)

The Foundation VM needs an IP address to function as an imaging server.

**Check for DHCP:**
```bash
ifconfig -a
```

**Set a Static IP:**
- On the Foundation VM desktop, double-click **`set_foundation_ip_address`**
- Follow the wizard to assign static IP, subnet mask, and gateway

**(Optional) CLI Method:**
Edit the network scripts manually, e.g.:
```bash
/etc/sysconfig/network-scripts/ifcfg-eth0
```
Then restart the network service.



##  Step 5: Upload ISOs and Software Bundles

Before imaging, provide Foundation with the required AOS bundle and hypervisor ISO.

| Item | Location |
|---|---|
| AOS Bundle (`nutanix_installer_package-*.tar.gz`) | `/home/nutanix/foundation/nos` |
| Hypervisor ISO (ESXi / AHV / Hyper-V) | `/home/nutanix/foundation/isos/hypervisor/` |

>  **Tip:** Use `scp` or **WinSCP** to transfer files — avoid drag-and-drop, which can cause corruption.



##  Step 6: Launch the Foundation GUI

1. Open a browser on a machine with network access to the Foundation VM
2. Navigate to:

```
http://<Foundation_IP>:8000/gui
```

3. The Foundation wizard will guide you through:
   - Discovering nodes (via MAC or IPv6 Link-Local)
   - Entering IPMI credentials
   - Mapping IP addresses
   - Starting the cluster imaging process



##  Troubleshooting

###  Error: `VMware Workstation and Hyper-V are not compatible`

VMware Workstation and Hyper-V cannot run simultaneously on Windows.

**Step 1 — Disable via Windows Features**
1. Open **Turn Windows features on or off**
2. Uncheck: `Hyper-V`, `Windows Hypervisor Platform`, `Virtual Machine Platform`
3. Click **OK** and restart

**Step 2 — Disable Virtualization-Based Security** *(if Step 1 fails)*
1. Open **Core Isolation** (under Windows Security)
2. Toggle **Memory Integrity** to `Off`
3. Restart

**Step 3 — Force Disable Hyper-V via CLI** *(if Step 2 fails)*
```cmd
bcdedit /set hypervisorlaunchtype off
```
Restart. To re-enable later:
```cmd
bcdedit /set hypervisorlaunchtype auto
```

**Step 4 — Alternative: Embrace Hyper-V**
> For Windows 10 (2004+) / Windows 11 with VMware Workstation 15.5.5+

1. In **Turn Windows features on or off**, **check** `Hyper-V` and `Windows Hypervisor Platform`
2. Restart
3. In VMware Workstation VM settings → **Processors** → disable **"Virtualize Intel VT-x/EPT or AMD-V/RVI"**
4. VMware will run the VM using Microsoft's hypervisor



###  Error: `VT-x is not available (VERR_VMX_NO_VMX)` or `WHvCapabilityCodeHypervisorPresent is FALSE!`

This occurs when hardware virtualization isn't passed through to the machine running VirtualBox.

**If running inside a VDI/Citrix session (e.g., `xd.nutanix.com`):**
- You cannot run a VM inside another VM unless **Nested Virtualization** is enabled on the host hypervisor
- Run VirtualBox on your **local physical machine** instead, or request VDI admins to enable nested virtualization

**If running on a physical Windows machine:**
1. Enable **Intel VT-x** or **AMD-V** in BIOS/UEFI
2. In **Turn Windows features on or off**, check `Windows Hypervisor Platform` and `Virtual Machine Platform`
   -  Note: Hyper-V enabled can sometimes conflict with VirtualBox. If already checked and it still fails, uncheck `Hyper-V` and reboot



##  Summary

| Step | Action |
|---|---|
| 1 | Download Foundation image from Support Portal |
| 2 | Deploy VM (ESXi / AHV / VirtualBox) |
| 3 | Log in (`nutanix` / `nutanix/4u`) |
| 4 | Configure static IP |
| 5 | Upload AOS bundle + hypervisor ISO |
| 6 | Launch Foundation GUI and begin imaging |




**Maintained by:** Shivang Bhardwaj
