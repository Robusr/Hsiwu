<p align="center">
  <img src="./media/photos/project/front_view.png" alt="Hsiwu — 仿生蝙蝠扑翼机器人前视图" width="800"/>
</p>

<h1 align="center">Hsiwu</h1>

<p align="center">
  <strong>无MCU纯模拟三段仿生蝙蝠扑翼系统</strong>
  <br>
  3 个独立可调的模拟通道 · 6 个镜像执行器
</p>

<p align="center">
  <a href="./LICENSE.md"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/SolidWorks-2025-e63946?logo=dassault-systemes&logoColor=white" alt="SolidWorks 2025">
  <img src="https://img.shields.io/badge/Altium_Designer-2025-00a0e3?logo=altium-designer&logoColor=white" alt="Altium Designer 2025">
  <img src="https://img.shields.io/badge/Make-FDM_3D_打印-f57c00" alt="FDM 3D打印">
  <img src="https://img.shields.io/badge/控制-纯模拟-f0c040" alt="纯模拟控制">
  <br>
  <a href="./README.md">English</a> | <a href="./README.zh-CN.md">中文版本</a> | <a href="./README.fr.md">Français</a>
</p>

---

<p align="center">
  <img src="./media/figures/system_overview.png" alt="Hsiwu 系统总览" width="100%"/>
  <br>
  <em><strong>图 1 — 系统总览。</strong>（a）机械架构：两侧机翼、每侧三段、六个镜像执行器；当前样机为无翼膜的骨架式连杆机构。（b）模拟控制与电源链：单路 3.7 V → 5.0 V 升压轨为三路自由运行的 NE555、74HC04 反相器和三片 L293D 双 H 桥供电；每片驱动器驱动一对镜像电机。（c）时序与台架验证：约 4.8 Hz、208 ms 周期、约 67% 占空比，并具有互补输出。台架检查确认了 5 V 轨与通道振荡；完整扑动和升力尚未测量。</em>
</p>

## 一览

| 参数 | 数值 |
|---|---|
| 电源输入 | 3.7 V 单节锂电池（1S） |
| 电机供电 | MT3608 升压至 5.0 V（V<sub>out</sub> ≈ 4.96 V） |
| 控制 | 3× NE555 多谐振荡 → 74HC04 → 3× L293D |
| 执行器 | 6× 减速空心杯电机（每侧 3 个） |
| 独立通道 | 3 个；每个驱动一对镜像电机 |
| 设计工作点 | f ≈ 4.8 Hz，T ≈ 208 ms，占空比 ≈ 67% |
| PCB | 19 × 80 mm，2 层，异形轮廓 |
| MCU / 固件 | 无 |
| 样机状态 | 已完成台架测试；尚无翼膜，也未做飞行/升力测试 |

---

## 名称由来

<p align="center">
  <img src="./media/photos/hsiwu/hsiwu.png" alt="西木——成龙历险记中的天之恶魔" width="300"/>
  <br>
  <em><strong>Hsi Wu</strong>（西木），<strong>《成龙历险记》</strong>中的天之恶魔。</em>
</p>

本项目名称 **Hsiwu** 来源于《成龙历险记》中的蝙蝠形态**天之恶魔**——**Hsi Wu**（西木）。恰如其名：正如西木以分段变形之翼主宰天空，本样机复现了蝙蝠翼的分段关节运动——目前是机械骨架，翼膜集成仍待完成。

> 西木角色图像仅作为命名参考使用；相关权利归原权利人所有。

---

## 项目简介

**Hsiwu** 是一款仿生蝙蝠扑翼样机。与传统单段刚性机翼不同，它将每侧机翼分为三个独立驱动的段落——**前缘段**、**中段**和**后缘段**——每段各配一台减速空心杯电机。两侧机翼互为镜像，因此 6 台电机由 3 个独立的模拟通道驱动。

运动学参考对象为 *Rhinolophus luctus*（woolly horseshoe bat）以及齐津浩、张卫平《仿生蝙蝠飞行器的设计制造》（2020）中的样机工作。该论文的曲柄摇杆四连杆机构在本项目中作为**运动学基准**保留；但实际样机将每台电机与丝杠相连，由螺母推动分段连杆，并由 H 桥在每个半周期换向。这一差异已在**图 5** 中明确展示，正式发布前应以 `final_assembly.SLDASM` 核对。

