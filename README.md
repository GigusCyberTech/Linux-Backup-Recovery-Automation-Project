# Linux Backup & Recovery Automation Project
COMP3066 – Unix System Administration | openSUSE Linux
<h2>Project Overview</h2>
This project demonstrates practical Linux system administration skills by implementing multiple backup and recovery methods in an openSUSE Linux environment. The work includes creating full and incremental backups, imaging drives, synchronizing user data, automating backup tasks with cron, and customizing the GRUB bootloader. Each task simulates real-world system maintenance and disaster recovery procedures.
<h2>Key Skills Demonstrated</h2>
• Linux CLI proficiency (openSUSE)
• File system management
• Full & incremental TAR backups
• Disk imaging using dd
• Data synchronization using rsync
• Backup automation with cron
• GRUB2 menu configuration
• Working as root, filesystem navigation
• Troubleshooting and recovery operations
<h2>Detailed Breakdown of Tasks</h2>

<h3>Task 1 - TAR Backups (Full & Incremental)</h3>

Part 1 - Full Backup & Restore:
- Created a compressed archive of htdocs using tar.
- Deleted and restored the directory to validate backup integrity.
<img width="900" height="223" alt="image" src="https://github.com/user-attachments/assets/6fe5cb0d-6ddd-40c9-a0a2-c78a44eb9b22"/>

Part 2 — Incremental Backup:
- Performed full and incremental TAR backups using snapshot files.
- Restored full and incremental archives to rebuild htdocs.
 <img width="900" height="239" alt="image" src="https://github.com/user-attachments/assets/07210caa-d4f2-4553-8b2d-99804711345a" />
<img width="900" height="212" alt="image" src="https://github.com/user-attachments/assets/1de25656-68d7-43eb-8b86-e4bc86f96978" />

 
<h3>Task 2 — Drive Imaging with dd</h3>
- Inspected system block devices using lsblk.
- Created a disk image using dd from the mounted ISO.
- Mounted the image with loopback and extracted PDF documentation.
 <img width="900" height="551" alt="image" src="https://github.com/user-attachments/assets/85e98ec3-0440-408d-8e62-32a7e6bc0b2c" />

<h3>Task 3 — rsync Backups</h3>
Local Backup:
- Synced /home/geeko to /tmp/rsync_test.
- Added new files and verified incremental sync behavior.

Remote Backup:
- Enabled SSH daemon and performed a remote rsync backup over localhost.
 <img width="900" height="423" alt="image" src="https://github.com/user-attachments/assets/b1d8acb6-f409-4421-a21e-a88402b12bc2" />
<img width="900" height="350" alt="image" src="https://github.com/user-attachments/assets/7aad7fdb-9997-4be1-8076-8aa39e203ed5" />

 
<h3>Task 4 — Automated Cron Backup</h3>

- Created backup script in /usr/local/bin.
- Scheduled automated execution with crontab.
- Verified backup job execution in /tmp/rsync_test.
 <img width="900" height="282" alt="image" src="https://github.com/user-attachments/assets/2d854a73-64d6-4495-9651-6df80203f49e" />

<h3>Task 5 — GRUB Bootloader Configuration</h3>

- Added a custom GRUB2 menu entry to boot into console mode (runlevel 3).
- Rebuilt GRUB configuration and tested boot.
- Confirmed system boots into console and GUI can be started with startx.
 <img width="900" height="395" alt="image" src="https://github.com/user-attachments/assets/2e9ccaef-28ae-4c4f-8688-ceb654187c88" />
<img width="900" height="257" alt="image" src="https://github.com/user-attachments/assets/7cb9f710-203e-4def-8eac-0c39ac271c87" />

 
<h2>Outcome</h2>
This project strengthened practical Linux system administration experience through real-world scenarios involving backup, recovery, automation, and GRUB configuration. It demonstrates readiness for system support and junior administration responsibilities.
