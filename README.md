# SYPhysics

一个以星空为主题的交互式物理模拟器合集，纯前端实现（HTML + CSS + 原生 JavaScript），无需构建工具或后端服务，打开浏览器即可运行。

## 功能特性

### 主页 (`index.html`)

- 星空 / 星云 / 星座背景，带鼠标粒子跟随效果
- 玻璃态（Glassmorphism）模拟器卡片网格
- 背景音乐与悬停 / 点击音效
- **PIN 解锁系统**：每个模拟器卡片默认锁定，点击锁图标输入 6 位 PIN 后解锁；解锁后可点击卡片进入对应模拟器，也可再次锁定

### 模拟器

| 模拟器 | 路径 | 状态 | 简介 |
| --- | --- | --- | --- |
| 1D Collisions | `simulators/collisions-in-One-Dimension.html` | 可用 | 一维弹性 / 非弹性碰撞 |
| Orbital Motion | `simulators/orbit/orbital-motion.html` | 可用 | 万有引力与轨道运动 |
| Charging | `simulators/charging/charging.html` | 占位 | 正负电荷（目前仅有场景与返回按钮） |

#### 1D Collisions — 一维碰撞

- 两个小球（默认质量 1.00 与 8.00）在一维轨道上运动
- 支持 Manual / Auto 两种模式切换
- 可调参数：发射速度、恢复系数 `e`（0 = 完全非弹性碰撞，1 = 完全弹性碰撞）
- 拖动球上方的质量标签可修改质量（支持双击直接输入）
- 实时显示两球动能、总动能、两球动量、总动量及对应条形图
- 碰撞后可用时间轴拖动回放 / 定位到任意时刻
- 播放速度调节、重置、碰撞音效

#### Orbital Motion — 轨道运动

- 可调参数：初始距离（100–400 km）、初始速度（1–15 km/s）、中心天体质量（100–5000 M☉）
- 一键发射卫星 / 重置环境
- 实时计算并显示轨道速度、逃逸速度，以及轨道状态（Bound Orbit / Unbound Escape）
- 可切换显示力矢量
- 支持画布缩放

#### Charging — 充电（开发中）

- 目前为占位页面：包含天空、太阳、云朵、草地等场景动画与返回主页按钮

## 项目结构

```
SYPhysics/
├── index.html                              # 主页
├── icon/
│   └── icon.png                            # 网站图标
├── media/
│   ├── Background_01.mp3                   # 背景音乐
│   ├── Select_01.mp3                       # 选择音效
│   └── Touch_01.mp3                        # 悬停音效
├── simulators/
│   ├── collisions-in-One-Dimension.html    # 1D 碰撞模拟器
│   ├── orbit/
│   │   └── orbital-motion.html             # 轨道运动模拟器
│   └── charging/
│       └── charging.html                   # 充电模拟器（占位）
├── UPDATE.txt                              # 更新日志
└── README.md
```

## 快速开始

直接在浏览器中打开 `index.html` 即可。由于使用了相对路径加载音频，建议通过本地静态服务器访问：

```bash
# 在项目根目录执行
python3 -m http.server 8000
```

然后访问 <http://localhost:8000>。

> 浏览器通常会阻止页面自动播放音频，首次点击或与页面交互后背景音乐才会响起。

## 技术栈

- HTML5 Canvas
- CSS3（动画、渐变、backdrop-filter 玻璃态效果）
- 原生 JavaScript（无第三方依赖）
- Google Fonts（Cinzel / Rajdhani，需联网加载）

## 更新日志

见 [UPDATE.txt](UPDATE.txt)。

## License

本项目未指定开源协议，转载请注明出处。
