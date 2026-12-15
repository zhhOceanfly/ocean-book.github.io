# conda

## 速览 — 核心概念

| 概念 | 说明 |
|------|------|
| Environment | 独立 Python 安装，自有库与依赖 |
| Base | 安装时创建的首个环境，含解释器与基础库 |
| Package | Conda 可安装的包（库、工具、应用） |

## 速览 — 常用命令

| 命令 | 作用 |
|------|------|
| `conda config --show` | 查看配置 |
| `conda env list` | 列出环境 |
| `conda deactivate` | 退出 base |
| `conda activate <env>` | 激活环境 |
| `conda install/update/remove <pkg>` | 装/更/卸包 |
| `conda list` | 已安装包 |
| `conda remove --name <env> --all` | 删除环境 |

## 说明 — 常用命令

```bash
conda config --show
conda env list
conda deactivate
conda activate 设置的新环境名称
conda install/update/remove numpy
conda list
conda remove --name your_env_name --all
```

## Windows 安装 Anaconda 并配置 Python 环境

1. 下载 Anaconda3 并安装
2. 配置 Anaconda 环境变量
3. 设置基本配置项、`.condarc` 镜像源

## mac 安装 Anaconda 并配置 Python 环境

- 默认安装目录：`/opt/anaconda3`
- pkg 安装可能失败；**sh 脚本安装**成功后需 `source ~/.bash_profile` 加载环境变量

安装交互示例：

```
Do you wish to update your shell profile to automatically initialize conda?
...
[yes] >>> no change     /Users/oceanfly/anaconda3/condabin/conda
...
modified      /Users/oceanfly/.bash_profile
==> For changes to take effect, close and re-open your current shell. <==
Thank you for installing Anaconda3!
```

安装后步骤：

1. 验证版本
   ```bash
   conda -V
   conda info   # 查看配置文件路径，如 user config file : /Users/oceanfly/.condarc
   ```
2. 编辑 `.condarc`，添加清华镜像源
   ```bash
   conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/msys2/
   conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
   conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge/
   conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
   conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/pytorch/win-64
   conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/pytorch/
   conda config --set show_channel_urls yes
   ```
3. 修改环境和缓存默认路径（`.condarc` 中 `env_dirs`、`pkgs_dirs`）
   ```yaml
   env_dirs: D:\programs\anaconda3\envs
   ```
4. 设置代理（可选）
   ```yaml
   proxy_servers:
     http: http://xxx
     https: https://xxx
   ```
5. 创建环境
   ```bash
   conda create --name python3.10.0_env python=3.10.0
   ```
   - **NoWritablePkgsDirError**：`sudo chmod a+w ~/.conda`
   - **Git Bash 未初始化**（`Your shell has not been properly configured to use 'conda activate'`）：
     ```bash
     echo $0        # 当前 shell 类型
     conda init bash
     ```
   - **SSL 证书错误**（pypi.org）：网络/代理问题；可用国内镜像；`.condarc` 设 `ssl_verify: false`（有安全风险）；pip 侧加 `trusted-host` 并 `pip install --upgrade pip`
6. 配置环境变量
   ```bash
   export PATH="/Users/oceanfly/anaconda3/bin:$PATH"
   ```
7. 激活并验证
   ```bash
   conda activate python3.10.0_env
   python -V
   ```

## 答疑解惑

### 为何要禁用自动激活 base？

- 避免多项目依赖冲突
- 手动控制环境激活，流程更清晰
- 禁用：`conda config --set auto_activate_base false`

### mac Navigator 闪退

```bash
sudo conda update anaconda-navigator
sudo anaconda-navigator --reset
sudo conda update anaconda-client
sudo conda update -f anaconda-client
```

### Windows Navigator 报错「There is an instance of Anaconda Navigator already running」

```bash
tasklist | findstr "pythonw"
taskkill /pid 10368 /f
sudo conda update anaconda-navigator
sudo anaconda-navigator --reset
sudo conda update anaconda-client
sudo conda update -f anaconda-client
```

启动：`cmd` 输入 `anaconda-navigator`

### Anaconda Scripts 下 pip 与 pip3

- Anaconda 2020 起不再支持 Python 2，`pip` 默认指向 Python 3
- 在 Anaconda 环境中 **pip 与 pip3 可互换**，`-V` 版本相同
