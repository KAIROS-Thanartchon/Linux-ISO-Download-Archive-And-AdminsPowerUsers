# 🐧 Linux ISO Download Archive (For Pro IT Admins & Power Users)

รวมลิงก์ดาวน์โหลด Linux เวอร์ชันเก่า/เวอร์ชันย่อย/Netboot/Alternative ที่ **เว็บหลักไม่โชว์** 

---

## ✅ Ubuntu Official Release Archive
- 🌐 **Main:** https://releases.ubuntu.com/
- 🌐 **Main:** https://old-releases.ubuntu.com/releases/  &nbsp;&nbsp;&nbsp;&nbsp;**เราชอบอันนี้นะ
- 📥 ตัวอย่าง:
  - [22.04.4 LTS : Web](https://old-releases.ubuntu.com/releases/22.04.4/)
  - [22.04.4 LTS Desktop ISO](https://old-releases.ubuntu.com/releases/22.04.4/ubuntu-22.04.4-desktop-amd64.iso)

---

## ✅ Ubuntu Alternative / Netboot / Legacy
- 🌐 https://cdimage.ubuntu.com/
- 🧰 หมวดหมู่:
  - `/daily-live/` → Daily build
  - `/netboot/` → Minimal net install
  - `/legacy-server/` → Server ISO เก่าๆ

---

## ✅ Debian ISO Archive
- 🌐 https://cdimage.debian.org/cdimage/
- 🧱 ตัวอย่าง:
  - [Debian 12.5.0 ISO](https://cdimage.debian.org/cdimage/release/current/amd64/iso-dvd/)
  - มีทั้ง DVD, CD, netinst, live image

---

## ✅ Fedora Archive
- 🌐 https://archives.fedoraproject.org/pub/archive/fedora/
- 🌀 เวอร์ชันตั้งแต่ Fedora Core 1 ถึงปัจจุบัน
- มีทั้ง Workstation, Server, Spins

---

## ✅ CentOS Vault (เก็บของเก่า)
- 🌐 http://vault.centos.org/
- 🛠 เหมาะกับการหา CentOS 7, CentOS 6, CentOS 5
- มีทั้ง ISO และ repository RPM

---

## ✅ Rocky Linux
- 🌐 https://download.rockylinux.org/pub/rocky/
- 🔧 ใช้แทน CentOS ได้ในระดับองค์กร

---

## ✅ AlmaLinux
- 🌐 https://repo.almalinux.org/almalinux/
- ❤️ RHEL Clone ที่รองรับระยะยาว

---

## 📝 Tips & Tricks

- ตรวจสอบความถูกต้องของไฟล์ `.iso` ด้วยไฟล์ `SHA256SUMS` ที่อยู่ในโฟลเดอร์เดียวกัน
- ใช้คำสั่ง:
  ```bash
  sha256sum ubuntu-22.04.4-desktop-amd64.iso
