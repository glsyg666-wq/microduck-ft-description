# MicroDuck-FT 参数化 SolidWorks 重建与 URDF 描述包

本仓库整理了 **MicroDuck 飞特版（HD-1910 舵机方案，MicroDuck-FT）** 的 SolidWorks 2025 参数化特征重建总装、全套通用 STEP 导出文件、配套曲面零位定位托架与零位支架，以及基于装配体 **配置 2** 导出的 ROS URDF 描述包（`microduck_ft_config2_description`）与核对文档。

相比上游直接导出的高面数参考装配体，本仓库完成了关键结构件的原生特征重建、双舵盘与紧固件配合修订、材料等效密度配置，并通过 SW2URDF 1.6.1 导出并校验了完整的 15 自由度 URDF 模型。

---

## 目录结构

```text
microduck-ft-description/
├── README.md
├── LICENSE                                         # CC BY-NC-SA 4.0 协议与上游致谢
├── microduck_ft_config2_description/               # 导出的 ROS URDF 描述包（可直接用于 ROS / 仿真）
│   ├── CMakeLists.txt
│   ├── package.xml
│   ├── config/
│   │   ├── display.rviz
│   │   └── joint_names_microduck_ft_config2_description.yaml
│   ├── launch/
│   │   ├── display.launch
│   │   └── gazebo.launch
│   ├── meshes/                                     # 16 个米制二进制 STL 网格
│   └── urdf/
│       ├── microduck_ft_config2_description.urdf   # 15 转动关节 + 1 固定根连接
│       └── microduck_ft_config2_description.csv    # 导出连杆惯量与关节明细表
├── cad/
│   ├── assembly/                                   # SolidWorks 2025 重建总装（请保持内部目录名不变）
│   │   ├── MicroDuck-FT_重建总装.SLDASM            # 总装入口（默认核对配置 2）
│   │   ├── MicroDuck_配置2材料.sldmat              # 配置 2 等效材料密度库
│   │   ├── 子装配体/                               # 15 个子装配体（.SLDASM）
│   │   └── 零件/                                   # 41 个零件（.SLDPRT，含摄像头与激光测距模块）
│   ├── step/                                       # 跨平台通用 STEP 模型导出（共 43 个 .step）
│   │   ├── assembly/零件/                          # 41 个整机零件 .step
│   │   └── zero_fixture/                           # 2 个曲面零位托架 .step
│   └── zero_fixture/                               # 零位定位托架与校准支架
│       ├── 01_头颈托架.SLDPRT / .stl
│       ├── 02_躯干与双腿托架.SLDPRT / .stl
│       ├── 0位支架.stp                             # 零位校准支架 STEP 模型
│       ├── 头托曲面预览.png
│       ├── 托架试装预览.png
│       └── 打印与零位使用.txt
└── docs/
    ├── 装配与干涉检查.txt                          # 重建总装配合、修订与静态干涉核查记录
    ├── 零件重建清单.csv                            # 38 项源零件重建状态与双向表面采样偏差清单
    └── 配置2_关节零位与转向核对.html               # 关节零位 SVG 对照与上游三版本交叉核对报告
```

---

## SolidWorks 重建要点

总装入口位于 [`cad/assembly/MicroDuck-FT_重建总装.SLDASM`](cad/assembly/MicroDuck-FT_重建总装.SLDASM)（SolidWorks 2025，含 15 个子装配体、41 个零件文件，全部文件引用均收敛在 `cad/assembly/` 内部）。整套 SolidWorks 装配体体积由上游约 343 MB 精简至约 **37.0 MB**；同时在 [`cad/step/`](cad/step/) 下提供 41 个整机零件与 2 个零位托架的通用 STEP 导出（约 24.1 MB），便于跨 CAD 软件查看或切片加工。

主要结构重建与修订项（初版基准详见证迹文档 [`docs/装配与干涉检查.txt`](docs/装配与干涉检查.txt) 与 [`docs/零件重建清单.csv`](docs/零件重建清单.csv)）：

