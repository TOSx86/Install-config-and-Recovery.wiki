# A. 前言

相信一般人买NAS 都有一个原因就是觉得云端储存太贵，又或者不希望重要资料交给他人托管。想取回资料的主导权。然而 Terramaster 的 TOS7 并没有类似 synology drive 的应用程式，可以让用户快速建立私有云的替代方案。不过没关系，你可以在 Terramaster 的 NAS 上快速部处你的 Cloudreve，从而实现你自己管理的云盘。

**Cloudreve** 是一款开源、架构轻量的自建私有云盘（网盘）系统。简单来说就是部处在你的个人NAS上的 Dropbox 或 ICloud。它采用 Go 语言开发后端，前端基于 React 打造，具备极佳的效能与响应速度，适合个人、团队或企业搭建专属的档案管理与分发平台。
整合 Aria2，可直接在网页端提交磁力连结（Magnet）或 HTTP/FTP 任务，实现伺服器端离线下载。亦支援线上预览与编辑等功能。

# B. 在开始前 先安装 Portainer

Portainer 是一款轻量级且功能强大的容器管理图形化介面（GUI）工具。它让你能在 Synology、Unraid、飞牛系统或自建 Linux 伺服器上记录与管理各类 Docker 自建服务（如 Cloudreve、Jellyfin、Home Assistant）。它将复杂的容器指令（如 Docker CLI 或 Kubernetes 命令行）转化为直觉的网页操作面板，让使用者能够轻松管理容器、镜像、网路与数据卷。

所以如果你在网上搜到的docker 部处教程其实都可以用 Portainer 来实现的。

Portainer 在 TOS7 上的安装也非常简单。

## Step 1: 先安裝 Docker Engine 和 Container Manager

先到应用中心安装 Docker Engine 和 Container Manager。在推荐一栏很容易找到。安装也很简单，只要点安装就完成了。这里就不详述了。如果你在点选安装后很久都没法完成，就请关闭浏览器然后重新进入，应该就没问题的了。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_1.png)

## Step 2: 安裝**Portainer**

然后再搜寻 “Portainer”，再点选 “安装”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_2.png)

安装完成后点选”打开”，你的初次登入使用名及密码会在这个地方颢示。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_3a.png)

然后输入你的用户名及密码。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_4.png)

成功登入后会提示你更改密码，成功更改后会登出，然后请再用新密码登入。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_5.png)

登入后你会见到类似的以下画面。安装完成了。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_6.png)

## Step 3: 设定Portainer

点选 edit 图示。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_7.png)

在下面埴入你的 NAS IP 例如  192.168.1.101 之后按 “Update environment”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_8a.png)

设定完成。

# C. 准备部处 Cloudreve

## Step 1 : 建立相关资料夹

先到文件管理 【/Volume1/DockerAppData】 建立资料夹

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/01a.png)

建立一个 『CloudreveDocker 』的资料夹 ，然后再建立二个子资料夹，分别是『redis』、『db』、『data』。如图所示。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/05.png)

因为我们的设定 Volume 1 (系统盘) 只用来存放设定。还要另建一个资料夹用来存放 Cloudreve 存放的资料。最好设定在另一个具有容错能力并且较大的 Volume。

所以另外在 Volume2 上建立用来存放资料的 『CloudreveData』资料夹。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/02b.png)

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/03.png)

完成后请用Notepad 记下三个资料夹的路径，之后会有用的。

只要在资料夹按右键，再选属性就能复制路径。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/06.png)

按下复制图示就可以了。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/07a.png)

资料夹路径如下，假如你在不同地方建立相关资料夹请注意路径及大小写。

|  | 资料夹 |  |
| --- | --- | --- |
| 1️⃣ | redis | /Volume1/DockerAppData/CloudreveDocker/redis |
| 2️⃣ | db | /Volume1/DockerAppData/CloudreveDocker/db |
| 3️⃣ | CloudreveData | /Volume2/CloudreveData |

## Step 2: 用 Portainer 部处 Cloudreve

登入Portainer ，点选 Local 方块

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/P01a.png)

点选 “Stacks” 然后选择 “+ Add stack”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/P02a.png)

输入名称 cloudreve

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/P03.png)

然后把以下的代码贴上到 Web editor 。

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

这里要简单介绍一吓。

如果你的资料夹路径跟我不一样请自行替换相关代码。

