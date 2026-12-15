# photon

> 归属：[游戏引擎](./游戏引擎.md)

## 速览 · 网络同步分类

| 大类 | 子类 | 特点 |
|------|------|------|
| 状态网络同步 | 权威快照 | 服务器重运算，统一维护世界状态；「重服务器轻客户端」 |
| 状态网络同步 | 状态复制同步 | 客户端各自维护状态更新；「客户端主动性较强」 |
| 确定性网络同步（帧同步） | 确定性锁步 | 等所有数据到达才处理 Tick；单链流水线，环节高依赖 |
| 确定性网络同步 | 确定性回滚 | 预测 Tick，真实输入到达后回滚重算；多链并行 |

## 速览 · Photon 产品

| 产品 | 同步方案 | 备注 |
|------|----------|------|
| PUN | Photon Unity Networking | — |
| Photon Fusion | 状态同步 | 预测和回滚，增量快照；半开源不免费 |
| Photon Quantum | 确定性回滚 | 录像和回放；半开源较贵 |
| Photon Voice | 语音 | 私有云测试包 |

## 说明 · 网络同步

参考：[网络同步](https://zhuanlan.zhihu.com/p/565875153) · [381445790](https://zhuanlan.zhihu.com/p/381445790) · [choudan8888](https://blog.csdn.net/choudan8888/article/details/118414664)

### 状态网络同步（State Network Synchronization）

**快照流派 — 权威快照（Authoritative Snapshot）**

- 由服务器处理大量运算，统一维护世界的同步状态和一致性，甚至每个玩家的视角可见性渲染等，客户端的计算和权力较小。「重服务器轻客户端」

**状态流派 — 状态复制同步（State Replication Synchronization）**

- 客户端各自维护状态更新的同步过程。「客户端主动性较强」

### 确定性网络同步（Deterministic Network Synchronization）— 帧同步

**确定性锁步（Deterministic LockStep）**

- 在所有数据都到达前，什么都不做；客户端发送自己的角色输入，然后等待其他玩家（Remote Input）的输入，然后再处理游戏 Tick
- {方案1} `[ 本地帧操作 => 服务器 => 远程所有帧操作回包 => 逻辑层 => EventMgr => 表现层 ]`
- {方案2} 逻辑层：`[ 本地帧操作 => 服务器 => 远程所有帧操作回包 => 逻辑层 ]` 表现层：`[ 表现层 =(查寻)> 逻辑层 ]`
- 架构流程是**单链流水线线性式结构**，环节间相互高依赖，有一个环节断连和延迟都会影响后面；{方案2} 可缓解延迟反馈感受

**基本锁步（Basic LockStep）**

- 必须等待数据传输；所有客户端在下一个时间点发生之前完全完成游戏时间和传输

**输入延迟锁步（Lockstep with Input Delay）**

- 输入被传输，并在使用前缓冲 3 个 Tick；数据有时间传输，不再需要等待，游戏可按尽可能快的 Tick 率运行；只要输入在预定运行时间之前到达，不必进入等待

**其他锁步（Lockstep IDK）**

**确定性回滚（Deterministic RollBack）**

- 游戏使用对输入的预测处理 Tick；真实输入到达后，回滚到预测开始时，结合真实输入与当前数据重新计算
- 玩家 1：`[ 本地帧操作 => 逻辑层先行计算 => 表现层先行计算 ]` → `[ 本地帧操作 => 服务器 => 远程帧操作回包 => 帧号比较与回滚逻辑帧 => 回滚表现层再更新 ]`
- 玩家 n：同上
- 架构流程是**多链并行结构**
- 减少体验反馈延迟，减少本地玩家输入延迟；代价是看到可能完全错误的预测状态，以及回滚更新
- 为减少错误预测，可将回滚与输入延迟结合

**回滚如何实现？**

- 存储所有历史帧操作，从第 0 帧算到目标帧号
- 存储游戏状态，内存拷贝和跳转到目标帧号

**回滚触发和纠错**

（见专题文章）

### 其它联机框架

- **Mirror**：https://github.com/vis2k/Mirror
- **Unity NetCode**：https://docs-multiplayer.unity3d.com
- **DarkRift2**：https://www.darkriftnetworking.com/

## 说明 · Photon

- 官网：[photonengine.com](https://www.photonengine.com/zh-cn)
- 自建**公有云 Photon Server**：[photon.devops.tellhowxr.com](http://photon.devops.tellhowxr.com)

**Photon Voice 测试包（私有云）：**

- PC：http://172.16.122.16/archive/VRWorld/Hsu/Default/Windows/VRDE_TD_1.7_04071.zip
- Oculus：http://172.16.122.16/archive/VRWorld/Hsu/F87VR/Android/VRF8_TD_1.7_04071.apk
- Pico：http://172.16.122.16/archive/VRWorld/Hsu/PicoVR/Android/VRPI_TD_0.1_04071.apk
- Qiyu：http://172.16.122.16/archive/VRWorld/Hsu/QiyuVR/Android/VRQI_TD_0.1_04071.apk

- photon 账号
- 客户端连 photon：https://www.jianshu.com/p/a59b75469c95
- 一体机连接 Profiler：`adb forward tcp:34999 localabstract:Unity-包名`

**Photon Fusion（状态同步）**

- 预测和回滚，增量快照状态同步
- 半开源不免费；较完善的增量快照状态同步方案

**Photon Quantum（确定性回滚）**

- 录像和回放
- 半开源挺贵；较完善的确定性回滚同步方案

**photon 语音改造**

- 独立 pvoice 语音服务器
- 支持动态变化云或自建云
- 支持人数控制等
