<html>
<body>
<!--StartFragment--><h1>A. 前言</h1>
<p>相信一般人買NAS 都有一個原因就是覺得雲端儲存太貴，又或者不希望重要資料交給他人託管。想取回資料的主導權。然而 Terramaster 的 TOS7 並沒有類似 synology drive 的應用程式，可以讓用戶快速建立私有雲的替代方案。不過沒關係，你可以在 Terramaster 的 NAS 上快速部處你的 Cloudreve，從而實現你自己管理的雲盤。</p>
<p><strong>Cloudreve</strong> 是一款開源、架構輕量的自建私有雲盤（網盤）系統。簡單來說就是部處在你的個人NAS上的 Dropbox 或 ICloud。它採用 Go 語言開發後端，前端基於 React 打造，具備極佳的效能與響應速度，適合個人、團隊或企業搭建專屬的檔案管理與分發平台。<br>
整合 Aria2，可直接在網頁端提交磁力連結（Magnet）或 HTTP/FTP 任務，實現伺服器端離線下載。亦支援線上預覽與編輯等功能。</p>
<h1>B. 在開始前 先安裝 <strong>Portainer</strong></h1>
<p><strong>Portainer</strong> 是一款輕量級且功能強大的容器管理圖形化介面（GUI）工具。它讓你能在 Synology、Unraid、飛牛系統或自建 Linux 伺服器上記錄與管理各類 Docker 自建服務（如 Cloudreve、Jellyfin、Home Assistant）。它將複雜的容器指令（如 Docker CLI 或 Kubernetes 命令行）轉化為直覺的網頁操作面板，讓使用者能夠輕鬆管理容器、鏡像、網路與數據卷。</p>
<p>所以如果你在網上搜到的docker 部處教程其實都可以用 <strong>Portainer</strong> 來實現的。</p>
<p><strong>Portainer</strong> 在 TOS7 上的安裝也非常簡單。</p>
<h2>Step 1: 先安裝 Docker Engine 和 Container Manager</h2>
<p>先到應用中心安裝 Docker Engine 和 Container Manager。在推薦一欄很容易找到。安裝也很簡單，只要點安裝就完成了。這裡就不詳述了。如果你在點選安裝後很久都沒法完成，就請關閉瀏覽器然後重新進入，應該就沒問題的了。</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_1.png" alt=""></p>
<h2>Step 2: 安裝<strong>Portainer</strong></h2>
<p>然後再搜尋 “<strong>Portainer”，再點選 “安裝”</strong></p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_2.png" alt=""></p>
<p>安裝完成後點選”打開”，你的初次登入使用名及密碼會在這個地方顥示。</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_3a.png" alt=""></p>
<p>然後輸入你的用戶名及密碼。</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_4.png" alt=""></p>
<p>成功登入後會提示你更改密碼，成功更改後會登出，然後請再用新密碼登入。</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_5.png" alt=""></p>
<p>登入後你會見到類似的以下畫面。安裝完成了。</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_6.png" alt=""></p>
<h2>Step 3: 設定<strong>Portainer</strong></h2>
<p>點選 edit 圖示。</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_7.png" alt=""></p>
<p><strong>在下面埴入你的 NAS IP 例如  192.168.1.101 之後按 “Update environment”</strong></p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_8a.png" alt=""></p>
<h3>然後添加 Registries (可略過)</h3>
<p>點選左邊的 Registries</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_9a.png" alt=""></p>
<p>然後點選 “+Add registry”</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_10a.png" alt=""></p>
<p>點選 “Custom registry”</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_11a.png" alt=""></p>
<p>然後填入以下資料</p>

Name | Registry URL
-- | --
Github | ghcr.io