控制架构刻意采用**无 MCU**方案：三片 NE555 多谐振荡器设定扑动节律，74HC04 提供互补相位，三片 L293D 双 H 桥驱动 6 台电机。电源为单节 3.7 V 锂电池，经 MT3608 升压至 5.0 V。系统不使用微控制器、固件或可编程逻辑。

**当前状态。** 电子系统和机构已完成搭建与台架测试；样机尚未安装翼膜，质量、翼展、扑动角、升力和飞行均未测量。参考论文中的 205 mm 翼展、17.81 g 质量、70° 扑动角、10 Hz 扑动频率和 0.16 N 升力均为**参考文献数据，不是本样机的性能声明**。

---

## 核心特性

- **3 个独立可调的模拟通道** —— 三片 NE555 多谐振荡器设定节律；每个通道配独立 100 kΩ 微调电位器，可调频率与相位。
- **6 个镜像执行器** —— 每侧三段，每段一台减速空心杯电机；每片 L293D 双 H 桥驱动一对镜像电机（M1/M2、M3/M4、M5/M6）。
- **纯模拟控制** —— 仅使用 NE555 定时、74HC04 反相和 L293D H 桥；无 MCU、无固件。
- **单路 5 V 供电** —— 3.7 V 锂电池经 MT3608 升压至 5.0 V；同一路电源同时供逻辑 IC 和电机驱动器使用。没有 LDO，1.0 版也没有防反接保护。
- **定制异形 PCB** —— 19 × 80 mm、2 层板，轮廓贴合中央支撑；附带 Gerber、BOM 和贴片文件。
- **模块化机械设计** —— SolidWorks 源文件、14 个可打印结构件、6 种连杆和标准 M2/M3 紧固件。
- **明确区分参考与实物** —— 参考文献的曲柄摇杆与样机的丝杠链在图 5 中并排给出，而不是混为一谈。

---

## 系统架构

### 1. 模拟控制与电源链

<p align="center">
  <img src="./media/figures/electronics_architecture.png" alt="Hsiwu 电子架构" width="100%"/>
  <br>
  <em><strong>图 2 — 电子架构（1.0 版）。</strong>左：电源路径。3.7 V 单节锂电池经 XH-2A 连接器（U9）和开关 SW2 进入；MT3608（U4）使用 L1 = 10 µH、D1 = SS34、C1/C2 = 22 µF 以及 16 kΩ/2.2 kΩ 反馈分压，将电压升到 5.0 V。D1 是升压整流二极管，不是防反接二极管。右：三个自由运行的通道。每片 NE555（U6–U8，SOIC-8）驱动一个 74HC04 门（U5，SOIC-14）和一片 L293D（U1–U3，L293DD，SOP-20）。每片 L293D 的两个 H 桥都用满，驱动一对镜像电机。设计工作点为 f ≈ 4.8 Hz，占空比 ≈ 67%。</em>
</p>

| 模块 | 器件（1.0 版） | 功能 |
|---|---|---|
| **电池输入** | U9 XH-2A、SW2 | 3.7 V 单节锂电池输入与总开关 |
| **升压** | U4 MT3608、L1 10 µH、D1 SS34、C1/C2 22 µF、R1 16 kΩ / R2 2.2 kΩ | 3.7 V → 5.0 V；V<sub>out</sub> ≈ 4.96 V |
| **时序** | U6–U8 NE555DR（SOIC-8）；R3/R5/R7 = 10 kΩ；R4/R10/R11 = 100 kΩ 微调；C3/C5/C7 = 10 µF | 三路约 4.8 Hz 的多谐振荡 |
| **相位反相** | U5 74HC04D（SOIC-14），使用 3 个门 | 互补输出 /SA、/SB、/SC |
| **电机驱动** | U1–U3 L293DD013TR（SOP-20），每片 2 个 H 桥 | 6 台电机，镜像成对 |
| **指示** | LED1 + R6 1 kΩ，接 5 V 轨 | 电源指示 |

**关键公式**（NE555 多谐振荡）：