- **头部/躯干修订与传感器补全（2026-12-09 更新）**：修复 `07_头部下壳` 几何自相交问题，同步更新 `09_面部零件`、`17_左躯干壳`、`28_右躯干壳` 及对应子装配体与总装；补全摄像头与 [`激光测距.SLDPRT`](cad/assembly/零件/激光测距.SLDPRT) 传感器零件及 [`cad/step/`](cad/step/) 全套 STEP 导出。
- **IMX219 160° 广角摄像头升级与头部上壳散热孔（2026-12-13 更新）**：
  - 将摄像头由 77° 更换为 160° M12 广角版本 [`IMX219-160度摄像头.SLDPRT`](cad/assembly/零件/IMX219-160度摄像头.SLDPRT)（25×24 mm PCB，孔距 21×13.5 mm，14×14 mm M12 双耳镜头座，Ø15 mm 前端镜筒，总高约 17.7 mm + 背面 2×M2 固定螺钉头）。
  - 同步适配 [`09_面部零件-FT_参数化.SLDPRT`](cad/assembly/零件/09_面部零件-FT_参数化.SLDPRT)（摄像头四立柱由 3.6 mm 加高至 7.2 mm、M2 盲孔加深至 6.0 mm，中心镜头通孔由 Ø14.5 mm 扩至 Ø15.6 mm，三处眼环卡槽径向外移 0.35 mm 至 R8.80–R9.90 mm）及 [`25_眼睛-FT_参数化.SLDPRT`](cad/assembly/零件/25_眼睛-FT_参数化.SLDPRT)（内孔由 Ø14.4 mm 扩至 Ø15.6 mm、前口 45° 内倒角同步扩至 Ø19.6 mm，后侧三处卡扣径向外移 0.35 mm 至 R8.85–R9.85 mm），装配后镜筒前端略出眼环 0.20 mm（无 160° 视场遮挡），背面螺钉距主控板留隙 1.80 mm，静态干涉 0 mm³。
  - 参考上游 `microduck-replica-cad` v2.2 方案，在 [`MicroDuck-FT_头部上壳_参数化.SLDPRT`](cad/assembly/零件/MicroDuck-FT_头部上壳_参数化.SLDPRT) 主控/HAT 舱段增设 **18 处 Ø6.0 mm 散热孔**（顶部 2×5 共 10 孔，X = 0 / ±10 / ±20 mm、Y = -47 / -36 mm；左右两侧各 2×2 共 8 孔，Y = -41 / -32 mm、Z = 15.5 / 25.5 mm），避开内部加强筋与三处 DIN 985 M3 防松螺母侧插槽，并同步更新对应 STEP 导出与 `10_头部总成` 引用。

- **双舵盘脚踝（04 / 05）**：采用飞特原版单/双舵盘模型（`HD-1910-c001-dan` / `HD-1910-c001-shuang`），原轴承侧修订为 4×M2×0.4 螺纹通孔及平底沉孔（沉孔底至舵盘座面 2.55 mm）。
- **铝合金减重小腿（19）**：改用 3.0 mm 厚 6061-T6 主板，保留膝端定位与沉孔并恢复中央及两侧圆端减重通窗，较 4.8 mm 版本减重约 40%，与舵机静态干涉为 0 mm³。
- **左右大腿与原生加固板（01 / 18 / 29）**：沿用原生 01 上腿加固板确定 41.885680 mm 轴距，重构 29 并镜像生成 18，内侧增设 Ø5.3 × 2.55 mm 舵机凸台避让，静态干涉为 0 mm³。
- **头部上下壳与防松螺母槽（07 / 头部上壳）**：下壳采用连续圆弧开口与两块整体横筋，消除放样特征；上下壳三处固定孔扩至 Ø3.4 mm，下壳设 Ø6.0 mm 沉孔，上壳设对边 5.85 mm、槽高 4.4 mm 的侧插防转槽，适配 DIN 985 M3 尼龙防松螺母与 M3×12 螺钉。
- **头部电机支架（22）**：西北曲壁、斜梁与卡圈接腿改用连续圆弧与相切过渡重建，保留四处 Ø2.7 mm 安装孔与轴承止挡，总装静态干涉为 0 mm³。
- **一体薄型软脚底与硬脚壳承托肩（10 / 11 / 31 / 32）**：参考 XGOduck V5 轮廓重建 8.80 mm 薄型平底 R3 外缘软脚底（单只接地面积 1658.50 mm²，外接 34.55 × 48.34 mm）；硬脚壳增加同轮廓承托肩，与软脚底齐平贴合（接合间隙 0 mm，覆盖面积约 331 mm²，静态干涉为 0 mm³）。

