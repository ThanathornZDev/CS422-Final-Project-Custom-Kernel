# CS422 Operating System - Final Project
## Topic 1: Linux Kernel Compilation & Code Modification

โปรเจกต์นี้เป็นส่วนหนึ่งของรายวิชา **CS422 Operating System Section 327B** โดยมีวัตถุประสงค์เพื่อศึกษาโครงสร้างภายในของ Linux Kernel การแก้ไข Source Code ระดับ Kernel Space รวมถึงกระบวนการ Configure, Compile และติดตั้ง Custom Kernel ลงบนระบบปฏิบัติการ Ubuntu Server

---

## 👥 สมาชิกในกลุ่ม (Group Members)

| รหัสนักศึกษา | ชื่อ - นามสกุล | เลขที่ | Github |
| :---: | :--- | :---: | :---: |
| `1670702933` | นาย บงกชเพชร ยอดกระโทก | 16 | [@bongkodphetr](https://github.com/bongkodphetr) |
| `1670702941` | นาย ธนาธรณ์ คงมาก | 17 | [@ThanathornZDev](https://github.com/ThanathornZDev) |  
| `1670707320` | นางสาว เพ็ญศิณี เทียนภักดีประสาท | 35 | [@am1918](https://github.com/am1918)  |

---

## 🎥 วิดีโอนำเสนอ (Video Presentation)

- **YouTube (Unlisted):** https://www.youtube.com/watch?v=oo-Db9tiCHo

---

## 🛠️ สภาพแวดล้อมที่ใช้ในการพัฒนา (Environment)

- **Host OS:** Windows 11 (VMware Workstation Pro)
- **Guest OS:** Ubuntu Server (64-bit)
- **Base Kernel Version:** Linux Kernel `6.12.6`
- **Custom Kernel Version:** `6.12.6-CS422FINALV9`
- **Compiler:** GCC 15 (Compiled with `-std=gnu11` flag)

---

## 📝 รายละเอียดการแก้ไข Source Code (Code Modifications)

ในการพัฒนาครั้งนี้ ได้ทำการแก้ไขไฟล์หลักจำนวน 2 ไฟล์ภายใน Kernel Source Tree ดังนี้:

### 1. `Makefile`
กำหนดชื่อเวอร์ชันต่อท้าย (`EXTRAVERSION`) ในบรรทัดที่ 4 เพื่อระบุตัวตนของ Custom Kernel ให้แตกต่างจาก Kernel มาตรฐานของระบบปฏิบัติการ
```makefile
VERSION = 6
PATCHLEVEL = 12
SUBLEVEL = 6
EXTRAVERSION = -CS422FINALV9
```

### 2. `arch/x86/kernel/setup.c`
แทรกคำสั่ง `printk()` ร่วมกับ Log Level `KERN_INFO` ภายในฟังก์ชัน `void __init setup_arch(char **cmdline_p)` (ต่อจาก `early_cpu_init();`) เพื่อพิมพ์ข้อความแจ้งเตือนลงใน Kernel Ring Buffer ตั้งแต่ช่วงเริ่มต้นของการบูตสถาปัตยกรรม x86 (`[ 0.000000]`)
```c
printk(KERN_INFO "\n=========================================\n");
printk(KERN_INFO " CS422 FINALPROJECT CUSTOM KERNEL BOOT SUCCESS V9!\n");
printk(KERN_INFO "=========================================\n\n");
```

---

## ⚙️ ขั้นตอนการ Build และติดตั้ง (Build & Installation Steps)

1. **เตรียม Configuration และปิดการตรวจสอบ Trusted Keys ของ Ubuntu:**
   ```bash
   cp /boot/config-$(uname -r) .config
   make localmodconfig
   scripts/config --disable SYSTEM_TRUSTED_KEYS
   scripts/config --disable SYSTEM_REVOCATION_KEYS
   ```

2. **Compile Kernel Source Code (ระบุมาตรฐาน `-std=gnu11` สำหรับ GCC 15):**
   ```bash
   make -j$(nproc) CC="gcc -std=gnu11" HOSTCC="gcc -std=gnu11" KCFLAGS="-Wno-error" HOSTCFLAGS="-Wno-error"
   ```

3. **ติดตั้ง Kernel Modules, Kernel Image และอัปเดต Bootloader (GRUB):**
   ```bash
   sudo make modules_install -j$(nproc)
   sudo make install
   sudo update-grub
   sudo reboot
   ```

---

## ✅ การตรวจสอบผลลัพธ์ (Verification)

หลังจากทำการ Reboot และเลือกบูตเข้าสู่ `Ubuntu, with Linux 6.12.6-CS422FINALV9` ผ่านเมนู GRUB สามารถตรวจสอบผลลัพธ์ได้ด้วยคำสั่งดังนี้:

1. **ตรวจสอบเวอร์ชันของ Kernel ที่กำลังทำงานอยู่:**
   ```bash
   uname -r
   ```
   **ผลลัพธ์ที่ได้:**
   ```text
   6.12.6-CS422FINALV9
   ```

2. **ตรวจสอบข้อความ Boot จาก Kernel Ring Buffer (`dmesg`):**
   ```bash
   sudo dmesg | grep -C 2 "CUSTOM KERNEL"
   ```
   **ผลลัพธ์ที่ได้:**
   ```text
   [    0.000000] =========================================
   [    0.000000]  CS422 FINALPROJECT CUSTOM KERNEL BOOT SUCCESS V9!
   [    0.000000] =========================================
   ```

---

## 📂 โครงสร้างไฟล์ใน Repository นี้

- `README.md` — เอกสารสรุปรายละเอียดโปรเจกต์ ขั้นตอนการ Compile และผลลัพธ์
- `Makefile` — ไฟล์ตั้งค่าการ Build หลักที่แก้ไขตัวแปร `EXTRAVERSION`
- `setup.c` — ไฟล์ Source Code จาก `arch/x86/kernel/setup.c` ที่แทรกคำสั่ง `printk`