```
f = 1.44 / ((R_A + 2R_B) · C)
duty = (R_A + R_B) / (R_A + 2R_B)
```

在设计工作点 R<sub>A</sub> ≈ 10 kΩ（100 kΩ 微调电位器调到约 10 kΩ）、R<sub>B</sub> = 10 kΩ、C = 10 µF 时，f ≈ 4.8 Hz，占空比 ≈ 67%；周期约 208 ms，其中 t<sub>H</sub> ≈ 139 ms、t<sub>L</sub> ≈ 69 ms。微调范围大约对应 1.2–7.2 Hz。

**通道映射。**

| 通道 | NE555 | 微调 | L293D | 电机网络 |
|---|---|---|---|---|
| A | U6 | R10 | U1 | M1 / M2 |
| B | U7 | R4 | U2 | M3 / M4 |
| C | U8 | R11 | U3 | M5 / M6 |

三个通道共用 5 V 轨，但**没有硬同步**。上电时它们彼此接近，随后会因器件容差漂移；可用 R4/R10/R11 调整频率与相位。电机与具体段落的对应关系由线束决定；接线前请对照 PCB 丝印确认 M1–M6 的配对。

> **版本说明。**D1 是升压整流二极管；1.0 版输入路径没有防反接保护。74HC04 的三个未用输入（4A/5A/6A，引脚 9/11/13）在当前板上悬空；后续版本应加下拉或接地。

<p align="center">
  <img src="./media/photos/project/PCB_Base_doc.png" alt="原始 EasyEDA 原理图" width="700"/>
  <br>
  <em><strong>图 2 的原始原理图（EasyEDA）。</strong>即用于推导上图的原始 EasyEDA 原理图。完整 PDF 见 <a href="./electronics/PCB_Base.pdf">electronics/PCB_Base.pdf</a>。</em>
</p>

### 2. 时序与相位关系

<p align="center">
  <img src="./media/figures/signal_timing.png" alt="Hsiwu 通道时序" width="100%"/>
  <br>
  <em><strong>图 3 — 通道时序与相位。</strong>设计工作点下三路 NE555 输出（SA、SB、SC）及其经 74HC04 反相后的互补输出（MA、MB、MC）。高电平时间约 139 ms，低电平约 69 ms，周期 208 ms，占空比约 67%。图中相位差为示意：三个通道自由运行，没有硬同步。每个通道驱动一对镜像电机。</em>
</p>

H 桥由互补信号驱动：SA 为高、/SA 为低时电机正转；SA 为低、/SA 为高时电机反转。因此电机以与定时器相同的约 4.8 Hz 节律往复。67% 的占空比意味着正、反行程有意不对称；可通过改变 R<sub>A</sub> 并在一定范围内调整 RC 网络来调节机翼运动。

### 3. PCB 设计

<p align="center">
  <img src="./media/photos/project/PCB_3d_top.png" alt="PCB 三维渲染" width="32%"/>
  <img src="./media/photos/project/PCB_top.png" alt="PCB 顶层" width="32%"/>
  <img src="./media/photos/project/PCB_bottom.png" alt="PCB 底层" width="32%"/>
  <br>
  <em><strong>图 4a–4c — PCB 设计视图。</strong>左：19 × 80 mm 定制板的三维渲染。中、右：顶层与底层铜皮及丝印。板外形贴合内部框架；板上设有 5 个 2 mm 安装孔。</em>
</p>

<details>
<summary><strong>裸铜走线与制造文件</strong></summary>

<p align="center">
  <img src="./media/photos/project/PCB_raw_top.png" alt="顶层裸铜走线" width="45%"/>
  <img src="./media/photos/project/PCB_raw_bottom.png" alt="底层裸铜走线" width="45%"/>
  <br>
  <em>图 4d–4e — 去填充后的顶层与底层裸铜走线。</em>
</p>

- Gerber：[`electronics/output/gerber/`](electronics/output/gerber/)
- BOM：[`electronics/output/bom/PCB_Base_BOM.xlsx`](electronics/output/bom/PCB_Base_BOM.xlsx)
- 贴片文件：[`electronics/output/pick_and_place/PCB_BASE.csv`](electronics/output/pick_and_place/PCB_BASE.csv)
- 原理图 PDF：[`electronics/PCB_Base.pdf`](electronics/PCB_Base.pdf)
- EasyEDA 源文件：[`electronics/source/JLC/PCB_Base.eprj2`](electronics/source/JLC/PCB_Base.eprj2)
- Altium 源文件：[`electronics/source/Altium Designer/`](electronics/source/Altium%20Designer/)