> **打开提示**：请保持 `cad/assembly/` 内部的 `子装配体/` 与 `零件/` 目录名及文件名不变，在 SolidWorks 中直接打开 `MicroDuck-FT_重建总装.SLDASM` 即可按相对路径自动解析全部引用；材料属性可加载同目录下的 `MicroDuck_配置2材料.sldmat`。

---

## 导出的 URDF 描述包（`microduck_ft_config2_description`）

URDF 由本机 SolidWorks to URDF Exporter 1.6.1 直接基于总装 **配置 2** 导出并完成运动学与网格边界独立校验：

- **坐标约定**：`+X` 向前、`+Y` 向左、`+Z` 向上；虚拟根 `base_link` 通过固定关节 `floating_base` 沿 `+Z` 平移 `0.105 m` 连接至 `trunk_base`。
- **拓扑与质量**：共 16 个实体 link + 1 个虚拟根 `base_link`，15 个转动关节（`revolute`）；按配置 2 等效材料合成正定质心惯量，建模实体总质量为 **0.794834 kg**（不含未建模紧固件及独立小板）。
- **网格与几何**：16 个米制二进制 STL，15 个 link 的六向边界与原生 CAD 实体极值偏差 < 0.015 mm；已通过 `urdf_parser_py` 与 `yourdfpy` 逐关节 +1° 正向运动学校验。
- **交付 URDF SHA-256**：`9dbabcb27b136fd6b228a0afb5d4a711aadeaa09acfe1769a99afad4ef80e9dd`

### 15 关节清单与零位对照

完整 SVG 侧视对照与上游三版本（Pollen 5 月原生 URDF / 7 月飞特父代 / 12 月生产版）交叉核对请浏览器打开 [`docs/配置2_关节零位与转向核对.html`](docs/配置2_关节零位与转向核对.html)。

| 关节名称 | Parent → Child | 旋转轴（躯干系） | 限位 [lower, upper] (rad) | 配置 2 零位对应同代参考角 (°) |
| --- | --- | --- | --- | --- |
| `left_hip_yaw` | `trunk_base` → `yaw2roll_left` | `(0, 0, -1)` | `[-0.4363, 0.5236]` | `0.00` |
| `left_hip_roll` | `yaw2roll_left` → `hip_left` | `(1, 0, 0)` | `[-0.3840, 0.3840]` | `0.00` |
| `left_hip_pitch` | `hip_left` → `upper_leg_left` | `(0, 1, 0)` | `[-1.5708, 1.5708]` | `-58.41` |
| `left_knee` | `upper_leg_left` → `leg_left` | `(0, -1, 0)` | `[-1.5708, 1.5708]` | `-58.40` |
| `left_ankle` | `leg_left` → `ankle_left` | `(0, 1, 0)` | `[-1.5708, 1.5708]` | `-3.66` |
| `right_hip_yaw` | `trunk_base` → `yaw2roll_right` | `(0, 0, -1)` | `[-0.4363, 0.5236]` | `0.00` |
| `right_hip_roll` | `yaw2roll_right` → `hip_right` | `(1, 0, 0)` | `[-0.3840, 0.3840]` | `0.00` |
| `right_hip_pitch` | `hip_right` → `upper_leg_right` | `(0, -1, 0)` | `[-1.5708, 1.5708]` | `+58.42` |
| `right_knee` | `upper_leg_right` → `leg_right` | `(0, 1, 0)` | `[-1.5708, 1.5708]` | `+58.43` |
| `right_ankle` | `leg_right` → `ankle_right` | `(0, -1, 0)` | `[-1.5708, 1.5708]` | `+0.96` |
| `neck_pitch` | `trunk_base` → `neck` | `(0, -1, 0)` | `[-1.5708, 1.0472]` | `0.00` |
| `head_pitch` | `neck` → `neck_pitch` | `(0, 1, 0)` | `[-1.5708, 1.5708]` | `0.00` |
| `head_yaw` | `neck_pitch` → `yaw_roll_motion` | `(0, 0, 1)` | `[-2.9671, 2.9671]` | `0.00` |
| `head_roll` | `yaw_roll_motion` → `jaw_soft` | `(-1, 0, 0)` | `[-0.4363, 0.4363]` | `0.00` |
| `jaw` | `jaw_soft` → `jaw` | `(0, 1, 0)` | `[0.0000, 0.5000]` | `+1.52` |