user 这行要埴入你的 UID 和 GID 值。你可以在最顶的工具栏 “Terminal” 终端 中输入 id 就可以知道你的UID  和 GID。

这行

> ports:
      - 5215:5212
> 

**我因为有另一台机在运行Cloudreve 所以改了 5215。 如果你喜欢预设值何以改回**   `- 5212:5212`

Time zone (TZ) 因為我在不同時區所以設定為Europe。國內請用 `Asia/Shanghai`

其他时区请到下面列表查看

[时区列表](https://docs.sentinel.thalesgroup.com/softwareandservices/ems/EMSdocs/WSG/Content/TimeZone.htm)

然后点选 “Deploy the stack”

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/P05a.png)

如果一切顺利的话你会见到以下画面

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/PFINa.png)

成功后稍等一吓。然后在浏览器输入 你的 NAS IP 例如

<aside>
🔗

> http://192.168.1.101:5215
> 
</aside>

然后就会看到登录页面。选择 “Sign up”。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/l1.png)

然后输入电邮及密码。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/L2.png)

成功登入后的介面大概是这样的。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/L3.png)

初步安装完成了。

不过现在你的Cloudreve 只能在局域网内存取，要设定好DDNS才算是正式完成。

## Step 3 : 申请 DDNS (dynv6)

当然，你如果你有现成的网域就不需要 DDNS。不过一般人来说都需要申请一个DDNS 来指向你的 NAS 才能让外网访问的。至于为什么选dynv6 的原因如下。

### **dynv6 不需要付费**

| 项目 | **dynv6 政策** |
| --- | --- |
| 费用 | 完全免费 (Free Forever) |
| 定期确认 | 不需要 30 天确认 |
| 帐号删除 | 只要定期更新 IP，帐号不会被删除 |
| 域名数量 | 可申请多个子域名 |
| **IPv6 支援** | ✅ 原生支援 |
| **DNSSEC** | ✅ 支援 |
| **API** | ✅ 完整 API 支援 |

---

## **📊 与其他 DDNS 提供商比较**

| **提供商** | **免費** | **需要定期確認** | **備註** |
| --- | --- | --- | --- |
| **dynv6** | ✅ 完全免费 | ❌ 不需要 | 最推荐，无隐藏限制 |
| **No-IP** | ✅但有广告 | ✅ 每 30 天 | 不确认会被删除帐号 |
| **DuckDNS** | ✅ 完全免费 | ❌ 不需要 | 需要捐贈才能增域名 |
| **Dynu** | ✅ 免费 | ❌ 不需要 | 有付费升级选项 |
| **ChangeIP** | ⚠️ 有限制 | ⚠️ 部分需要 | 免费版域名有限 |
| **ClouDNS** | ✅ 基本免费 | ❌ 不需要 | 付费才有高级功能 |

---

## **⚠️ 需要注意的限制**

根据官方说明：

| **限制** | 说明 |
| --- | --- |
| 非企业级 | 不提供 SLA 保证或 DDoS 防护 |
| 适合私人用户 | 不建议用于关键业务服务 |
| 无专职客服 | 只有社群支援 |

## **🔗 官方网站**

- 注册页面：`https://dynv6.com/register`
- 文件：`https://dynv6.com/docs`
- API 说明：`https://dynv6.com/api`

申请过程很简单，我这里就不作演示了。有问题可以参考这里([https://www.cnblogs.com/wutou/p/18502051](https://www.cnblogs.com/wutou/p/18502051))

## **Step 4 : 在 TOS7 中 设定 DDNS (dynv6)**

在申请了自己的帐号下拉 Menu 选择 Keys

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/SS1.png)

然后选择 Add HTTP token，如果已经自动建立了Token 可以使用现有的。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/SS2.png)

在 “远端存取” —> “DDNS” 里填入域名及 Token 然后确认。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/SS32.png)

稍等一吓，然后刷新。颢示为 “已连接” 就可以了。

这里不要忘记在路由器( router )上设定 Port Forwarding（埠转发／端口转发／Port Mapping）。可以直接把外部的5215諯口转到内部的5215端口。一般都会在 路由器的[安全性] 设定下找到的。这个因为每个路由器都不同，所以无法向你演示，请自行研究。

## **Step 5 :** Cloudreve 其他设定

选择 Dashboard

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_x7.png)

