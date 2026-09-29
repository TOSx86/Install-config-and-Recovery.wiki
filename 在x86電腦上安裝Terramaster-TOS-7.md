# A. 準備安裝

在準備在你的DIY 電腦 ／NAS 上安裝 TOS 7之前，請準備好以下物品

1. 你的DIY 電腦，并確定能連線上互聯網 (最好在自家Router 上設定好固定IP address)，並且確定電腦的主板支援並啟用 UEFI 啟動模式。(一般新買的主機板都會支援 UEFI 啟動的。
2. 請確認你的DIY 電腦可以並已經連接 SATA 或 NVMe 介面硬碟（SATA 相容性最佳）。 不過我在 M.2  NVMe 介面硬碟上安裝也沒有問題。
3. 引導用的 USB drive [U 盤] （建議 8GB - 16GB）我自己實測2GB的也可以。
4. 到這個網址 (https://forum.terra-master.com/en/viewtopic.php?t=6433&utm_source=chatgpt.com) 下載 相關的 TOS 引導鏡像（TOS Loader .img） 到你電腦上。因為我們這次的安裝 TOS7 ，所以會使用這個  [[USB Initboot Image(TOS 7 UEFI 230MB)](https://download2.terra-master.com/USB-initboot-V2037-230MB.img)] ⬇️ 
5. 再到官網上下載 TOS 7 安裝包（.ins 檔）官方稱為 TOS Installation Package (大約1GB左右)。你可以到官網 https://support.terra-master.com/download 找到相關文件。又或者直接點以下連結下載到你的電腦 [[TOS Installation Package v 7.0.1169](https://download3.terra-master.com/TOS%20packages/TOS%20installation%20packages/7.0/x.64/TOS_X642.0_7.0.1169_1669_2608181551.ins)] ⬇️ (V 7.0.1169)
6. 再下載 TerraMaster Bootloader (Version 7.0.036) [[TerraMaster Bootloader v7.0.036](https://download3.terra-master.com/TOS%20packages/Bootloader/x86_7.0/x86_bootloader_V7.0.036.img)] ⬇️。這個請留意版本。因為我安裝的是 TOS7 所以是相應的版本。如果你是安裝TOS 6 的話請用 6.0的版本。又或可以在初始化時下載。
7. 準備鏡像寫入工具：如 Rufus、BalenaEtcher 或 Win32DiskImager。  這些工具很易找到，我就不提供下載連接了。

> ⭐️請注意，這裡用的都是官方的引導鏡像和安裝檔，並不需要對檔案作任何修改。
>
 

# B. 開始安裝

Step 1 : 開啟 BalenaEtcher 或 Rufus。把上面第4點的 TOS 引導鏡像 寫入你的U 盤。以下為BalenaEtcher 圖文教程。

先打開 BalenaEtcher ，點選 “從檔案燒錄”，然後再選擇 你電腦上的 [USB-initboot-V2037-230MB..img]，然後點選 “開啟”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S1-134218.png)

然後點選 “選擇目標磁碟” ，然後選擇你的 USB drive

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S2-135114.png)

然後點選 “選取”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S3-135539.png)

然後點選 “現在燒錄”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S4.png)

完成後就可以準備正式安裝了。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/S5-Fin.png)

Step 2 : 把上面的U盤 插入自組電腦

把燒錄好的 U盤 插入自組電腦的 USB 埠。並開機進入 BIOS，關閉 Secure Boot（安全啟動）如有。

> 
> 
> 1. 開機按 `Delete` 進入 BIOS 選單。
> 2. 進入 `Security` -> `Secure Boot`
> 3. 把 `Secure Boot` 設定為 `Disable`

將開機模式設為 UEFI Only，並將 U 盤設為第一啟動順序。在這裡如果U盤 成功制作的話會在 Boot 的選項下看到它。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/BIOS.png)

儲存好 BIOS 設定後重新啟動。

從U盤啟動電腦後會自動進入TOS安裝。稍等一吓後你會看到以下畫面。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/IMG_2.png)

這裡會顯示你的 IP  位址。然後在局域網 的另一台電腦的瀏覽器輸入上面的 IP位址進行設定。

又或者你可以從 [TNAS PC](https://help.terra-master.com/docs/TOS6/application/tnas-pc) 上找到你的裝置。有關於 TNAS PC 及下載可以到這裡查看 TNAS PC。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/TNASt_29.png)

輸入IP 位址後按 “Enter” 然後你就會看到以下畫面。之後都是很簡單的 GUI 安裝程序。 

按 “Start” 然後開始安裝。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Instalt_30.png)

