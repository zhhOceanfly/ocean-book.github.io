# rsync

rsync 远程数据同步与 Windows 使用。

## rsync 远程数据同步工具

参考：[rsync 程数据同步工具](https://blog.csdn.net/ximaiyao1984/article/details/129669061)

### 速览

| 选项 | 含义 |
|------|------|
| `-a` | 归档（含 -rtplgoD） |
| `-r` | 同步目录 |
| `-v` | 显示信息 |
| `-P` | 进度与速率 |
| `--exclude` | 过滤文件 |
| `--delete` | 删除 DEST 中 SRC 没有的文件 |

**说明**

- 可通过 LAN/WAN 快速同步多台主机间的文件

```纯文本
- 快速移动本地日志文件
  rsync -avP --exclude="*.log" ./ ../backup/
    -a : 包含-rtplgoD
    -r : 同步目录时要加上，类似cp时的-r选项
    -v : 同步时显示一些信息，让我们知道同步的过程
    -P : 显示同步过程，比如速率，比-v更加详细
    –exclude : 过滤指定文件
    –delete : 删除DEST中SRC没有的文件
```

- 实现 ssh 远程同步

## windows 使用 rsync

| 步骤 | 操作 |
|------|------|
| 工具 | cwRsync |
| PATH | `E:\tellhow\program\cwRsync\bin` |
| 查看 ssh | `ssh -V`；`where ssh` |

**说明**

- windows 使用 rsync-cwRsync
  配置环境变量：
    E:\tellhow\program\cwRsync\bin
  查看 ssh 配置：ssh -V
    where ssh
      C:\Program Files\OpenSSH-Win64\ssh.exe
      E:\tellhow\program\cwRsync\bin\ssh.exe
      D:\software\Git\usr\bin\ssh.exe
