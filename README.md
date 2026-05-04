# DMIT SSH Key 完整教程：下载密钥在哪里、怎么用 PEM 文件登录、Windows/Mac/Linux 三平台操作指南（附 DMIT 套餐对比与最新优惠码）

买了 DMIT 的 VPS，结果第一步就卡住了——连接服务器的时候，发现根本没有密码，终端给你弹出一个 "Permission denied (publickey)" 的错误。

这是 DMIT 的设计。它不让你用 root 密码远程登录，只能用 SSH 密钥（SSH Key）。对于没接触过密钥登录的新手，这一步确实能劝退不少人。

这篇文章把 DMIT SSH key 的完整流程从头到尾讲清楚：密钥在哪里下载、PEM 文件怎么用、Windows/Mac/Linux 分别怎么操作，以及自己生成公钥上传的进阶方法。读完之后，这个问题就不存在了。

---

## DMIT SSH Key 是什么，为什么不能用密码登录

**定义说明：** SSH Key（SSH 密钥）是一种基于非对称加密技术的身份验证方式。它由一对密钥组成——公钥（Public Key）存在服务器上，私钥（Private Key）保存在你自己的电脑上。登录时，服务器用公钥验证你的私钥，匹配成功才放行。整个过程不需要输入密码。

DMIT 默认只开放密钥登录，屏蔽了密码登录方式。这不是 Bug，是刻意的安全设计——密钥比密码安全得多，暴力破解几乎不可能。

代价是：你必须自己保管好私钥文件。丢了就只能重新生成，服务器上的旧公钥也要跟着换。

---

## 第一步：从 DMIT 后台下载 SSH 私钥

购买完成后，进入 DMIT 客户中心，找到你的 VPS 服务列表。

第一次点进去，系统会**自动弹出"SSH 密钥管理"对话框**。这是唯一一次自动提示你下载密钥的机会。

1. 在弹出的对话框里，点击 **"下载私密金钥（Download private key）"** 按钮
2. 下载得到一个 `ssh_rsa_keys.zip` 压缩包
3. 解压压缩包，里面有两个文件夹：`private_key` 和 `public_key`
4. 你需要的是 `private_key` 文件夹，里面有两个文件：
   - `id_rsa.pem`：适用于 macOS、Linux、Windows 命令行
   - `id_rsa.ppk`：适用于 PuTTY、XShell（Windows 图形工具）

**重要提醒：** DMIT 的 SSH 密钥只能下载一次。如果你关掉了弹窗，或者忘记下载，就找不到原来的密钥了——需要进入 VPS 管理页面手动点击"重新生成 SSH 密钥"，然后重启服务器才生效。

如果错过了自动弹窗，可以进入 VPS 管理页面，点击右上角的 **"SSH 金钥管理"** 按钮来重新下载或生成。