在设定 Primary URL 填入你的DDNS域名。 (例如 myzone.dns.army:5215)

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_x9.png)

储存设定后，再试由域名登入。

如无意外应该能成功由域名登入的了。😁 分享连结都会变成你的域名了。

语言及一般设定在头像侧的设定按钮。

再到 “User Group” 使用者组你会见到每组使用者的储存上限。你目前应该是属于 Admin。点选 Admin 之后你就可以更改你储存上限。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_60.png)

你可以在这里修改储存上限，或修改其他设定。例如可否建立分享连结。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/s_61.png)

之后再安装卓面客户端，暂时官方好像只有 Windows 版的。

https://docs.cloudreve.org/en/usage/desktop-client

Mac 和 Linux 的我找到一个

[https://github.com/cedev-1/cloudreve-client](https://github.com/cedev-1/cloudreve-client)

另外就是手机版程式

Apple

 [https://cloudreve.org/ios](https://cloudreve.org/ios)

Android

https://play.google.com/store/apps/details?id=com.cloudrevemobile.app&pli=1

顺带一提的是，安卓版的手机程式是有广告的。要付费才是没有广告的。

毕竟要维护一个项目是要钱的，而且是一次过买断的。所以能负担的话就请支持一吓。

关于 Cloudreve 的其他功能请查阅这里。

[https://docs.cloudreve.org/zh/](https://docs.cloudreve.org/zh/)

再接下来的就是设定 https 和 Nginx Proxy Manager。这个并不是必需的。但如果你经常需要由外网连接你的Cloudreve 又或希望家人或工作伙伴使用你的 Cloudreve 伺服器，建议使用https 来连线。设定也非常简单

# D. 部处Nginx Proxy Manager(NPM) 及 https 设定

## Step 1 : 部处Nginx Proxy Manager(NPM)

(1) 首先建立 NPM 资料夹

DockerAppData/
└── NGINXPM/
      ├── data/
      └── letsencrypt/

(2) 建立配置文件 .YAML

把以下的文字复制到 Notepad, 然后另存为 .yaml 文件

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

(3) 在 Container Manager 中点选新增项目

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_63.png)

(4) 在这里选择你的电脑

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_64.png)

然后上传到 NGINXPM 的文件夹内，当然你可以直接在 TOS 中建立该 yaml 文件。

完成后大概会是这样

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_65.png)

配置文件中用了8443 和 8080 是为了避开该端口已经被 TOS 占用的问题。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_66.png)

如果以上端口你已经用了请改用其他端口。你可以用以下命令查阅 NAS 端口的占用情况。

`sudo ss -tnlp | grep LISTEN | awk '{print $4}' | awk -F: '{print $NF}' | sort -nu | uniq`

按应用后稍等一吓，如无意外就部处完成。

## Step 2 : 设定路由器的 Port Forwarding

把路由器( router )上的 Port Forwarding 设定为

| 外部端口 | 內部端口 |
| --- | --- |
| 80 | 8080 |
| 443 | 8443 |

因为之后申请 SSL 凭证时需要用到的，否则会发生错误。

## Step 3 : 设定Nginx Proxy Manager(NPM)

完成后在浏览器输入  你的NAS IP :8181 (例如 192.168.1.101:8181) 就可以看到以下登入画面

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_67.png)

请输入你的名称 ，有效的电邮地址 (这个稍后用作申请 SSL 凭证用的) ，以及你的密码。请选择一个强一点的密码。

完成后进入管理介面，点选 Proxy Hosts。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_68.png)

然后是 Add Proxy Host

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_69.png)

这里如果你有建立docker network 可以填入 Cloudreve，否则请填入 你的 NAS IP。 Domain Name 填入你的域名，然后再选取SSL页面。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_722.png)

最后就是用你的域名申请一个 SSL 凭证，选择 “Request a new certificate” 。如果你有凭证的话也可以汇入你的凭证。然后点选 “Save”，稍等一吓你就可以取得 SSL 凭证的了。

![](https://raw.githubusercontent.com/TOSx86/Install-config-and-Recovery/refs/heads/main/Cloudreve/Upload/screenshot_73.png)

成功后试试用 https 你的 Cloudreve ，并且修改你的 Cloudreve Primary URL  为 https 就大功告成了。

然后你可以邀请你的家人或工作伙伴试用你的 Cloudreve。

以后都不用交钱给网盘了，钱都交给你就好了。😁

<完>