</details>

### 4. 机械结构

<p align="center">
  <img src="./media/figures/wing_drive.png" alt="机翼驱动与分段关节" width="100%"/>
  <br>
  <em><strong>图 5 — 机翼驱动与分段关节。</strong>（a）单侧机翼包含三个独立驱动的段落（L、M、T）和三台减速空心杯电机；另一侧为镜像，合计 6 个执行器。（b）参考文献的曲柄摇杆：连续旋转的曲柄驱动连杆与摇杆。（c）实际样机：每台电机与丝杠（P = 0.4 mm）相连，螺母平移并推动分段连杆，H 桥在每个半周期使电机换向。70° 行程为参考目标，尚未在本样机上测量。</em>
</p>

机械设计每侧包含前缘、中段、后缘三种段落，各自铰接在机体上并独立驱动。装配体包含 14 个可打印结构件、6 种连杆和 M2/M3 紧固件。当前样机是**骨架式连杆**：尚未安装翼膜，因此展示的是关节运动，而非气动功能。

参考文献的曲柄摇杆仅作为基准保留，不代表实际样机机构。实际连杆以 CAD 装配体 `final_assembly.SLDASM` 为准；图 5c 是根据 CAD 渲染和台架照片得到的实物解释。

<p align="center">
  <img src="./media/photos/project/colored_version.png" alt="完整装配渲染" width="70%"/>
  <br>
  <em><strong>图 6a — 完整装配渲染。</strong>双侧框架、6 台电机、丝杠、连杆与定制 PCB 的最终装配状态。</em>
</p>

<p align="center">
  <img src="./media/photos/project/top_view.png" alt="俯视图" width="45%"/>
  <img src="./media/photos/project/line_drawing.png" alt="等轴测线框" width="45%"/>
  <br>
  <em><strong>图 6b–6c — 机械视图。</strong>左：俯视图，可见电机布置与连杆走向。右：等轴测线框，展示完整运动学骨架。</em>
</p>

<p align="center">
  <img src="./media/photos/project/screw_movement.gif" alt="丝杠运动动画" width="600"/>
  <br>
  <em><strong>动画 1 — 丝杠运动。</strong>电机旋转丝杠，螺母直线移动并推动分段连杆；H 桥在每个半周期使电机换向。MP4：<a href="./media/videos/screw_movement.mp4">screw_movement.mp4</a>。</em>
</p>

### 5. 参考文献运动学

以下四幅图引自齐津浩、张卫平（2020），作为本项目的运动学与受力分析参考。它们展示论文中的曲柄摇杆、连杆尺寸、剪式机构和腿部/传动分析，**不是**实际样机；实际样机的丝杠链见图 5。

<p align="center">
  <img src="./media/photos/reference/figure1.png" alt="参考文献曲柄摇杆" width="45%"/>
  <img src="./media/photos/reference/figure2.png" alt="参考文献连杆尺寸" width="45%"/>
  <br>
  <img src="./media/photos/reference/figure3.png" alt="参考文献剪式机构" width="45%"/>
  <img src="./media/photos/reference/figure4.png" alt="参考文献腿部机构" width="45%"/>
  <br>
  <em><strong>图 7a–7d — 参考文献运动学（Qi & Zhang, 2020）。</strong>论文的曲柄摇杆、尺寸化连杆、丝杠/剪式伸缩机构和腿部/传动分析。这些图仅用于学术参考；相关权利归原作者与出版方所有。论文 PDF 见 <a href="./media/photos/reference/%E4%BB%BF%E7%94%9F%E8%9D%99%E8%9D%A0%E9%A3%9E%E8%A1%8C%E5%99%A8%E7%9A%84%E8%AE%BE%E8%AE%A1%E5%88%B6%E9%80%A0_%E9%BD%90%E6%B4%A5%E6%B5%A9.pdf">media/photos/reference/仿生蝙蝠飞行器的设计制造_齐津浩.pdf</a>。</em>
