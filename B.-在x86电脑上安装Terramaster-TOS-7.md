# 在x86电脑上安装Terramaster TOS 7

# A. 准备安装

在准备在你的DIY 电脑 ／NAS 上安装 TOS 7之前，请准备好以下物品

1. 你的DIY 电脑，并确定能连线上互联网 (最好在自家Router 上设定好固定IP address)，并且确定电脑的主板支援并启用 UEFI 启动模式。(一般新买的主机板都会支援 UEFI 启动的。
2. 请确认你的DIY 电脑可以并已经连接 SATA 或 NVMe 介面硬碟（SATA 相容性最佳）。 不过我在 M.2  NVMe 介面硬碟上安装也没有问题。
3. 引导用的 USB drive [U 盘] （建议 8GB - 16GB）我自己实测2GB的也可以。
4. 到这个网址 ([https://forum.terra-master.com/en/viewtopic.php?t=6433&utm_source=chatgpt.com](https://forum.terra-master.com/en/viewtopic.php?t=6433&utm_source=chatgpt.com)) 下载 相关的 TOS 引导镜像（TOS Loader .img） 到你电脑上。因为我们这次的安装 TOS7 ，所以会使用这个  [[USB Initboot Image(TOS 7 UEFI 230MB)](https://download2.terra-master.com/USB-initboot-V2037-230MB.img)] ⬇️ 
5. 再到官网上下载 TOS 7 安装包（.ins 档）官方称为 TOS Installation Package (大约1GB左右)。你可以到官网 [https://support.terra-master.com/download](https://support.terra-master.com/download) 找到相关文件。又或者直接点以下连结下载到你的电脑 [[TOS Installation Package v 7.0.1169](https://download3.terra-master.com/TOS%20packages/TOS%20installation%20packages/7.0/x.64/TOS_X642.0_7.0.1169_1669_2608181551.ins)] ⬇️ (V 7.0.1169)
6. 再下载 TerraMaster Bootloader (Version 7.0.036) [[TerraMaster Bootloader v7.0.036](https://download3.terra-master.com/TOS%20packages/Bootloader/x86_7.0/x86_bootloader_V7.0.036.img)] ⬇️。这个请留意版本。因为我安装的是 TOS7 所以是相应的版本。如果你是安装TOS 6 的话请用 6.0的版本。又或可以在初始化时下载。
7. 准备镜像写入工具：如 Rufus、BalenaEtcher 或 Win32DiskImager。  这些工具很易找到，我就不提供下载连接了。

> ⭐️请注意，这里用的都是官方的引导镜像和安装档，并不需要对档案作任何修改。
> 

如果你想知道我的硬件配置，可以到这里查看。[Config1](https://github.com/TOSx86/Install-config-and-Recovery/blob/main/Hardware/Config1-hardware-report.txt)

# B. 开始安装

Step 1 : 开启 BalenaEtcher 或 Rufus。把上面第4点的 TOS 引导镜像 写入你的U 盘。以下为BalenaEtcher 图文教程。

先打开 BalenaEtcher ，点选 “从档案烧录”，然后再选择 你电脑上的 [USB-initboot-V2037-230MB..img]，然后点选 “开启”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S1-134218.png)

然后点选 “选择目标磁碟” ，然后选择你的 USB drive

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S2-135114.png)

然后点选 “选取”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S3-135539.png)

然后点选 “现在烧录”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S4.png)

完成后就可以准备正式安装了。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S5-Fin.png)

Step 2 : 把上面的U盘 插入自组电脑

把烧录好的 U盘 插入自组电脑的 USB 埠。并开机进入 BIOS，关闭 Secure Boot（安全启动）如有。

> 
> 
> 1. 开机按 `Delete` 进入 BIOS 选单。
> 2. 进入 `Security` -> `Secure Boot`
> 3. 把 `Secure Boot` 设定为 `Disable`

将开机模式设为 UEFI Only，并将 U 盘设为第一启动顺序。在这里如果U盘 成功制作的话会在 Boot 的选项下看到它。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/BIOS.png)

储存好 BIOS 设定后重新启动。

从U盘启动电脑后会自动进入TOS安装。稍等一吓后你会看到以下画面。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/IMG_2.png)

这里会显示你的 IP  位址。然后在局域网 的另一台电脑的浏览器输入上面的 IP位址进行设定。

