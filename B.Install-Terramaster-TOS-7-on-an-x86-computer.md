# A. Preparing for installation

Before installing TOS 7 on your DIY PC/NAS, please prepare the following items.

1. Your DIY computer needs to be connected to the internet (ideally, a static IP address should be configured on your home router), and your motherboard needs to support and have UEFI boot mode enabled. (Most new motherboards support UEFI boot.)
2. Please ensure your DIY PC can and has been connected to a SATA or NVMe interface hard drive (SATA compatibility is best). However, I had no problems installing it on an M.2 NVMe interface hard drive.
3. Bootable USB drive (8GB - 16GB recommended). In my own testing, 2GB worked fine.
4. Go to this website (https://forum.terra-master.com/en/viewtopic.php?t=6433&utm_source=chatgpt.com) Download the relevant TOS boot image（TOS Loader .img） to your computer. We will be using this image because we are installing TOS7.  [[USB Initboot Image(TOS 7 UEFI 230MB)](https://download2.terra-master.com/USB-initboot-V2037-230MB.img)] ⬇️ 
5. Then download the TOS 7 installation package from the official website.（.ins 檔）Officially called the TOS Installation Package (approximately 1GB). You can find it on the official website. https://support.terra-master.com/download Find the relevant file. Alternatively, click the following link to download it to your computer. [[TOS Installation Package v 7.0.1169](https://download3.terra-master.com/TOS%20packages/TOS%20installation%20packages/7.0/x.64/TOS_X642.0_7.0.1169_1669_2608181551.ins)] ⬇️ (V 7.0.1169)
6. Then download TerraMaster Bootloader (Version 7.0.036) [[TerraMaster Bootloader v7.0.036](https://download3.terra-master.com/TOS%20packages/Bootloader/x86_7.0/x86_bootloader_V7.0.036.img)] ⬇️。Please pay attention to the version. Since I installed TOS 7, this is the corresponding version. If you are installing TOS 6, please use version 6.0. Alternatively, you can download it during initialization.
7. Prepare an image writing tool such as Rufus, BalenaEtcher, or Win32DiskImager. These tools are readily available, so I won't provide download links.

> ⭐️Please note that the official boot image and installation files are used here, and no modifications to the files are required.
> 

If you want to know my hardware configuration, you can check it here. [Config1](https://github.com/TOSx86/Install-config-and-Recovery/blob/main/Hardware/Config1-hardware-report.txt)

# B. Start installation

Step 1: Launch BalenaEtcher or Rufus. Write the TOS boot image from point 4 above to your USB drive. Below is a step-by-step tutorial with pictures for BalenaEtcher.

First open BalenaEtcher, click "Burn from file", then select [USB-initboot-V2037-230MB..img] on your computer, then click "Open”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S1-134218.png)

Then select "Select Target Disk" and then select your USB drive.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S2-135114.png)

Then click "Select".

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S3-135539.png)

Then select "Burn Now”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S4.png)

Once completed, you can prepare for the formal installation.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S5-Fin.png)

Step 2: Insert the USB drive into the self-assembled computer.

Insert the burned USB flash drive into the USB port of the self-assembled computer. Then power on the computer and enter the BIOS, and disable Secure Boot (if enabled).

> 
> 
> 1. Press `Delete` during startup to enter the BIOS menu.
> 2. Go to `Security` -> `Secure Boot`.
> 3. Set `Secure Boot` to `Disable`.

Set the boot mode to UEFI Only and set the USB drive as the first boot device. If the USB drive was successfully created, you will see it under the Boot options.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/BIOS.png)

Save the BIOS settings and restart.

After booting the computer from the USB drive, it will automatically enter the TOS installation process. After a short wait, you will see the following screen.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/IMG_2.png)

Your IP address will be displayed here. Then, enter this IP address into a browser on another computer on the local network to configure it.