</p>

---

## 仓库结构

```
HSIWU/
├── electronics/                 # PCB 设计文件
│   ├── source/                  #   EasyEDA 工程 (.eprj2) + Altium 源文件
│   └── output/                  #   Gerber、BOM、贴片文件、原理图 PDF
├── mechanical/                  # 三维 CAD 模型（SolidWorks）
│   ├── source/                  #   原生 SLDPRT/SLDASM 文件
│   └── output/                  #   STEP（3D 打印）、STL（连杆/激光切割源）
├── docs/                        # 技术文档
│   ├── en/                      #   英文：工作原理、机械设计、装配指南
│   └── zh-CN/                   #   中文文档
├── BOM/                         # PCB 物料清单 (.xlsx)
├── media/
│   ├── figures/                 #   重绘的 README 图表（SVG + PNG）
│   ├── photos/                  #   渲染图、PCB 视图、参考文献图、测试照片
│   └── videos/                  #   演示视频
├── .github/                     # 社区文件与 Issue 模板
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CONTRIBUTING.zh-CN.md
├── LICENSE.md
├── README.md
├── README.zh-CN.md
└── README.fr.md
```

---

## 物料清单

完整的 PCB BOM 见 [`BOM/PCB_Base_BOM.xlsx`](BOM/PCB_Base_BOM.xlsx)；同一文件也导出到 [`electronics/output/bom/`](electronics/output/bom/)。主要 PCB 器件如下：

| 位号 | 器件 | 封装 | 数量 | 说明 |
|---|---|---|---|---|
| U1–U3 | L293DD013TR | SOP-20 | 3 | 双 H 桥；每片驱动两台电机 |
| U4 | MT3608 | SOT-23-6 | 1 | 3.7 V → 5.0 V 升压 |
| U5 | 74HC04D | SOIC-14 | 1 | 六反相器；使用 3 个门 |
| U6–U8 | NE555DR | SOIC-8 | 3 | 多谐振荡定时器 |
| U9 | XH-2A（P2.50） | 通孔 2-pin | 1 | 电池输入 |
| C1, C2 | 22 µF | 0805 | 2 | 升压输入/输出 |
| C3, C5, C7 | 10 µF | SMD 电解 | 3 | 555 定时电容 |
| C4, C6, C8 | 100 nF | 0805 | 3 | VCC 去耦 |
| R1 / R2 | 16 kΩ / 2.2 kΩ | 0805 | 1 / 1 | 反馈分压 |
| R3, R5, R7 | 10 kΩ | 0805 | 3 | 555 R<sub>B</sub> |
| R4, R10, R11 | 100 kΩ 微调 | SMD 电位器 | 3 | 555 R<sub>A</sub> |
| R6 | 1 kΩ | 0805 | 1 | LED 限流 |
| D1 | SS34 | SMC | 1 | 升压整流 |
| L1 | 10 µH | SMD 7.3 × 6.8 mm | 1 | 升压电感 |
| LED1 | 绿色 | 0805 | 1 | 电源指示 |
| SW2 | SS12D07VG4 | 通孔滑动开关 | 1 | 电源开关 |

**不在 PCB BOM 中的机械/系统件：**6 台减速空心杯电机、6 根丝杠（P = 0.4 mm）、微型轴承、M2/M3 螺丝与锁紧螺母、3.7 V 锂电池、电机线以及翼膜（当前样机未安装）。完整机械 BOM 仍待补充。

---

## 复现步骤

<p align="center">
  <img src="./media/figures/replication_workflow.png" alt="复现流程" width="100%"/>
  <br>
  <em><strong>图 8 — 复现流程。</strong>制板、SMT 装配、打印/切割结构、机械装配、上电调校。每一步都有可测量的检查点；上一检查点未通过前不要继续。</em>
</p>

### 1. 电子