<p>因為之後申請 SSL 憑證時需要用到的，否則會發生錯誤。</p>
<h2>Step 3 : 設定Nginx Proxy Manager(NPM)</h2>
<p>完成後在瀏覽器輸入  你的NAS IP :8181 (例如 192.168.1.101:8181) 就可以看到以下登入畫面</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_67.png" alt=""></p>
<p>請輸入你的名稱 ，有效的電郵地址 (這個稍後用作申請 SSL 憑證用的) ，以及你的密碼。請選擇一個強一點的密碼。</p>
<p>完成後進入管理介面，點選 Proxy Hosts。</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_68.png" alt=""></p>
<p>然後是 Add Proxy Host</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_69.png" alt=""></p>
<p>這裡如果你有建立docker network 可以填入 Cloudreve，否則請填入 你的 NAS IP。 Domain Name 填入你的域名，然後再選取SSL頁面。</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_722.png" alt=""></p>
<p>最後就是用你的域名申請一個 SSL 憑證，選擇 “Request a new certificate” 。如果你有憑證的話也可以滙入你的憑證。然後點選 “Save”，稍等一吓你就可以取得 SSL 憑證的了。</p>
<p><img src="https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_73.png" alt=""></p>
<p>成功後試試用 https 你的 Cloudreve ，並且修改你的 Cloudreve Primary URL  為 https 就大功告成了。</p>
<p>然後你可以邀請你的家人或工作伙伴試用你的 Cloudreve。</p>
<p>以後都不用交錢給網盤了，錢都交給你就好了。😁</p>
<p>&lt;完&gt;</p>
<!-- notionvc: d467e335-baf1-4a3e-a688-88f77ea804d8 --><!--EndFragment-->
</body>
</html># A. 前言

相信一般人買NAS 都有一個原因就是覺得雲端儲存太貴，又或者不希望重要資料交給他人託管。想取回資料的主導權。然而 Terramaster 的 TOS7 並沒有類似 synology drive 的應用程式，可以讓用戶快速建立私有雲的替代方案。不過沒關係，你可以在 Terramaster 的 NAS 上快速部處你的 Cloudreve，從而實現你自己管理的雲盤。

**Cloudreve** 是一款開源、架構輕量的自建私有雲盤（網盤）系統。簡單來說就是部處在你的個人NAS上的 Dropbox 或 ICloud。它採用 Go 語言開發後端，前端基於 React 打造，具備極佳的效能與響應速度，適合個人、團隊或企業搭建專屬的檔案管理與分發平台。
整合 Aria2，可直接在網頁端提交磁力連結（Magnet）或 HTTP/FTP 任務，實現伺服器端離線下載。亦支援線上預覽與編輯等功能。

# B. 在開始前 先安裝 **Portainer**

**Portainer** 是一款輕量級且功能強大的容器管理圖形化介面（GUI）工具。它讓你能在 Synology、Unraid、飛牛系統或自建 Linux 伺服器上記錄與管理各類 Docker 自建服務（如 Cloudreve、Jellyfin、Home Assistant）。它將複雜的容器指令（如 Docker CLI 或 Kubernetes 命令行）轉化為直覺的網頁操作面板，讓使用者能夠輕鬆管理容器、鏡像、網路與數據卷。

所以如果你在網上搜到的docker 部處教程其實都可以用 **Portainer** 來實現的。

**Portainer** 在 TOS7 上的安裝也非常簡單。

## Step 1: 先安裝 Docker Engine 和 Container Manager

先到應用中心安裝 Docker Engine 和 Container Manager。在推薦一欄很容易找到。安裝也很簡單，只要點安裝就完成了。這裡就不詳述了。如果你在點選安裝後很久都沒法完成，就請關閉瀏覽器然後重新進入，應該就沒問題的了。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_1.png)

## Step 2: 安裝**Portainer**

然後再搜尋 “**Portainer”，再點選 “安裝”**

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_2.png)

安裝完成後點選”打開”，你的初次登入使用名及密碼會在這個地方顥示。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_3a.png)

然後輸入你的用戶名及密碼。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_4.png)

成功登入後會提示你更改密碼，成功更改後會登出，然後請再用新密碼登入。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_5.png)

登入後你會見到類似的以下畫面。安裝完成了。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_6.png)

## Step 3: 設定**Portainer**

點選 edit 圖示。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_7.png)

**在下面埴入你的 NAS IP 例如  192.168.1.101 之後按 “Update environment”**

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_8a.png)

### 然後添加 Registries (可略過)

點選左邊的 Registries

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_9a.png)

然後點選 “+Add registry”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_10a.png)

點選 “Custom registry”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_11a.png)

然後填入以下資料

| Name | Registry URL |
| --- | --- |
| **Github** | **[ghcr.io](http://ghcr.io/)** |

如圖所示，然後按 “Add registry”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_12a.png)