Alternatively, you can find your device on your [TNAS PC](https://help.terra-master.com/docs/TOS6/application/tnas-pc). Information about TNAS PC and downloads can be found here. TNAS PC。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/TNASt_29.png)

After entering the IP address, press "Enter" and you will see the following screen. The rest is a very simple GUI installation program.

Press "Start" and then begin the installation.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Instalt_30.png)

Then select “Custom Installation”.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Insta_31.png)

Then you can choose to download the bootloader from the internet or download the file to your computer. (That is, point 6 in Part A above. If you cannot download it, you can choose "Online download".)

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Instal_32.png)

After making your selections, click "Next". If you upload the file yourself, the file name will be as follows. Do not upload the wrong version.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Install_33.png)

After completion, you will see a screen prompting you to choose where to install the TOS system. Since I only installed one NVMe hard drive, there is only one option. It is recommended to install only the system hard drive during initialization; the other data drives can be added later.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Inst_34.png)

After making your selections, the following screen will appear, prompting you that you will be formatting the hard drive. Type FORMAT and then continue.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Insta_35.png)

Then, upload the TOS package (*.ins file).

Because this file is quite large (over 1 GB), it is recommended to download it before uploading.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/instat_36.png)

It doesn't matter if the version is different from mine, as long as it's TOS 7, it should be fine.You can find out which versions are successful [here](https://github.com/TOSx86/Install-config-and-Recovery/blob/main/Tested%20Version.md).

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/insta_37.png)

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/insta_38.png)

The system will automatically restart after installation. Please remove the USB drive at this time. The system will boot from your hard drive. Keep the USB drive safe; you may need it later.

After restarting, you will see the following screen.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn1.png)

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn2.png)

Enter your device name, administrator name, and password.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn3.png)

Then you need to enter your email address (you must enter an email address to skip the verification). You can change your email address later.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn4.png)

Then you're basically done. The system will suggest you create your first storage pool. Click "Cancel" here.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn5.png)

Then you will see a Security Advisor prompt window. Close it.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn6.png)

Installation complete! Now we open "Storage Manager".

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M1.png)

We create a volume on the system hard drive, and the corresponding storage pool will be created automatically. This is used to store general Docker files and configuration files.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M2.png)

Just click "OK" here.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M3.png)

We chose Single Disk. Since it's the system disk, we don't need TRAID. This also makes backups easier.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M4.png)

Enter a description and size.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M5.png)

Choose a file system.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M6.png)

Because it's a single disk, the job will complete quickly. Afterwards, you can try out the features of TOS7.

The power off button is in the upper left corner. (Initially, because I had never used TOS7 before, I kept looking for the power off button in the settings.😅）

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Shutdown_2.png)

The email account you entered during the installation can be set in "user settings" by right-clicking on the desktop. The language option can also be set here.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/sct_53.png)

# C. Backup system disk (optional)

Here's a brief overview of what a hard drive will look like after installing TOS7.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/SYs_2.png)

As shown in the image above, 0 should be the boot partition. 1 should be the system installation partition. 2 and 3 should be your storage space. I'm using a 256GB M.2 NVMe hard drive, which is more than enough. You can also successfully install using a smaller hard drive.

TOS7 is different from the OS that starts with "S". It doesn't install the system on every drive. Also, we're using a single disk here. So, to back up the system, you just need to remove the entire hard drive, find a hard drive of the same size, and clone it one-to-one.

You can use software to clone (such as MiniTool® Partition Wizard), or you can use a hard drive to copy files.

Because we are installing TOS7 on unofficial hardware, we cannot guarantee that a system upgrade might one day cause the system to fail to boot. Therefore, backing up your system is crucial, especially before any updates or major upgrades. Please back up your system drive beforehand. This way, if any unexpected events occur during the upgrade process (e.g., power outage), you will have the option to roll back.

I also tested the installation on an AMD CPU in the same way, and it booted up normally and could find the network card.

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/AMD%20CPU3.png)

I just haven't tested whether the hardware decoding works properly.

Those who are interested in trying it can follow the methods above to study it on their own.