1. 用 [`electronics/output/gerber/`](electronics/output/gerber/) 制板，或从 [`electronics/source/JLC/`](electronics/source/JLC/) 的 EasyEDA 工程重新导出。
2. 按封装表放置 IC：**U1–U3 = L293DD（SOP-20）**、**U6–U8 = NE555DR（SOIC-8）**、**U5 = 74HC04（SOIC-14）**、**U4 = MT3608（SOT-23-6）**、**U9 = XH-2A**。这是 1.0 版的权威映射；旧装配说明中把 U1–U3 写成 NE555、把 U6–U8 写成 L293D 的说法是错误的。
3. 上电前检查 5 V 轨是否短路，并确认 D1 方向。
4. 先用**限流电源**给板子上电。输入设为 3.7–3.8 V，限流设低一些（例如 100 mA）。绿色 LED 应点亮，5 V 轨应约为 4.9–5.0 V。

> **极性：**1.0 版没有防反接保护。连接锂电池前务必确认极性。

### 2. 机械

1. 从 [`mechanical/output/3dp/`](mechanical/output/3dp/) 打印 14 个结构件（STEP）。推荐 0.2 mm 层高、0.4 mm 喷嘴、3 圈外壁、20–30% 填充、无需支撑。
2. 从 [`mechanical/source/rods/`](mechanical/source/rods/) 打印 6 种连杆（每种 6 件，共 36 件），或用 2–3 mm 亚克力/胶合板切割。 [`mechanical/output/laser/`](mechanical/output/laser/) 中的 STL 是几何源；激光切割机通常需要 DXF/SVG，切割前请先转换轮廓。
3. 将微型轴承压入座孔，先干装框架和连杆，确认所有运动副在全行程内自由，再安装电机。
4. 安装 6 台电机，装上 2-to-3 联轴器和丝杠，手动确认每个连杆都能顺畅走完全行程。

### 3. 装配与接线

1. 将 PCB 固定在中央支撑的支柱上。
2. 板上唯一的 XH-2A（U9）是**电池输入**。电机接到板上的 M1–M6 电机焊盘；焊接前请对照 PCB 丝印确认焊盘配对。不要沿用旧说明中“多个 XH-2A 电机接口”的描述。
3. 让电机线远离丝杠和铰链线，用线夹或扎带固定。
4. 用泡棉胶和绑带将锂电池固定在底部。

### 4. 上电与调校

1. 将机构放在柔软表面上，用限流电源上电。
2. 确认 LED、5 V 轨，以及每片 NE555 输出端约 4.8 Hz 的方波。
3. 确认每个通道都有互补的 74HC04 输出。
4. 调节 R4/R10/R11 设定三个通道的频率。通道自由运行，没有硬同步。
5. 空载确认 6 台电机都有响应，每个段落在不卡滞的情况下走完全行程。

---

## 台架验证

<p align="center">
  <img src="./media/photos/project/test1.JPG" alt="台架装配" width="32%"/>
  <img src="./media/photos/project/test2.JPG" alt="示波器测试" width="32%"/>
  <img src="./media/photos/project/test3.JPG" alt="PCB 焊接" width="32%"/>
  <br>
  <em><strong>图 9a–9c — 台架装配与测试。</strong>左：第三只手工具夹持的部分装配框架。中：Tektronix TDS1001B-SC 探测模拟板；电源显示 3.8 V、0.05 A。右：手工焊接的 SMT 板。示波器确认通道振荡；该电流读数不是满载测量，也未报告推力或飞行数据。</em>
</p>

**台架已确认：**3.7 V 输入与 5 V 轨、电源 LED、NE555 输出端的方波振荡、74HC04 互补输出，以及各通道的电机响应。

**尚未验证：**翼膜集成、扑动角、翼展、整机质量、静推力与飞行。参考文献的 205 mm / 17.81 g / 70° / 0.16 N 不是本样机的测量值。

---

## 设计规格

| 参数 | 本样机（1.0 版） | 参考文献（Qi & Zhang, 2020） |
|---|---|---|
| 电源输入 | 3.7 V 单节锂电池 | 3.7 V |
| 电机供电 | MT3608 升压至 5.0 V（≈ 4.96 V） | — |
| 控制 | 3× NE555 + 74HC04 + 3× L293D | — |
| 电机 | 6× 减速空心杯（型号待定） | ZWPD006006-26 |
| 独立通道 | 3 个；镜像成对 | — |
| 扑动频率 | 设计工作点约 4.8 Hz；台架观察到振荡 | 约 10 Hz |
| 周期 / 占空比 | 208 ms / ≈ 67% | — |
| 扑动角 | 目标 70°；尚未测量 | 70° |
| 翼展 | 未测量 | 205 mm |
| 整机质量 | 未测量 | 17.81 g |
| 升力 | 未测量 | ≈ 0.16 N |
| PCB | 19 × 80 mm，2 层 | — |
| MCU / 固件 | 无 | — |