完成後如下

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_13.png)

然後再添加以下兩個

| Name | Registry URL |
| --- | --- |
| **CODEBERG** | **[codeberg.org](http://codeberg.org/)** |
| **[Quay.io](http://quay.io/)** | **[quay.io](http://quay.io/)** |

完成後如下圖所示。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_14.png)

設定完成。

# C. 準備部處 Cloudreve

## Step 1 : 建立相關資料夾

先到文件管理 【/Volume1/DockerAppData】 建立資料夾

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/01a.png)

建立一個 『CloudreveDocker 』的資料夾 ，然後再建立二個子資料夾，分別是『redis』、『db』、『data』。如圖所示。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/05.png)

因為我們的設定 Volume 1 (系統盤) 只用來存放設定。還要另建一個資料夾用來存放 Cloudreve 存放的資料。最好設定在另一個具有容錯能力並且較大的 Volume。

所以另外在 Volume2 上建立用來存放資料的 『CloudreveData』資料夾。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/02b.png)

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/03.png)

完成後請用Notepad 記下三個資料夾的路徑，之後會有用的。

只要在資料夾按右鍵，再選屬性就能複制路徑。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/06.png)

按下複制圖示就可以了。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/07a.png)

資料夾路徑如下，假如你在不同地方建立相關資料夾請注意路徑及大小寫。

|  | 資料夾 |  |
| --- | --- | --- |
| 1️⃣ | redis | /Volume1/DockerAppData/CloudreveDocker/redis |
| 2️⃣ | db | /Volume1/DockerAppData/CloudreveDocker/db |
| 3️⃣ | CloudreveData | /Volume2/CloudreveData |

## Step 2: 用 **Portainer** 部處 Cloudreve

登入**Portainer ，點選 Local 方塊**

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/P01a.png)

**點選 “Stacks” 然後選擇 “+ Add stack”**

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/P02a.png)

輸入名稱 **cloudreve**

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/P03.png)

**然後把以下的代碼貼上到 Web editor 。**

```jsx
services:
  cloudreve:
    image: cloudreve/cloudreve:latest
    container_name: Cloudreve
    healthcheck:
      test: ["CMD-SHELL", "nc -z 127.0.0.1 5212 || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 90s
    ports:
      - 5215:5212
    environment:
      CR_CONF_Database.Type: postgres
      CR_CONF_Database.Host: cloudreve-db
      CR_CONF_Database.User: cloudreve
      POSTGRES_HOST_AUTH_METHOD: trust
      CR_CONF_Database.Name: cloudreve
      CR_CONF_Database.Port: 5432
      CR_CONF_Redis.Server: redis:6379
    volumes:
      - /Volume2/CloudreveData:/cloudreve/data:rw
    depends_on:
      - db
      - redis
    restart: unless-stopped

  db:
    image: postgres:17
    container_name: Cloudreve-DB
    hostname: cloudreve-db
    security_opt:
      - no-new-privileges:true
    healthcheck:
      test: ["CMD", "pg_isready", "-q", "-d", "cloudreve", "-U", "cloudreve"]
      timeout: 45s
      interval: 10s
      retries: 10
    volumes:
      - /Volume1/DockerAppData/CloudreveDocker/db:/var/lib/postgresql/data:rw
    environment:
      POSTGRES_DB: cloudreve
      POSTGRES_USER: cloudreve
      POSTGRES_HOST_AUTH_METHOD: trust
    restart: unless-stopped

  redis:
    image: redis
    hostname: cloudreve-redis
    container_name: Cloudreve-REDIS
    user: 0:0
    healthcheck:
      test: ["CMD-SHELL", "redis-cli ping || exit 1"]
    volumes:
      - /Volume1/DockerAppData/CloudreveDocker/redis:/data:rw
    environment:
      TZ: Europe/London
    restart: unless-stopped
```

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/P04.png)

這裡要簡單介紹一吓。

如果你的資料夾路徑跟我不一樣請自行替換相關代碼。

**user 這行要埴入你的 UID 和 GID 值。你可以在最頂的工具欄 “Terminal” 終端 中輸入 `id` 就可以知道你的UID  和 GID。**

這行

> ports:
      - 5215:5212
> 

我因為有另一台機在運行**Cloudreve 所以改了 5215。 如果你喜歡預設值何以改回**   `- 5212:5212`

