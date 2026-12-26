# unity

> 归属：[游戏引擎](./游戏引擎.md)

## 速览 · 服务器计算

| 能力 | 说明 |
|------|------|
| 运算范围 | 技能逻辑、普攻、属性、伤害、移动、AI、检测、碰撞等 |
| 三维碰撞 | 三维空间碰撞计算 |
| 负载均衡 | 支持 |
| 网络 | Reliable UDP、TCP、HTTP、WebSockets；无需考虑 NAT 穿透 |
| 协议 | UDP/TCP，低带宽、超快速序列化 |
| 仿真 | 玩家输入指令即可；仿真代码无 GC，预分配且可重用 |
| 性能 | 极低占用，重放系统，高度重用 |
| 寻路 | A* 寻路，支持 NavMesh 从 Unity 输出到量子引擎 |
| 动画 | 从 Unity 输出 |
| 物理 | 完全确定性 3D 和 2.5D 物理引擎；多线程；Colliders、kinematic bodies、triggers、layers、Raycasts、shape overlaps 等 |
| 组件 | 定制化 DSL |
| 断线重连 | 抽象多人 |
| 数学库 | Q48.16 浮点数、FPVector2、FPMatrix 等 |

## 说明 · 开发环境搭建

- 运行 TS：Unity 没有运行 TS 的环境，需要 **puerts + nodejs**

**Cursor 的 C# + Unity 开发工作流：**

1. 安装 `nromanov.dotrush` 插件
2. 安装 `zlorn.vstuc` 插件
3. 找到 Cursor 安装目录，复制 `Cursor.exe` 为 `Code.exe`
4. Unity 首选项 → 外部工具 → 选择上面复制的 `Code.exe`，完成 Cursor 平替 Code

### client客户端环境
```
https://unity.com/cn/releases/editor/whats-new/6000.3.5f2#installs
     需要安装 il2cpp linux server 这些组件
unityhub://6000.3.5f2/3fa8bc678cb0
```

