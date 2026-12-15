# pytorch

## 速览

| 项 | 说明 |
|----|------|
| Torch | 原 Lua 科学计算库，FAIR 开发 |
| PyTorch | Python 版，可通过 CUDA 加速 |
| CPU 版 | 无需 CUDA |
| GPU 版 | 需匹配 CUDA，见 [cuda](./cuda.md) |
| Refiners | 基于 PyTorch 的轻量微框架 |

## 说明

### torch / PyTorch

- **Torch**：Lua 科学计算库，含神经网络；Python 普及后衍生 **PyTorch**
- **PyTorch**：Python 科学计算库，可用 CUDA 加速
  - CPU 版深度学习 **不需要** CUDA
  - GPU 版才需安装 CUDA

### Refiners 微框架

- 在基础模型上轻松适配与运行
- 面向公民的 API：自注意力引导、重启采样、T2I 适配器、多级扩散等
- 简化 CLIP 文本编码器与文本反转
- 应用：图像生成、背景去除、上采样等

本地实施：

```bash
git clone git@github.com:finegrain-ai/refiners.git
cd refiners
rye sync --all-features   # 需已安装 Rye
```

### torch、PyTorch、CUDA 的关系

- **CUDA**：GPU 计算能力
- **Torch / PyTorch**：模型开发与训练
- PyTorch 利用 CUDA 并行，训练与推理更高效

安装示例：

```bash
# CPU
conda install pytorch torchvision torchaudio cpuonly -c pytorch

# GPU（CUDA 11.8）
conda install pytorch torchvision torchaudio pytorch-cuda=11.8 -c pytorch -c nvidia
conda install pytorch torchvision torchaudio pytorch-cuda=11.8 -c nvidia
# pytorch / torchvision / torchaudio / cudatoolkit
# 清华 pytorch 源时去掉 -c pytorch

pip install -U "xformers==0.0.22.post7+cu118" --index-url https://download.pytorch.org/whl/cu118
```

过程慢时可用阿里/清华镜像下载 whl，本地 `pip install path/to/torchXXX.whl`。
