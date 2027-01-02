# synology

群晖 NAS Docker、备份与定时任务。

## 群晖 NAS

（张大妈 — 待补充链接）

## 群晖 Docker 容器 "failed to initialize logging driver" 解决办法

| 步骤 | 操作 |
|------|------|
| 1 | 重启容器提示查看 docker 日志 |
| 2 | 报错：`Error response from daemon: database is locked` |
| 3 | `docker inspect --format='{{.LogPath}}' <容器ID>` |
| 4 | 删除 log.db |

**说明**

- 重新启动容器提示查看 docker 日志信息，因为容器的数据库由于冲突被锁住了

```
$ docker logs -f <容器ID>
Error response from daemon: database is locked
```

```
$ docker inspect --format='{{.LogPath}}' <容器ID>
echo > 返回日志路径
rm log.db
```

- 问题是由于多个终端操作容器，造成容器日志被锁。而容器的日志作为启动必须加载项，被锁造成启动失败

## 群晖 nas 备份

### 速览

| 方案 | 功能 | 优点 | 缺点 |
|------|------|------|------|
| Hyper Backup | 整机备份到另一设备 | 几乎全数据 | 加密压缩包，不可读 |
| Migration Assistant | — | — | — |
| High Availability | — | — | — |
| Cloud Sync | — | — | — |
| Glacier Backup | — | — | — |

**说明**

- Hyper Backup 通用备份与恢复
- Migration Assistant NAS换机
- High Availablity 业务连续性保障。将两台相同型号的NAS组成一个高可用集群，主服务器故障时，备用服务器自动接管，保证服务不中断
- Cloud Sync 云同步。在NAS和公有云盘（如百度云、OneDrive、Google Drive等）之间进行双向或单向同步
- Glacier Backup 低成本归档。专门将NAS上的冷数据备份到Amazon Glacier云归档服务
- Synology Drive 私有云文件管理、同步与协作平台
- 推荐使用 **Hyper Backup**
  - 功能：这个软件是把系统整机备份到另一台设备，备份后就相当于是一个加密的压缩包，你没法找文件，也没法从中读取任何数据，只能再找一个机器恢复出来
  - 感受：就像你可以把 iPhone 连接你的电脑，点击备份整机数据。然后等买了新手机后，再点击从备份中恢复一样。
  - 优点：可以备份几乎所有数据。
  - 缺点：只是整机备份，备份后的数据是一个压缩包，无法作为正常可识别数据供我使用。
- Active Backup for Business

### 配置 nas 定时任务

| 方式 | 说明 |
|------|------|
| `/etc/crontab` | 系统级 |
| `/var/spool/cron/` | 用户级 |
| 群晖 UI | 控制面板定时任务 |
| 注意 | 不能直接用 `crontab -e` |

```纯文本
/etc/crontab
/var/spool/cron/
- 不能直接使用crontab -e来管理，可以直接编辑/etc/crontab
  30 15 * * 1-5 root /usr/bin/python /volume1/xxx.py
- 或者直接群晖UI配置
```