> **关键注意事项**：
> 1. **版本说明**：当前 URDF 基于 2026-12-07 基准总装（配置 2）导出并完成运动学/惯量校验，尚未包含 2026-12-09 新增的摄像头与激光测距独立 CAD 零件网格。
> 2. **腿部零位偏角**：本版配置 2 零位下左右膝关节位于髋部正下方，与上游 Pollen/ROS 参考零位在髋俯仰与膝关节各相差约 **58.4°**（对同向关节可用 `q_ref ≈ q_export + 偏角` 换算）。
> 3. **`head_pitch` 方向差异**：本版与 7 月飞特父代、12 月生产版一致，正轴为 `+Y`；若沿用 Pollen 5 月原生 URDF（`-Y`）的控制量，该轴需反号。
> 4. **限位与实机标定**：URDF 中的限位、`effort`、`velocity` 沿用同代 ROS 参考值，未做机械硬限位实测；上机部署前请以实机编码器零点与舵机转向校准为准。

### 快速预览 URDF

**ROS 1 (RViz)**：

```bash
# 将仓库或 microduck_ft_config2_description 放入 catkin_ws/src 后编译
catkin_make
source devel/setup.bash
roslaunch microduck_ft_config2_description display.launch
```

**Python (`yourdfpy`)**：

```python
import yourdfpy

robot = yourdfpy.URDF.load(
    "microduck_ft_config2_description/urdf/microduck_ft_config2_description.urdf",
    mesh_dir="microduck_ft_config2_description/meshes",
)
robot.show()
```

---

## 曲面零位定位托架（`cad/zero_fixture/`）

配套提供基于配置 2 零位设计的两段式曲面定位托架（燕尾插接，名义零位下与整机及两段拼接干涉均为 0 mm³），用于舵机卸力后快速对准并标定零位。

| 前段（头颈托架） | 整机试装预览 |
| :---: | :---: |
| ![头托曲面预览](cad/zero_fixture/头托曲面预览.png) | ![托架试装预览](cad/zero_fixture/托架试装预览.png) |

- **外包尺寸**：前段 `100.5 × 130 × 82.1 mm`，后段 `161 × 160 × 66.6 mm`，均可放入 220 × 220 mm 打印平台。
- **打印建议**：毫米 1:1 导入，底板朝下免支撑打印；建议 0.20 mm 层高、4 道外壁、25% 填充。详见 [`cad/zero_fixture/打印与零位使用.txt`](cad/zero_fixture/打印与零位使用.txt)。
- **通用 STEP 与零位支架**：两段托架的 STEP 模型位于 [`cad/step/zero_fixture/`](cad/step/zero_fixture/)；另附零位校准支架 [`cad/zero_fixture/0位支架.stp`](cad/zero_fixture/0位支架.stp)（2026-12-09 新增）。

---

## 上游致谢与许可协议

本项目基于以下开源硬件与模型工作进行参数化重建与派生，特此致谢：

- **Pollen Robotics**：[microduck](https://github.com/pollen-robotics/microduck) / [microduck_rl](https://github.com/pollen-robotics/microduck_rl)
- **机械行者Bobo & fanhao375**：[microduck-replica-cad](https://github.com/fanhao375/microduck-replica-cad)（飞特 HD-1910 v2.1 源 CAD） / [microduck-replica](https://github.com/fanhao375/microduck-replica)
- **XGO-Duck**：[xgoduck_hardware](https://github.com/Xgorobot/xgoduck_hardware)（V5 一体全幅脚底轮廓参考）
- **adityakamath**：[microduck_description](https://github.com/adityakamath/microduck_description)（ROS 关节限位与命名交叉对照）
- **ROS SW2URDF**：[solidworks_urdf_exporter 1.6.1](https://github.com/ros/solidworks_urdf_exporter/releases/tag/1.6.1)

承继上游 3D 模型的非商用同享条款，本仓库全部 CAD 源文件、STL 网格、URDF 描述包与文档采用 **CC BY-NC-SA 4.0（署名-非商业性使用-相同方式共享 4.0 国际）** 协议发布，详见 [`LICENSE`](LICENSE)。
