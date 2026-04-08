SECTION 1: Installing Debian 13 with LVM and Disk Encryption
Made by Joselyn Laguna

**List of Screenshots**
**Installation and Configuration of Debian 13 with Encrypted Logical Volumes (LVM over LUKS)**
Figure 1: Debian 13 "Trixie" operating system download interface
Figure 2: Initial virtual machine setup interface in Oracle VM VirtualBox
Figure 3: Hardware and Virtual Storage Configuration in VirtualBox VM
Figure 4: Debian 13 Installer Boot Menu in VirtualBox
Figure 5: Assigning the hostname in the Debian 13 installer
Figure 6: Configuring the password for the superuser (root) account
Figure 7: Registering the user's full name in the Debian 13 installer
Figure 8: Defining the Username and Password for the Standard Account
Figure 9: Guided Selection of the Encrypted LVM Partitioning Method
Figure 10: Interface for creating the encryption passphrase for volume sda5
Figure 11: Detailed Scheme of Encrypted Partitions, Logical Volumes, and Containers
Figure 12: Software and Services Selection Interface in the Debian 13 Installer
Figure 13: Configuring and Selecting the Device for the GRUB Boot Loader
Figure 14: Debian 13 Installation Completion Confirmation
Figure 15: Console interface requesting the passphrase for disk sda5_crypt

**Execution of Diagnostic Commands: Analysis of Blocks, Volumes, and System Security**
Figure 16: Output of the lsblk command detailing the encrypted partition and logical volumes
Figure 17: Output of the pvs command detailing the physical volume on the mapped device
Figure 18: Output of the vgs command detailing the Volume Group status
Figure 19: Output of the lvs command detailing the created logical volumes
Figure 20: Output of the cryptsetup status command showing the syntax and usage requirements
Figure 21: Detailed output of the sda5_crypt volume status

**Research Questions**
1.	What is LUKS and what is its relationship to dm-crypt in the Linux kernel? Explain the role of the device mapper in the encryption process.
LUKS (Linux Unified Key Setup) is the disk encryption standard for Linux that defines a header format for encrypted data. Its main function is to facilitate password management and cross-distribution compatibility (Red Hat, s.f.c). dm-crypt, on the other hand, is the kernel subsystem responsible for the technical process; it is defined as a device-mapper target for transparent data encryption (Arch Linux, 2025a). The relationship is symbiotic: while LUKS manages the configuration and keys in the disk header, dm-crypt uses that information to encrypt and decrypt data sectors in real time (Arch Linux, 2026).
The Device Mapper acts as the essential framework and generic kernel infrastructure that allows one block device to be mapped to another, enabling the operating system to interact with the encrypted disk through a virtual node, usually in /dev/mapper/, completely transparently to the user. Its fundamental role is that of a translator that intercepts write requests to this virtual node, transforms them using the dm-crypt module—employing algorithms such as AES—and sends the encrypted stream to the physical disk. (Ubuntu, 2026).
2. What is the difference between full disk encryption (FDE) and filesystem-level encryption? List two advantages and two limitations of each.
The main difference lies in the level of implementation. According to Baxter (2022), in full disk encryption (FDE), all data on the hard drive, including the operating system, is encrypted, meaning that protection is applied uniformly at the block level. In contrast, file-based encryption (FBE) allows different files to be encrypted with different keys, offering granular control over which information to specifically protect.
Full Disk Encryption (FDE)
-	Advantage 1: Ensures the security of data on the device at rest, preventing the extraction of sensitive information without the correct key.
-	Advantage 2: Ensures that data cannot be extracted even if the drive is connected to another system, maintaining protection outside the original equipment.
-	Limitation 1: Once the device is unlocked, virtually anyone can access any data, reducing protection on active systems.
-	Limitation 2: Its configuration can take hours, and resource consumption can slow down device performance (Baxter, 2022).
File-Based Encryption (FBE)
-	Advantage 1: If a file's key is cracked, it cannot be used to access any other data, limiting the scope of a potential attack.
-	Advantage 2: It allows for secure file transfer, as it protects data during transmission by requiring the key even on other devices.
-	Limitation 1: Manual management is complex, as keeping track of multiple keys or passwords can be a tedious task for the user.
-	Limitation 2: Since third-party software is commonly used, there is a possibility of operating system compatibility issues (Baxter, 2022). 
3. What is LVM and what are its three layers of abstraction (PV, VG, LV)? What advantages does LVM offer over traditional partitioning in a server environment?
LVM establishes an abstraction layer over physical storage that allows the creation of extensible logical volumes across multiple disks and resizable without service interruption (Red Hat, s.f.d). This structure is organized into three levels: Physical Volumes (PV), which are the physical devices or partitions initialized for the system (Red Hat, s.f.d); Volume Groups (VG), which function as a central unit or "pool" that combines the capacity of several PVs into a single shared resource (IONOS, s.f.); and finally, Logical Volumes (LV), which act as the virtual partitions created from the VG for the operating system to mount its file systems (Arch Linux, 2025b).
LVM offers superior storage management compared to traditional partitioning by allowing volumes to be dynamically scaled up or down as needed without reformatting (IONOS, s.f.). This flexibility enables on-demand storage adjustments without service interruption (Arch Linux, 2025b). Furthermore, it facilitates the creation of snapshots for secure backups at a specific point in time (Red Hat, s.f.d), allows data migration between physical devices while the system is running (Arch Linux, 2025b), and supports data striping to improve performance when processing operations in parallel (Red Hat, s.f.d).
4. Explain what happens during the boot process of a system with LUKS+LVM: at what point is the decryption password requested and what role does GRUB play in this process?
The boot process in a system with LUKS+LVM begins when the device's firmware (BIOS/UEFI) hands control over to the GRUB boot manager (Sagir, 2023). In a fully encrypted configuration, GRUB assumes a leading role, as it must access a partition that it cannot read conventionally. Therefore, as Red Hat (s.f.e) explains, GRUB requests the passphrase to decrypt the partition, loads the kernel and the initramfs into memory. Once the kernel takes control, it uses the initramfs (temporary filesystem), where the scripts necessary to mount the root filesystem are executed (Sagir, 2023). At this point, the kernel uses the dm-crypt subsystem and the Device Mapper infrastructure to open the main LUKS container that houses the volume management structure. After the LUKS container is opened, the kernel identifies the LVM Volume Group (VG) residing within it and activates the necessary Logical Volumes (LVs). With the logical volumes now visible and accessible, the operating system mounts them and continues with the normal loading of services and the user interface (Red Hat, s.f.e).