又或者你可以从 TNAS PC 上找到你的装置。有关于 TNAS PC 及下载可以到这里查看 [TNAS PC](https://help.terra-master.com/docs/TOS6/application/tnas-pc)。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/TNASt_29.png)

输入IP 位址后按 “Enter” 然后你就会看到以下画面。之后都是很简单的 GUI 安装程序。 

按 “Start” 然后开始安装。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Instalt_30.png)

然后选择 “Custom Installation”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Insta_31.png)

然后你可以选择从纲上下载 Bootloader 还是上慱电脑上的档案。(即是上面 Part A 的第 6. ，如果没有下载到的话可以选择 “Online download”。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Instal_32.png)

选择好之后按 “Next”，自己上传的话档案名会如下，不要上传错误的版本。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Install_33.png)

完成后你会看到下面画面提示你把 TOS 系统安装在哪里，因为我只安装了一个 NVME 硬碟，所以只有一个选项。建议在初始化时只安装系统硬碟，其余的数据盘可以之后再加入。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Inst_34.png)

选好后会出现以下画面，提示你会格式化该硬碟。输入 FORMAT 然后继续。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Insta_35.png)

然后就是上载 TOS package (*.ins 档)。

因为这个档案比较大 (超过1 GB) ，所以建议下载好之后再上传。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/instat_36.png)

版本跟我不一样的也没关系，只要是 TOS 7 的就应该没问题的。那些版本能成功可以查看[这里](https://github.com/TOSx86/Install-config-and-Recovery/blob/main/Tested%20Version.md) 

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/insta_37.png)

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/insta_38.png)

安装完成后会自动重启，此时请拔除U盘。系统会由你的硬碟启动。保留好那个U盘，日后可能有用。

重启后你会见到以下画面。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn1.png)

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn2.png)

输入你的装置名称，管理员名称及密码。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn3.png)

然后就是输入电邮 (必须要输入电邮才可以跳过验证的)。电邮日后可以修改的。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn4.png)

然后基本上完成了，系统会建议你建立第一个储存池 (Storage pool)。这里先按取消。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn5.png)

然后你会见到 Security Advisor 提示窗口。关闭它。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn6.png)

安装完成!之后我们打开 “Storage Manager”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M1.png)

我们建立一个卷 (Volume)在系统硬碟中，相关的Storage Pool 会自动建立。这个用来储存一般docker 档案及设定档。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M2.png)

这里按确认就好了。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M3.png)

我们选择 Single Disk。因为是系统盘，不需要用TRAID。这样备份起来也方便。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M4.png)

输入描述和大小。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M5.png)

选择好档案系统。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M6.png)

因为是Single disk。作业很快完成的。之后你就可以试试TOS7 的功能。

关机选项在左上角。（起初因为未用过TOS7 ，老是在设置里找关机选项。ߘ导銊![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Shutdown_2.png)

之前安装时所输入的电邮帐号可以在桌面按滑鼠右键的 “user setting” 中设定，语言选项也可以在这里设定。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/sct_53.png)

# C. 备份系统盘 (可选项)

这里简单介绍一吓，安装完TOS7 的硬碟会是怎样的。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/SYs_2.png)

如上图所示，0 应该是启动区。1 应该是系统安装区。2和3就应该是你的储存空间。我这里用的是256G 的M.2 Nvme 硬碟。其实是足够有余的。如果想用再小一点的硬碟也可以成功安装的。

TOS7 和S 字 头的那个OS 不一样。不会每个盘都安装系统。而且我们这里用的是 Single disk。所以备份系统的话，只要把整个硬碟拆下来，找个同样大小的硬碟，一对一的克隆来备份就可以了。

可以用软件来克隆（例如 MiniToolR Partition Wizard），又或者是硬盘对拷机都可以。

因为我们是在非官方硬件上安装 TOS7，无法保证哪一天某个系统升级会导致系统没法正常启动，所以备份系统是很重要的，尤其是打算**更新或重大升级之前，请务必备份系统盘**。这样如果升级过程中出现什么意外(例如 : 断电) 你亦有可以 回滚的选项。

另外我亦以同样方式测试过在 AMD CPU 上的机安装，也都能正常开机和找到网路卡。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/AMD%20CPU3.png)

只是没有测试过硬体解码是否能正常运作。

有兴趣想尝试的可以跟着以上方法自行研究。