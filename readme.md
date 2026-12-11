# Synology RAID 1 Data Recovery Guide (Debian)

Guide to rescuing data from a crashed Synology NAS disk (configured as RAID 1) using a Linux PC. In this case, **Debian 13 (Trixie) with KDE** was used.

> **Tip:** Preferably use the live installer **"Calamares"**, as it has non-free firmware drivers built in.

---

## 1. Prepare the Linux System

Update the system packages:
```bash
sudo apt update
sudo apt full-upgrade
```

### Prevent Sleep and Screen Locking
Make sure the system does **not** sleep or lock when inactive, as this can interrupt and fail large data transfers. 
* On **Debian 13 (Trixie) KDE**, disable this in **two places** in the GUI: **Power Settings** and **Screen Locking / Screensaver Settings**.

---

## 2. Install Required Tools

Install the RAID and LVM utilities needed to read the Synology volume:
```bash
sudo apt install -y mdadm lvm2
```

### Optional Helpful Tools
* **GParted** (for inspecting disks and partitions):
  ```bash
  sudo apt install -y gparted
  ```
* **rsnapshot** (for incremental backups):
  ```bash
  sudo apt install -y rsnapshot
  ```
* **exfatprogs** (required if copying data to an exFAT-formatted external drive):
  ```bash
  sudo apt install -y exfatprogs
  ```
* **Google Chrome:** Download the `.deb` package from Google, double-click the file, and enter your root password to install.
* **Beyond Compare (Trial):** Run with `sudo` if you need to perform file/folder comparisons with root permissions.

---

## 3. Disable Automount ("Nuclear Option")

> **IMPORTANT:** Completely disable automount **before** connecting any RAID 1 disk to prevent the system from writing to or interfering with the damaged array.

```bash
sudo systemctl mask udisks2
```
*(Remember to re-enable automount after salvaging your data using `sudo systemctl unmask udisks2`)*

---

## 4. Connect and Identify the Synology Disk

1. Connect **ONE** Synology RAID 1 disk to the PC—either via a USB dock or directly to a desktop motherboard SATA port (fastest).
   > **Hardware Caveat:** If partitions look like garbage, you may be using an older USB dock, interface, or motherboard. Disks larger than **2.2 TB** require newer USB docks/SATA controllers with **64-bit block addressing**.
2. Use `gparted` or `lsblk` to identify the disk. If your OS drive is `sda`, the Synology disk will typically be `sdb`.

List partitions and filesystem types:
```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE
sudo blkid
```

### Typical Synology Partition Layout
There will usually be 3 partitions on `sdbX`:
* **`sdb1`:** DSM system partition (ignore)
* **`sdb2`:** DSM swap partition (ignore)
* **`sdb3` (or `sdb5`):** The actual **data partition** (in my case, it was `sdb5`)

Look for `TYPE="linux_raid_member"` in the `blkid` output. If the partition shows as `unknown`, the partition table may be damaged—**do not format or delete anything** (this can often be recovered later using `testdisk`).

---

## 5. Assemble RAID 1 and Mount the Volume

Replace `sdb5` below with your actual data partition (`sdb3`, `sdb5`, etc.):

1. **Examine the RAID metadata:**
   ```bash
   sudo mdadm --examine /dev/sdb5
   cat /proc/mdstat
   ```

2. **Assemble the RAID 1 array:**
   ```bash
   sudo mdadm --assemble --run /dev/md0 /dev/sdb5
   ```

3. **Scan and activate the LVM volume group:**
   ```bash
   sudo vgscan
   sudo vgchange -ay -P
   ```

4. **Mount the filesystem as Read-Only (`ro`):**
   ```bash
   sudo mkdir -p /mnt/syno
   sudo mount -o ro,norecovery /dev/vg1000/lv /mnt/syno
   ```

*(Note: If the partition is completely missing, use `testdisk` to scan for and recover the lost partition before assembling).*

---

## 6. Copy Data to an External Drive (exFAT)

Navigate to the mounted Synology volume:
```bash
cd /mnt/syno
```

Use `rsync` to copy the files to your destination drive (adjust the destination path `/media/sten/TimRIP_1` to match your target drive). The example below skips Synology thumbnail metadata (`@eaDir`) and a specific folder (`Film`):

```bash
sudo rsync -rtv --modify-window=1 --exclude 'Film' --exclude '@eaDir' . /media/sten/TimRIP_1
```
* `--modify-window=1` is recommended when copying to **exFAT** filesystems to handle timestamp precision differences.

---

## 7. Clean Up and Unmount

Once the data transfer is complete, safely unmount the volume and stop the RAID array:

```bash
sudo umount /mnt/syno
sudo vgchange -an
sudo mdadm --stop /dev/md0
```
*(Note: If `md0` is not found, check `lsblk`—the array might have been assigned another name like `md127`).*

Finally, re-enable automount on your system:
```bash
sudo systemctl unmask udisks2
```
