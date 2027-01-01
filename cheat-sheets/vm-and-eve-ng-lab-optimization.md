# VMware Workstation & EVE-NG Lab Optimization

A complete tuning baseline for running nested QEMU/KVM network labs (Cisco vIOS, IOL, VPCS, and headless Lubuntu nodes) quietly and efficiently on Windows 10 + VMware Workstation.

---

## 1. Hardware & OS Profile

* **Laptop Model:** Lenovo ThinkBook 16 G7
* **CPU:** AMD Ryzen 7 7735HS (8 physical cores / 16 threads)
* **Installed RAM:** 32 GB DDR5 (4800 MHz; 30.3 GB usable)
* **Host OS:** Windows 10 (dual-boot setup with unused Windows 11 partition)
* **Hypervisor & Lab Stack:** VMware Workstation hosting EVE-NG Community Edition (Ubuntu 22.04.4 LTS, kernel `6.7.5-eveng-6-ksm+`) running nested QEMU/KVM nodes

---

## 2. Windows 10 Power, Thermal & Host Baseline

* **Power Slider & Sleep:**
  * Power slider set to **Better performance** (balanced middle setting).
  * AC sleep set to **2 hours** to prevent Windows Standby/Sleep from pausing or terminating nested QEMU processes during active labs.
* **PCIe ASPM & USB Selective Suspend:**
  * Restored to factory power-saving defaults via Admin PowerShell (`ASPM = Moderate` on AC / `Maximum` on Battery; `USB Selective Suspend = Enabled`) so PCIe and USB4 drop into low-power states between VM bursts.
* **Hardware & Battery Maintenance:**
  * Internal cooling fan cleaned of dust.
  * Problematic external WD USB-SATA drive disconnected from monitor USB4 hub (eliminated system freezes).
  * Firmware battery **Conservation Mode** active (~79% charge cap while plugged in).

---

## 3. VMware Workstation & `.vmx` Tuning (EVE-NG VM)

* **CPU Allocation:** `6` vCPUs (`1` socket × `6` cores), leaving **2 dedicated physical cores** free for Windows 10, VMware host threads, and SuperPuTTY to prevent thread contention and fan spikes:
  ```ini
  numvcpus = "6"
  cpuid.coresPerSocket = "6"
  vhv.enable = "TRUE"
  ```
* **Memory Allocation & Paging:** `16000` MB (~15.6 GB) allocated to EVE-NG, leaving ~14.7 GB for Windows 10. Added to `.vmx` to prevent background page scanning and stop VMware from writing a 16 GB `.vmem` swap file to the NVMe SSD:
  ```ini
  memsize = "16000"
  MemTrimRate = "0"
  mainMem.useNamedFile = "FALSE"
  ```
* **Virtual Hardware & Display Stripped:**
  * Disabled 3D acceleration and reduced virtual VRAM from 8 GB to 16 MB (with `1024x768` console resolution for crisp CLI readability).
  * Disabled unused virtual devices (Sound Card, USB 1.1/2.0 controllers, CD/DVD optical drive).
  * Preserved existing `e1000` network adapter mappings (`ethernet0`–`ethernet3`).
  ```ini
  mks.enable3d = "FALSE"
  svga.graphicsMemoryKB = "16384"
  sound.present = "FALSE"
  usb.present = "FALSE"
  ehci.present = "FALSE"
  sata0:1.present = "FALSE"
  ```

---

## 4. SuperPuTTY & EVE-NG Console Workflow

* **SuperPuTTY (`v1.5.0.1`):**
  * Added `SuperPutty.exe` to Windows Defender Controlled Folder Access exclusions.
  * Migrated settings folder to `C:\Users\matri\SuperPuTTY` and disabled startup update checks.
* **Unified Telnet Tab Workflow (No VNC/RDP Needed):**
  * Configured GRUB (`console=tty1 console=ttyS0,115200n8`) and enabled `serial-getty@ttyS0.service` across all Lubuntu templates so routers, switches, VPCS, and Linux servers open as CLI tabs inside a single SuperPuTTY window.

---

## 5. EVE-NG KSM, Node Templates & Linux Image Optimization

* **KSM Memory Deduplication Verified:**
  * Kernel `6.7.5-eveng-6-ksm+` automatically reclaims **~2.68–2.75 GB** of duplicate RAM across 11–14 concurrent nodes (`~703,600–721,252` shared 4 KB pages).
  * Under full multi-area OSPF/HSRP/DHCP lab load, Windows RAM stays around **18.8–22.4 GB (62–74%)** with **8–11.6 GB free** and **~18–20% host CPU**.
* **Slimmed Lubuntu 24.04 Master Images (`linux-lubuntu-24.04` & `linux-lubuntu-radius`):**
  * Switched default boot target from GUI (`sddm`/`LXQt`) to headless CLI (`multi-user.target`).
  * Disabled background `snapd` services and `apt-daily` / `motd-news` / `fstrim` timers.
  * Replaced the HWE desktop kernel with Ubuntu's slim VM kernel (`linux-image-virtual`), purged ~950 MB of unused drivers/headers, enabled `ttyS0` serial console, and committed changes permanently to the backing `qcow2` images (`qemu-img commit`).
* **EVE-NG Default Linux Template (`/opt/unetlab/html/templates/amd/linux.yml` & `intel/linux.yml`):**
 ```yaml
  ---
  type: qemu
  description: Linux
  name: Linux
  cpulimit: 1
  icon: Server-2D-Linux-S.svg
  cpu: 1
  ram: 512
  ethernet: 2
  console: telnet
  shutdown: 1
  qemu_arch: x86_64
  qemu_nic: virtio-net-pci
  #qemu_options: -machine type=pc,accel=kvm -vga std -usbdevice tablet -boot order=cd -cpu host
  #For headless telnet changing qemu_options to "-machine type=pc,accel=kvm -vga none -cpu host"
  #eliminates the unused virtual display adapter and USB tablet polling on every new Linux node.
  qemu_options: -machine type=pc,accel=kvm -vga none -cpu host
  ...
  ```
