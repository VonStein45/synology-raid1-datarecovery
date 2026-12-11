Guide to rescue a crashed synology disk, setup as raid1

- install linux... in my case debian 13 trixie with kde (preferably use live installer "Calamares", it has non-free SW drivers built in)

- Update system
    - sudo apt update
    - sudo apt full-upgrade

- Make sure system doesnt sleep or lock when inactive, this can cause fail when copying data (done in KDE GUI in power settings)
  - On Debian 13 trixie KDE it should be done in 2 places: power settings and screensaver settings 

- Install tools
    - Option: rsnapshot for making incremental backups: sudo apt install rsnapshot
    - I use gparted: sudo apt install gparted
    - I also use Chrome, download .deb file from google and install: Just double click on file and enter root pw to install
    - Option: (Beyond Compare trial version, kør som sudo under file/folder-comparison)

- Install RAID stuff
    - sudo apt install -y mdadm
    - sudo apt install -y lvm2

- IMPORTANT: Switch Automount completely off in system using the Gemini AI "Nuclear Option", BEFORE installing any RAID1 disk (remember to reenable automount after salvaging RAID  disks)
- (reenable command after salvaging your data: sudo systemctl unmask udisks2)
   - sudo systemctl mask udisks2

- Install ONE RAID1 disk in PC, either via a USB dock or directly on a stationary PC mainboard (fastest)

- Use gparted to find find partitions on the disk, if only system disk sda and Synology RAID disk is in the system, Synology will be sdb.
  - use f.ex. lsblk to find syno disk
  - There will usually be 3 sdbX partitions
    - One for DSM system, usually sdb1 (good for nothing)
    - One for DSM swap, usually sdb2 (good for nothing)
    - The actual data partition with your DATA, usually sdb3, but in my case it was sdb5
    - lsblk -o NAME,SIZE,TYPE,FSTYPE  /* list partitions in linux */
    - blkid /* TYPE="linux_RAID_member */
    - The data partition can be shown as RAID1 member, or "unknown" if partition data has been damaged ("unknown" can lateron be saved with testdisk, so do NOT delete the data on the disk).

- If partitions look like garbage, maybe you are using an old USB dock/interface/PC mainboard, disks larger than 2.2TB require newer USB docks/SATA ports with 64bit block adressing.
- Recreate RAID1 array and mount
   - sudo mdadm --examine /dev/sdbX (sdb5)    /* check for raid info */
   - cat /proc/mdstat /*
   - sudo mdadm --assemble --run /dev/md0 /dev/sdbX (sdb5)
   - sudo vgscan
   - sudo vgchange -ay -P
   - sudo mkdir -p /mnt/syno
   - sudo mount -o ro,norecovery /dev/vg1000/lv /mnt/syno
   - TODO brug testdisk til at finde lost partition

- Unmount after copy
  - sudo umount /mnt/syno
  - sudo vgchange -an
  - sudo mdadm --stop /dev/md0  /* use lsblk if md0 is not found, might be f.ex. md127 */

- Install exfatprograms for copying to exfat formatted disks
    - sudo apt install exfatprogs

rsync copy til exfat disk (This command excludes synology crap and a folder called "Film")
  - chdir til /mnt/syno  /* (or whereever RAID1 volume has been mounted) */
  - sudo rsync -rtv --modify-window=1 --exclude 'Film' --exclude '@eaDir' . /media/sten/TimRIP_1 /* (src=. dest=exfat formatted disk) */ 
