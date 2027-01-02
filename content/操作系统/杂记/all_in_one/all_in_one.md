# all_in_one

All-in-One 主机底层虚拟化选型与教程链接。

## 垃圾佬组软路由 All in One 主机 篇三：底层虚拟机 ESXI / PVE 保姆级 安装教程

| 教程 | [https://post.smzdm.com/p/akmg3v8r/](https://post.smzdm.com/p/akmg3v8r/) |

### 底层系统选型

| 系统 | 特点 | 适用 |
|------|------|------|
| ESXI | 硬件直通锁内存；RDM；同芯片网口不可拆分 | All-in-One 有障碍 |
| PVE | 硬件直通更「宽容」 | 个人倾向 PVE |
| UnRaid | 侧重 NAS 存储 | All-in-One 底层 |

**说明**

- ESXI 和 PVE 都是非常适合做 All in One 底层系统的。个人比较倾靠 PVE。原因非常简单，ESXI 硬件直通需要锁内存，硬盘直通为 RDM 机制,。且网卡直通上，同一主控芯片的网口不能拆分直通。这些都是 All in One 主机的障碍。在硬件直通功能上，PVE 目前是要比 ESXI 更加「宽容」，机制上也更加友好
  - 除了 ESXI / PVE，还有一款软件 UnRaid。也非常适合做 All in One 主机的底层系统，特别之处是 UnRaid 是侧重 Nas 存储的一套系统
  - 前主流、公认好用的底层虚拟机系统有 ESXI、PVE、UnRaid（等等…）。在不同需求、不同场景中各有优缺。后续将分享个人在使用以上三种系统遇到的实际问题和总结的经验
  - vmware esxi：华擎 J3160m，西数 120G-ssd

### 现役方案

| 组件 | 说明 |
|------|------|
| 底层 | PVE |
| 虚拟机 | iKuai 主路由 / Openwrt 旁路由 / Windows 10 / (黑)群晖+Docker |
| 稳定性 | 非计划操作通常一个月不想重启 |
| 参考 | [https://zhongce.sina.com.cn/article/view/48172/](https://zhongce.sina.com.cn/article/view/48172/) |

### 部署维度

| 维度 | 说明 |
|------|------|
| 硬件性能转化率 | — |
| 运行稳定性 | — |
| 可维护性 | — |

### 常见部署方法

| 方法 | 说明 |
|------|------|
| Windows + Hyper-V | 虚拟机装其他系统 |
| Linux + Docker / VM | Ubuntu/Debian 等 |
| Docker 平台 | unRAID、群晖/威联通、Linux |
| 底层 VM | ESXI / PVE / unRAID 上跑全部系统 |

**说明**

- 个人现役 All in One 主机，底层 PVE，iKuai 主路由/ Openwrt 旁路由/ Windows 10 / (黑)群晖+Docker@Proxmox VE，运行十分稳定，非计划操作，通常一个月都想不起重启
- 部署 all in one 方案比较常见的方法，大致有以下几种：组 All in One 主机无非三个维度：硬件性能转化率、运行稳定性、可维护性
  - 安装 Windows，使用 Hyper-v 虚拟机安装其他系统安装 Ubuntu/Debian 等 Linux 内核系统
  - 在 Liunx 环境下使用 Docker 或安装虚拟机运行其他系统。
  - 安装支持 Docker 的系统平台（unRAID、群晖/威联通 Nas 系统、Liunx），通过 Docker 完成虚拟机部署。
  - 安装底层虚拟机（ESXI/PVE/unRAID），其他系统全部运行在底层虚拟机上。

## 教程链接

| 标题 | 链接 |
|------|------|
| unRAID All IN ONE | [https://post.smzdm.com/p/a3gv9ork/](https://post.smzdm.com/p/a3gv9ork/) |
| NAS 最强攻略：UNRAID ALL IN ONE | [https://post.smzdm.com/p/ag87w953/](https://post.smzdm.com/p/ag87w953/) |
