# 数据格式与字段说明（模板）

> 本页为框架占位。带 `待补充` 的单元格需公司提供《字段说明与设备清单》后填写，字段名以真实数据为准，本文档不预设未确认的字段。

## 一、目录结构

单条数据以"一条任务 = 一个目录"组织，目录名建议为 `episode_000123`：

```text
<scene_category>/<scene>/<config>/<task>/<episode_id>/
├── meta.json
├── camera_head.mp4
├── camera_wrist_left.mp4
├── camera_wrist_right.mp4
├── depth_head/
├── state/
│   ├── joint_position.npy
│   ├── ee_pose.npy
│   ├── gripper.npy
│   └── force.npy
├── timestamps.csv
└── calibration.json
```

| 路径 | 说明 | 是否必需 |
| --- | --- | --- |
| `meta.json` | 任务描述、场景、构型、语言指令、帧数、时长 | 待补充 |
| `camera_*.mp4` | 各路 RGB 视频，H.264 | 待补充 |
| `depth_head/` | 深度序列，与 RGB 同帧率、同分辨率 | 待补充 |
| `state/joint_position.npy` | 关节角，形状 `(T, J)`，单位 rad | 待补充 |
| `state/ee_pose.npy` | 末端位姿，形状 `(T, 7)`，平移 m、旋转四元数 | 待补充 |
| `state/gripper.npy` | 夹爪开合或手部各指状态 | 待补充 |
| `state/force.npy` | 六维力 / 夹持力，单位 N、N·m | 仅力觉构型 |
| `timestamps.csv` | 各流时间戳与对齐关系 | 待补充 |
| `calibration.json` | 相机内参、外参、手眼标定 | 待补充 |

## 二、字段表

| 字段 | 含义 | 单位 | 维度 | 坐标系 / 参考系 | 采样率 |
| --- | --- | --- | --- | --- | --- |
| `timestamp` | 采集时刻 | s | 1 | 待补充 | 30 Hz |
| `joint_position` | 关节角 | rad | J = 待补充 | 待补充 | 30 Hz |
| `joint_velocity` | 关节角速度 | rad/s | J = 待补充 | — | 30 Hz |
| `ee_pose` | 末端位姿 | m / 四元数 | 7 | 待补充 | 30 Hz |
| `gripper_state` | 夹爪开度或手部关节 | 待补充 | 待补充 | — | 30 Hz |
| `force_torque` | 六维力 / 夹持力 | N / N·m | 6 | 待补充 | 待补充 |
| `instruction` | 语言指令（中文） | — | — | — | 每条约 1 条 |

**坐标系约定**：待补充（建议明确世界坐标系、机器人基座坐标系、相机坐标系与末端坐标系之间的变换链）。

**采样与对齐**：所有构型均为 30 fps；RGB 与深度同源、同分辨率、逐帧对齐；双臂构型三路相机同步采集，时间戳统一。

## 三、文件命名规则

| 类型 | 规则 | 示例 |
| --- | --- | --- |
| 目录 | `<scene_category>_<scene>_<config>_<task>_<index>` 全小写英文下划线 | `life_kitchen_ur7e_dual_pour_000123` |
| 视频 | `camera_<position>.mp4` | `camera_wrist_left.mp4` |
| 状态 | `<field>.npy` | `joint_position.npy` |
| 元数据 | `meta.json` | — |

## 四、设备清单

| 类别 | 型号 | 备注 |
| --- | --- | --- |
| 人形构型 | KUAVO | 夹爪 / 灵巧手两套末端 |
| 机械臂 | 珞石 AR5 / CR7 / SR5，优傲 UR7e | 单臂、双臂、组合式双臂 |
| 夹爪 | 大寰、pika | — |
| 灵巧手 | 因时、强脑、灵巧智能 | — |
| 第一视角设备 | 大疆 Action 5 Pro / Action 6、Insta360、数采指套（含 V3）、空间采集设备 | 待补充具体型号 |
| 遥操作设备 | 待补充 | — |
| 相机 | 待补充 | 头部、腕部、手持 |

## 五、待补充清单

1. 各构型的关节数量 `J` 与关节顺序。
2. 末端位姿的参考坐标系与旋转表示（四元数 / 欧拉角 / 旋转矩阵）。
3. 力觉数据的量程、采样率与滤波方式。
4. 深度数据格式（16 位 PNG / 32 位浮点 / 点云）与深度单位。
5. 标定文件的字段含义与标定方式。
6. 语言指令的标注规范（人工撰写 / 模板生成、平均长度、是否多语言）。