Time zone (TZ) 因為我在不同時區所以設定為Europe。國內請用 `Asia/Shanghai`

其他時區請到下面列表查看

[時區列表](https://docs.sentinel.thalesgroup.com/softwareandservices/ems/EMSdocs/WSG/Content/TimeZone.htm)

然後點選 “**Deploy the stack”**

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/P05a.png)

如果一切順利的話你會見到以下畫面

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/PFINa.png)

成功後稍等一吓。然後在瀏覽器輸入

<aside>
🔗

> http://192.168.1.101:5215/
> 
</aside>

然後就會看到登錄頁面。選擇 “Sign up”。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/l1.png)

然後輸入電郵及密碼。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/L2.png)

成功登入後的介面大概是這樣的。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/L3.png)

初步安裝完成了。

不過現在你的Cloudreve 只能在局域網內存取，要設定好DDNS才算是正式完成。

## Step 3 : 申請 DDNS (dynv6)

當然，你如果你有現成的網域就不需要 DDNS。不過一般人來說都需要申請一個DDNS 來指向你的 NAS 才能讓外網訪問的。至於為什麼選dynv6 的原因如下。

### **dynv6 不需要付費**

| **項目** | **dynv6 政策** |
| --- | --- |
| **費用** | **完全免費** (Free Forever) |
| **定期確認** | **不需要** 30 天確認 |
| **帳號刪除** | 只要定期更新 IP，帳號不會被刪除 |
| **域名數量** | 可申請多個子域名 |
| **IPv6 支援** | ✅ 原生支援 |
| **DNSSEC** | ✅ 支援 |
| **API** | ✅ 完整 API 支援 |

---

## **📊 與其他 DDNS 提供商比較**

| **提供商** | **免費** | **需要定期確認** | **備註** |
| --- | --- | --- | --- |
| **dynv6** | ✅ 完全免費 | ❌ 不需要 | 最推薦，無隱藏限制 |
| **No-IP** | ✅ 但有廣告 | ✅ 每 30 天 | 不確認會被刪除帳號 |
| **DuckDNS** | ✅ 完全免費 | ❌ 不需要 | 需要捐贈才能增域名 |
| **Dynu** | ✅ 免費 | ❌ 不需要 | 有付費升級選項 |
| **ChangeIP** | ⚠️ 有限制 | ⚠️ 部分需要 | 免費版域名有限 |
| **ClouDNS** | ✅ 基本免費 | ❌ 不需要 | 付費才有高級功能 |

---

## **⚠️ 需要注意的限制**

根據官方說明：

| **限制** | **說明** |
| --- | --- |
| **非企業級** | 不提供 SLA 保證或 DDoS 防護 |
| **適合私人用戶** | 不建議用於關鍵業務服務 |
| **無專職客服** | 只有社群支援 |

## **🔗 官方網站**

- 註冊頁面：`https://dynv6.com/register`
- 文件：`https://dynv6.com/docs`
- API 說明：`https://dynv6.com/api`

申請過程很簡單，我這裡就不作演示了。有問題可以參考這裡 (https://www.cnblogs.com/wutou/p/18502051)

## **Step 4 : 在 TOS7 中 設定 DDNS (dynv6)**

申請了自己的帳號下拉 Menu 選擇 Keys

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/SS1.png)

然後選擇 Add HTTP token，如果已經自動建立了Token 可以使用現有的。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/SS2.png)

在 “遠端存取” —> “DDNS” 裡填入域名及 Token 然後確認。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/SS32.png)

稍等一吓，然後刷新。顥示為 “已連接” 就可以了。

這裡不要忘記在路由器( router )上設定 Port Forwarding（埠轉發／端口轉發／Port Mapping）。可以直接把外部的5215諯口轉到內部的5215端口。一般都會在 路由器的[安全性] 設定下找到的。這個因為每個路由器都不同，所以無法向你演示，請自行研究。

## **Step 5 :** Cloudreve 其他設定

選擇 Dashboard

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_x7.png)

在設定 Primary URL 填入你的DDNS域名。 (例如 myzone.dns.army:5215)

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_x9.png)

儲存設定後，再試由域名登入。

如無意外應該能成功由域名登入的了。😁 分享連結都會變成你的域名了。