### Active Backup for Business 备份 Ubuntu
```
- 整机备份
- Ubuntu安装 Active Backup for Business agent
  - sudo ./install.run
  - systemctl status synology-active-backup-business-linux-service
- 连接到 synology nas
  - abb-cli -c
  - abb-cli -h
- 防火墙设置：确保您的Linux设备能够访问Synology NAS的AB B端口（默认5510）
- 整机裸机还原
  - Synology Active Backup for Business Recovery Media Creator 创建一个可启动的 ISO 镜像文件作为启动盘

- rsync备份，nas起rsync服务器，linux执行rsync同步命令
  在 Synology NAS 上：
  1. 使用属于 administrators 群组的帐户登录 DSM。
  2. 进入**控制面板** > **文件服务** > **rsync**，然后勾选**启用 rsync服务**并保存设置。
  3. 进入**控制面板** > **权限**，向您的用户授予 rsync 权限。
  4. 进入**控制面板** > **共享文件夹**，选择用作备份目的地的共享文件夹，点击**编辑** > **权限**，将**读取/写入**权限授予该用户。
  在 Linux 设备上：
  您可以通过命令行使用 rsync 直接将数据备份到 NAS，无需在 Linux 上额外装载文件夹。
  例如，您可以执行以下命令（请将 192.168.55.66 替换为您的 Synology NAS 的实际 IP 地址，并将 NetBackup 替换为您实际的共享文件夹名称）：
  `rsync -av home/ admin@192.168.55.66::NetBackup/backupdata/`
  如果您希望在传输过程中对数据进行加密，还可以在命令中插入 `-e ssh`：
  `rsync -av -e ssh home/ admin@192.168.55.66::NetBackup/backupdata/`
  此外，如果您使用的是图形化界面或者希望进行更完整的整机或卷备份，也可以在 Synology NAS 上使用套件中心安装 **Active Backup for Business**，并在 Linux 设备上安装对应的代理程序来创建备份任务。
  rsync -av -e ssh /root/harbor/ it@192.168.31.87::harbor/config/
  rsync -av -e ssh /data/ it@192.168.31.87::harbor/data/
    - 每次都要输入密码，生成rsa免密
    # ubuntu 生成新的 RSA 密钥对
      ssh-keygen -t rsa -b 4096 -f /root/.ssh/id_rsa -N ""
      # 验证生成成功
      ls -la /root/.ssh/
      # 应该看到 nas_rsa 和 nas_rsa.pub
      # 查看公钥
      cat /root/.ssh/nas_rsa.pub
    # nas开启home文件夹
      把nas_rsa.pub拷贝到home/.ssh/authorized_keys
    ssh -i /root/.ssh/92_nas it@192.168.31.87 即可免密
  - 配置rsync自动
    rsync -av -e "ssh -i /root/.ssh/92_nas" /data/ it@192.168.31.87::harbor/data/
    rsync -av -e "ssh -i /root/harbor/" /data/ it@192.168.31.87::harbor/config/
    sudo crontab -e
    sudo crontab -l
    /var/spool/cron/crontabs/root文件中


- 使用套件里的文件服务器备份，linux安装rsync服务器

```

### cloud sync
- 同步到云端的数

### cloud sync
- 同步到云端的数据进行了加密，如果需要恢复怎么操作
- 使用官方 `Synology Cloud Sync Decryption Tool`工具，从云端下载资源到本地电脑
  - 运行并解密
- 如果加密数据量极大，建议在 Cloud Sync 中创建一个新任务，目标文件夹指向 NAS 上的一个空文件夹

### 同步备份
- windows -> nas
  - Synology Drive 进行同步备份
- linux -> nas (以Ubuntu为例)

### synology存储扩容
- 存储池：SHR（无数据保护），单盘模式（Basic）
  - SHR 基于 Linux RAID 管理系统，旨在使存储部署比传统 RAID 系统更快，更轻松
  - 这个模式本质上是把单块硬盘作为一个独立存储池。它不支持通过“添加硬盘”来直接扩容。
  - 更改RAID类型”：从 SHR 改为 SHR-2，最低硬盘数量4，可容错硬盘数量2
- 如果已创建单硬盘 SHR 存储池，则可以添加另一个硬盘，以将其硬盘容错数量增加到一个—相当于 RAID 1 的数据冗余
  - 1块硬盘SHR = Basic
  - 2块硬盘SHR = RAID1
  - 3块及以上硬盘SHR = RAID5
- 如果一定要扩展容量而不组阵列，只能创建新得存储池了
- SHR 如何使存储容量最大化？
  - 一般而言，传统 RAID 的存储创建基于存储池中最小的硬盘
  - 如果您要手动管理 RAID 系统，建议在 Synology NAS 上选择传统 RAID（如 Basic，JBOD，RAID 0，RAID 1，RAID 5，RAID 6 和 RAID 10）