然後選擇 “Custom Installation”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Insta_31.png)

然後你可以選擇從綱上下載 Bootloader 還是上慱電腦上的檔案。(即是上面 Part A 的第 6. ，如果沒有下載到的話可以選擇 “Online download”。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Instal_32.png)

選擇好之後按 “Next”，自己上傳的話檔案名會如下，不要上傳錯誤的版本。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Install_33.png)

完成後你會看到下面畫面提示你把 TOS 系統安裝在哪裡，因為我只安裝了一個 NVME 硬碟，所以只有一個選項。建議在初始化時只安裝系統硬碟，其餘的數據盤可以之後再加入。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Inst_34.png)

選好後會出現以下畫面，提示你會格式化該硬碟。輸入 FORMAT 然後繼續。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Insta_35.png)

然後就是上載 TOS package (*.ins 檔)。

因為這個檔案比較大 (超過1 GB) ，所以建議下載好之後再上傳。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/instat_36.png)

版本跟我不一樣的也沒關係，只要是 TOS 7 的就應該沒問題的。
那些版本能成功可以查看[這裡](https://github.com/TOSx86/Install-config-and-Recovery/blob/main/Tested%20Version.md)

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/insta_37.png)

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/insta_38.png)

安裝完成後會自動重啟，此時請拔除U盤。系統會由你的硬碟啟動。保留好那個U盤，日後可能有用。

重啟後你會見到以下畫面。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn1.png)

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn2.png)

輸入你的裝置名稱，管理員名稱及密碼。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn3.png)

然後就是輸入電郵 (必須要輸入電郵才可以跳過驗證的)。電郵日後可以修改的。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn4.png)

然後基本上完成了，系統會建議你建立第一個儲存池 (Storage pool)。這裡先按取消。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn5.png)

然後你會見到 Security Advisor 提示窗口。關閉它。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/FIn6.png)

安裝完成!之後我們打開 “Storage Manager”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M1.png)

我們建立一個卷 (Volume)在系統硬碟中，相關的Storage Pool 會自動建立。這個用來儲存一般docker 檔案及設定檔。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M2.png)

這裡按確認就好了。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M3.png)

我們選擇 Single Disk。因為是系統盤，不需要用TRAID。這樣備份起來也方便。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M4.png)

輸入描述和大小。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M5.png)

選擇好檔案系統。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/M6.png)

因為是Single disk。作業很快完成的。之後你就可以試試TOS7 的功能。

關機選項在左上角。（起初因為未用過TOS7 ，老是在設置裡找關機選項。😅）

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/Shutdown_2.png)

之前安裝時所輸入的電郵帳號可以在桌面按滑鼠右鍵的 “user setting” 中設定，語言選項也可以在這裡設定。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/sct_53.png)

# C. 備份系統盤 (可選項)

這裡簡單介紹一吓，安裝完TOS7 的硬碟會是怎樣的。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/SYs_2.png)

如上圖所示，0 應該是啟動區。1 應該是系統安裝區。2和3就應該是你的儲存空間。我這裡用的是256G 的M.2 Nvme 硬碟。其實是足夠有餘的。如果想用再小一點的硬碟也可以成功安裝的。

TOS7 和S 字 頭的那個OS 不一樣。不會每個盤都安裝系統。而且我們這裡用的是 Single disk。所以備份系統的話，只要把整個硬碟拆下來，找個同樣大小的硬碟，一對一的克隆來備份就可以了。

可以用軟件來克隆（例如 MiniTool® Partition Wizard），又或者是硬盤對拷機都可以。

因為我們是在非官方硬件上安裝 TOS7，無法保證哪一天某個系統升級會導致系統沒法正常啟動，所以備份系統是很重要的，尤其是打算**更新或重大升級之前，請務必備份系統盤**。這樣如果升級過程中出現什麼意外(例如 : 斷電) 你亦有可以 回滾的選項。

另外我亦以同樣方式測試過在 AMD CPU 上的機安裝，也都能正常開機和找到網路卡。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/screenshots/AMD%20CPU3.png)

只是沒有測試過硬體解碼是否能正常運作。

有興趣想嘗試的可以跟着以上方法自行研究。