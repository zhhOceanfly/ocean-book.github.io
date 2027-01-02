# cuda

## 速览

| 项 | 说明 |
|----|------|
| 是什么 | NVIDIA GPU 加速计算平台与编程模型 |
| 作用 | 将 GPU 变为可处理复杂计算的「超级计算器」 |
| 驱动检查 | `nvidia-smi` |
| 工具链检查 | `nvcc --version` |
| conda 管理 | `cudatoolkit`、`cuda-nvcc`、PyTorch 同装 |

## 说明

CUDA 是 NVIDIA 提供的 GPU 加速平台；配合 PyTorch 等框架做深度学习，见 [pytorch](./pytorch.md)。

### NVIDIA GeForce GTX 1660 SUPER 支持 CUDA

`nvidia-smi` 示例输出：

```
驱动程序版本: 27.21.14.5751
驱动程序日期: 2020/11/22
DirectX 版本: 12 (FL 12.1)
专用 GPU 内存 1.1/6.0 GB
...
```

### 检查服务器是否安装 CUDA

**1. NVIDIA 驱动（`nvidia-smi`）**

- 检查 NVIDIA Container 相关服务
- 应用商店安装 NVIDIA Control Panel
- 示例：`NVIDIA-SMI 561.09  Driver Version: 561.09  CUDA Version: 12.6`

**2. CUDA Toolkit（`nvcc --version`）**

开发与编译 CUDA 程序必备：

```
nvcc: NVIDIA (R) Cuda compiler driver
Cuda compilation tools, release 11.1, V11.1.105
...
```

**3. 示例程序**

- 目录：`D:\programs\cuda_samples` 或 `D:\programs\cuda_toolkit\extras\demo_suite`
- `deviceQuery.exe` — GPU 设备信息
- `bandwidthTest.exe` — GPU 带宽

**4. 编程环境**

进行 CUDA 编程需正确配置开发环境。

**5. 其他 GPU 库（如 cuDNN）**

- 解压 cuDNN，将 `bin`、`include`、`lib` 复制到 CUDA 安装目录（如 `D:\programs\cuda_toolkit`）
- PATH 添加 `include`、`lib`、`libnvvp`
- PyCharm 终端：`pip install cupy-cuda-11x` 使用 CuPy

**6. 控制面板**

- 驱动版本、CUDA 核心数等

**7. 其他**

- 下载对应 CUDA、配置环境变量、安装 cuDNN
- AMD 显卡可通过转换层支持部分 CUDA 生态

## conda 管理 CUDA

```bash
# 创建 conda 环境后
conda install cudatoolkit==12.6 -c nvidia
conda install pytorch==2.3.1 torchvision==0.18.1 -c pytorch -c nvidia
conda install cuda-nvcc          # 不装会调用系统 CUDA
# 报错时：
conda install cuda-nvcc -c conda-forge
```

## 答疑解惑

### 判断 torch / torchvision 版本

```bash
conda list
python
>>> import torch
>>> c = torch.ones((3, 1))
>>> c = c.cuda(0)   # 挪到 GPU
```