---

## 已知限制与路线图

- **无翼膜、无飞行测试。** 当前样机是骨架式扑动机构。翼膜材料、连接方式、张力调节以及飞行/升力测试是下一步的主要工作。
- **无防反接保护。** 实际使用前应在电池路径加入 P-MOSFET 或串联肖特基二极管。
- **74HC04 未用输入悬空。** 1.0 版三个未用门（4A/5A/6A）未连接；应接地或加下拉。
- **NE555 与 74HC04 的电平裕量。** 5 V 供电的双极型 NE555 高电平约为 3.3 V，而 5 V 的 74HC04 规定 V<sub>IH</sub> ≈ 3.5 V。台架样机可以工作，但裕量偏小；后续可考虑 74HCT04、CMOS 555 或提高定时器供电轨。
- **机械 BOM 与型号。** PCB BOM 已完整；电机、丝杠、轴承、紧固件和翼膜仍需供应商型号与数量。
- **机构文档。** 参考文献的曲柄摇杆与实际丝杠链需对照 `final_assembly.SLDASM` 进一步核实；当前图为实物解释。
- **性能数据。** 质量、翼展、扑动角、推力和飞行均未测量。在声称气动性能之前，应补充整机视频和静推力测试。
- **文档滞后。** `docs/` 中的工作原理与装配指南仍含旧的 7.35 V/LDO 与封装/引脚说法；1.0 版请以本 README、图 2 和本文接线说明为准。

---

## 文档

- [工作原理](docs/zh-CN/theory_of_operation.md) — 电源、NE555 定时、74HC04 反相、L293D 驱动。
- [机械设计](docs/zh-CN/mechanical_design.md) — 连杆运动学、丝杠、框架与制造。
- [装配指南](docs/zh-CN/assembly_guide.md) — 焊接、上电检查、机械装配与调校。
- [English documentation](docs/en/index.md) — theory, mechanical design, assembly guide.
- [CHANGELOG](CHANGELOG.md) — 版本历史。
- [CONTRIBUTING](CONTRIBUTING.zh-CN.md) — 贡献指南。
- [Version française](README.fr.md) — 法语项目概览。
- **重绘图表源文件（SVG）：** [图 1](media/figures/system_overview.svg) · [图 2](media/figures/electronics_architecture.svg) · [图 3](media/figures/signal_timing.svg) · [图 5](media/figures/wing_drive.svg) · [图 8](media/figures/replication_workflow.svg)。

> `media/figures/` 中的重绘图为可编辑 SVG，并附 2400 px PNG 预览。SVG 文本为活动文本（Helvetica/Arial），可在 Illustrator、Inkscape 或 draw.io 中编辑。

---

## 许可证

本项目采用 [MIT License](LICENSE.md)。MIT 授权仅覆盖本仓库中的原创项目文件，**不覆盖**第三方参考文献、其插图以及西木角色图像；这些内容的权利归各自权利人所有，仅用于学术/命名参考。若复用本设计，欢迎致谢，但并非许可证要求。

---

## 致谢

- **参考文献** — 齐津浩、张卫平，《仿生蝙蝠飞行器的设计制造》，《机械设计与研究》第 36 卷第 5 期（2020），第 38–43 页。论文提供了蝙蝠飞行运动学、四连杆、剪式机构和样机验证方法，是本项目的理论基础。
- **命名灵感** — 《成龙历险记》中的天之恶魔西木（Hsi Wu）。
- **工具** — SolidWorks、EasyEDA/LCEDA、Altium Designer、Tektronix TDS1001B-SC。
- **启发** — FESTO BionicOpter、Bat Bot B2（Caltech/UIUC），以及蝙蝠飞行生物力学文献（Swartz、Tian、Wolf 等）。