👉 [前往 DMIT 后台管理你的 VPS](https://www.dmit.io/aff.php?aff=18446)

---

## 第二步：用 SSH 命令连接（macOS / Linux / Windows）

这是最通用的方法，三个系统都能用。

### macOS 和 Linux 用户

打开终端，先设置私钥文件权限：

bash
chmod 600 /path/to/id_rsa.pem


权限不对会直接报错，这一步不能跳过。

然后连接：

bash
ssh -i /path/to/id_rsa.pem root@你的VPS_IP


端口默认是 22，可以不加。如果改过端口：

bash
ssh -i /path/to/id_rsa.pem root@你的VPS_IP -p 端口号


第一次连接会提示是否保存服务器指纹（ECDSA key fingerprint），输入 `yes` 确认就行。

### Windows 用户（命令行方式）

Windows 10/11 内置了 OpenSSH，命令和 macOS 完全一样。打开 PowerShell 或命令提示符：

bash
ssh -i D:/path/to/id_rsa.pem root@你的VPS_IP


如果出现 `bad permissions` 错误：鼠标右键点击 `id_rsa.pem` → 属性 → 安全 → 高级，把所有者改为当前用户，禁用继承并删除继承权限，再给当前用户添加"完全控制"。

---

## 第三步：用图形工具连接（XShell、PuTTY）

不习惯命令行的用户，用图形化 SSH 工具更直观。

### XShell 连接方法

1. 打开 XShell，点击"工具" → "用户密钥管理者"
2. 点击"导入"，选择 `id_rsa.pem` 文件（或 `.ppk` 文件）导入
3. 新建会话，填入 VPS 的 IP 地址
4. 在左侧找到"用户身份验证"，方法改为 **Public Key**
5. 用户名填 `root`，选择刚才导入的密钥
6. 确认连接，第一次会弹出安全警告，选择"接受并保存"

### PuTTY 连接方法

1. 打开 PuTTY，Session 页面填入 IP 和端口
2. 左侧导航找到 Connection → SSH → Auth
3. 在"Private key file for authentication"里选择 `.ppk` 格式的密钥文件
4. 回到 Session 页面，点击 Open 连接

### Termius 连接方法

1. 打开 Termius，点左上角下拉箭头，选择 **Keychain**
2. 点击右下角 **ADD KEY**，把 `id_rsa.pem` 的内容粘贴进 Private key 框
3. 点 SAVE 保存，再新建 Host 添加 VPS 的 IP
4. 在 Host 配置里关联刚才添加的密钥

---

## 进阶：自己生成 SSH 密钥并上传到 DMIT

如果你已经习惯管理自己的密钥，或者不想用 DMIT 自动生成的那套，可以自己生成密钥对上传公钥。

### macOS / Linux 生成密钥

bash
ssh-keygen -t rsa


默认会在 `~/.ssh/` 目录下生成 `id_rsa`（私钥）和 `id_rsa.pub`（公钥）。自己生成的密钥权限默认已经正确，无需额外设置。

### Windows 用 PuTTYgen 生成密钥

1. 打开 PuTTYgen，点击"Generate"按钮
2. 鼠标在空白区域随机移动，生成随机数
3. 生成完成后，分别保存公钥和私钥文件

### 上传公钥到 DMIT

进入 DMIT VPS 管理页面，找到 **"SSH Public Key"** 选项，点击编辑，把公钥内容（`id_rsa.pub` 里的内容）粘贴进去，保存。

最后**重启 VPS** 让新公钥生效（点击管理页面的 Reboot 按钮）。

之后用私钥连接，和前面的步骤完全一样。

---

## 常见报错处理

**Permission denied (publickey)**
私钥文件路径写错了，或者权限没有设置为 600（macOS/Linux 必须设置）。

**Load key: bad permissions**
Windows 下 PEM 文件权限问题，按上面的方法修改文件权限就好。

**Host key verification failed**
对 DMIT VPS 重装系统后，服务器的公钥变了，但你本地还保存着旧的。解决方法：删除 `~/.ssh/known_hosts` 文件里对应这个 IP 的那一行记录，或者直接删除整个文件（之前信任过的所有主机都会提示重新确认）。

macOS 下可以用 Finder，按 Shift+CMD+G，输入 `~/.ssh`，找到 `known_hosts` 文件，用文本编辑器打开，删掉这个 IP 的行即可。

---

## DMIT 套餐对比表格

DMIT 目前在洛杉矶（LAX）、香港（HKG）、东京（TYO）三个机房提供服务，每个机房有 Premium（精品线路）、Eyeball（优化线路）、Tier 1（经济国际线路）三条产品线。

| 套餐系列 | 机房 | 线路特点 | 起步价 | 适合场景 | 购买 |
|---------|------|---------|--------|---------|------|
| LAX.Pro（Premium） | 洛杉矶 | 三网回程 CN2 GIA，电信联通去程 CN2 | 月付约 $9.99 起 | 科学上网、建站、外贸 | [ 查看此套餐](https://www.dmit.io/aff.php?aff=18446) |
| LAX.EB（Eyeball） | 洛杉矶 | 三网回程 CMIN2，性价比优化 | 月付约 $9.9 起 | 联通移动用户首选 | [ 查看此套餐](https://www.dmit.io/aff.php?aff=18446) |
| LAX.sPro（Premium Secure） | 洛杉矶 | CN2 GIA + 5Tbps DDoS 防护 | 价格略高于 LAX.Pro | 游戏服务器、高防建站 | [ 查看此套餐](https://www.dmit.io/aff.php?aff=18446) |
| LAX.T1（Tier 1） | 洛杉矶 | 国际线路，20Gbps DDoS 防御 | 年付 $36.9 起 | 预算有限入门首选 | [ 查看此套餐](https://www.dmit.io/aff.php?aff=18446) |
| HKG.Pro（Premium） | 香港 | 电信 CN2 GIA，联通 AS9929，移动 CMI | 价格较高 | 极低延迟，国内用户体验最优 | [ 查看此套餐](https://www.dmit.io/aff.php?aff=18446) |
| HKG.EB（Eyeball） | 香港 | 去程 NTT 绕日，回程直连，移动 CMI | 低于 HKG.Pro | 香港节点预算版 | [ 查看此套餐](https://www.dmit.io/aff.php?aff=18446) |
| HKG.T1（Tier 1） | 香港 | 国际线路，无大陆优化 | 年付 $36.9 起 | 国际业务、落地转发 | [ 查看此套餐](https://www.dmit.io/aff.php?aff=18446) |
| TYO.Pro（Premium） | 东京 | 电信 CN2 GIA，联通 AS9929，移动 CMI | 价格介于 LAX/HKG 之间 | 日本 IP 需求、亚太部署 | [ 查看此套餐](https://www.dmit.io/aff.php?aff=18446) |
| TYO.T1（Tier 1） | 东京 | 国际线路，大带宽 | 年付 $36.9 起 | 日本国际带宽 | [ 查看此套餐](https://www.dmit.io/aff.php?aff=18446) |

> 注意：DMIT 套餐库存经常变动，上表配置和价格以官网实时展示为准。入门款 TINY/WEE 系列经常缺货，看到有货就可以下手。

👉 [对比所有套餐，选最适合你的方案](https://www.dmit.io/aff.php?aff=18446)

---

## 最新优惠码整理

根据公开信息整理的当前可用优惠码（以官网实际验证为准）：

- **LAX Pro/EB 系列：** `2025-XMAS-LAX-PRO-EB-10-OFF-RECURRING` — 10% 循环折扣
- **HKG + TYO Pro 系列：** `202510_HKG_TYO_PRO_20OFF_RECURRING` — 季付及以上 8 折循环
- **HKG + TYO T1 系列：** `202510_HKG_TYO_T1_30OFF_RECURRING` — 季付及以上 7 折循环
- **续费优惠码：** `DMIT59CUGN` — 季付/半年付/年付续费 5% 折扣

使用方法：在购物车页面找到"Apply Promo Code"输入框，填入优惠码，点击"Validate Code"验证即可。

---

## 信任信号参考

在主机评测站小网工的实测记录中，用户使用 LAX Pro TINY 套餐测试了连续半年的延迟数据：北京电信早高峰约 125ms，晚高峰约 138ms，波动幅度极小，且半年内没有遇到计划外宕机。用户评价 DMIT 工单一般 2-4 小时内响应，支持中文沟通，对国内用户友好。

vps234 平台的评测也指出，DMIT 全系 VPS 仅支持 Linux 系统，支持支付宝、PayPal 和信用卡三种付款方式，购买后 3 天内、使用量不超过 30GB 可申请全额退款。

---

## FAQ 常见问题

**Q：DMIT 的 SSH 密钥丢了怎么办？**  
A：进入 DMIT 后台，找到对应的 VPS 管理页面，点击"SSH 金钥管理" → "重新生成 SSH 密钥"，下载新密钥后，点击 Reboot 重启服务器，旧密钥立即失效，新密钥生效。

**Q：DMIT 可以设置密码登录而不用 SSH 密钥吗？**  
A：可以，但不推荐。在购买时的配置页面，可以设置 root 密码，然后在服务器端修改 `/etc/ssh/sshd_config`，把 `PasswordAuthentication` 改为 `yes`，重启 SSH 服务即可。不过这会大幅降低安全性，建议保持密钥登录。

**Q：DMIT SSH key 教程里说要设置文件权限 600，Windows 用户怎么操作？**  
A：Windows 不用设 600 这个数字权限，但需要去文件属性 → 安全 → 高级里，禁用权限继承，只保留当前用户的完全控制权限。具体步骤在上文第二部分有图文说明。

**Q：洛杉矶 Premium 和 Eyeball 套餐有什么区别，该选哪个？**  
A：Premium（LAX.Pro）走三网回程 CN2 GIA，线路质量最好，晚高峰稳定，适合对速度和稳定性要求高的场景；Eyeball（LAX.EB）走三网回程 CMIN2，线路质量略低一档，但价格便宜 20-40%，对联通和移动用户来说实际体验相差不大，预算有限选 Eyeball。

**Q：DMIT 最便宜的方案是什么？**  
A：目前最低价的入门方案是 T1 系列（洛杉矶/香港/东京均有），年付 $36.9 起，国际线路，流量用完后不停机只降速，适合入门测试或对大陆访问速度要求不高的用户。

---

读完之后，DMIT SSH key 登录这件事应该就清楚了。私钥只能下载一次、权限要设置、PEM 和 PPK 是同一个密钥的不同格式——把这三点记住，基本不会踩坑。

👉 [前往 DMIT 查看最新套餐与优惠](https://www.dmit.io/aff.php?aff=18446)