語言及一般設定在頭像側的設定按鈕。

再到 “User Group” 使用者組你會見到每組使用者的儲存上限。你目前應該是屬於 Admin。點選 Admin 之後你就可以更改你儲存上限。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_60.png)

你可以在這裡修改儲存上限，或修改其他設定。例如可否建立分享連結。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_61.png)

之後再安裝卓面客戶端，暫時官方好像只有 Windows 版的。

https://docs.cloudreve.org/en/usage/desktop-client

Mac 和 Linux 的我找到一個

https://github.com/cedev-1/cloudreve-client

另外就是手機版程式

Apple

 https://cloudreve.org/ios

Android

https://play.google.com/store/apps/details?id=com.cloudrevemobile.app&pli=1

順帶一提的是，安卓版的手機程式是有廣告的。要付費才是沒有廣告的。

畢竟要維護一個項目是要錢的，而且是一次過買斷的。所以能負擔的話就請支持一吓。

關於 Cloudreve 的其他功能請查閱這裡。

https://docs.cloudreve.org/zh/

再接下來的就是設定 https 和 Nginx Proxy Manager。這個並不是必需的。但如果你經常需要由外網連接你的Cloudreve 又或希望家人或工作伙伴使用你的 Cloudreve 伺服器，建議使用https 來連線。設定也非常簡單

# D. 部處Nginx Proxy Manager(NPM) 及 https 設定

## Step 1 : 部處Nginx Proxy Manager(NPM)

(1) 首先建立 NPM 資料夾

DockerAppData/
└── NGINXPM/
      ├── data/
      └── letsencrypt/

(2) 建立配置文件 .YAML

把以下的文字複製到 Notepad, 然後另存為 .yaml 文件

```jsx
services:
  app:
    image: jc21/nginx-proxy-manager:2.16.0
    container_name: npm
    restart: unless-stopped
    ports:
      - "8080:80"
      - "8443:443"
      - "8181:81"

    environment:
      TZ: "Europe/London"

    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
```

(3) 在 Container Manager 中點選新增項目

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_63.png)

(4) 在這裡選擇你的電腦

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_64.png)

然後上傳到 NGINXPM 的文件夾內，當然你可以直接在 TOS 中建立該 yaml 文件。

完成後大概會是這樣

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_65.png)

配置文件中用了8443 和 8080 是為了避開該端口已經被 TOS 佔用的問題。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_66.png)

如果以上端口你已經用了請改用其他端口。你可以用以下命令查閱 NAS 端口的佔用情況。

`sudo ss -tnlp | grep LISTEN | awk '{print $4}' | awk -F: '{print $NF}' | sort -nu | uniq`

按應用後稍等一吓，如無意外就部處完成。

## Step 2 : 設定路由器的 Port Forwarding

把路由器( router )上的 Port Forwarding 設定為

| 外部端口 | 內部端口 |
| --- | --- |
| 80 | 8080 |
| 443 | 8443 |

因為之後申請 SSL 憑證時需要用到的，否則會發生錯誤。

## Step 3 : 設定Nginx Proxy Manager(NPM)

完成後在瀏覽器輸入  你的NAS IP :8181 (例如 192.168.1.101:8181) 就可以看到以下登入畫面

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_67.png)

請輸入你的名稱 ，有效的電郵地址 (這個稍後用作申請 SSL 憑證用的) ，以及你的密碼。請選擇一個強一點的密碼。

完成後進入管理介面，點選 Proxy Hosts。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_68.png)

然後是 Add Proxy Host

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_69.png)

這裡如果你有建立docker network 可以填入 Cloudreve，否則請填入 你的 NAS IP。 Domain Name 填入你的域名，然後再選取SSL頁面。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_722.png)

最後就是用你的域名申請一個 SSL 憑證，選擇 “Request a new certificate” 。如果你有憑證的話也可以滙入你的憑證。然後點選 “Save”，稍等一吓你就可以取得 SSL 憑證的了。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_73.png)

成功後試試用 https 你的 Cloudreve ，並且修改你的 Cloudreve Primary URL  為 https 就大功告成了。

然後你可以邀請你的家人或工作伙伴試用你的 Cloudreve。

以後都不用交錢給網盤了，錢都交給你就好了。😁

<完>