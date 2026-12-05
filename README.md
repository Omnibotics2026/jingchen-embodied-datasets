<div align="center">
  <img src="assets/banner.png" alt="Jingchen Embodied AI Datasets" width="100%">

  # Jingchen Embodied AI Datasets

  **Jingchen Embodied AI Datasets** · Real-robot teleoperation · Egocentric (EGO) first-person · Collected by real human operators

  ![robots](https://img.shields.io/badge/Robot%20configurations-16-1f6feb?style=flat-square)
  ![robot-episodes](https://img.shields.io/badge/Teleoperation%20episodes-1,119,781-1f6feb?style=flat-square)
  ![robot-hours](https://img.shields.io/badge/Real-robot%20duration-15,563.03h-0d9488?style=flat-square)
  ![ego-hours](https://img.shields.io/badge/EGO%20duration-11,743.81h-7c3aed?style=flat-square)
  ![fps](https://img.shields.io/badge/Real-robot%20frame%20rate-30fps-lightgrey?style=flat-square)
</div>

> A real-scene dataset for embodied AI research. The real-robot teleoperation data cover **16 robot configurations, 108 detailed task entries, 1,119,781 task episodes, and 15,563.03 reference hours**; the egocentric (EGO) first-person data cover **8 collection projects with 11,743.81 reference hours**. All data were collected by real human operators; neither simulation nor synthetic data are used.

---

## Table of Contents

- [1. Dataset Overview](#1-dataset-overview)
- [2. Scene Coverage](#2-scene-coverage)
- [3. Real-Robot Configurations and Collection Setup](#3-real-robot-configurations-and-collection-setup)
- [4. Egocentric (EGO) First-Person Data](#4-egocentric-ego-first-person-data)
- [5. Tasks and Operation Types](#5-tasks-and-operation-types)
- [6. Collection Modalities and Data Organization](#6-collection-modalities-and-data-organization)
- [7. Samples and Access](#7-samples-and-access)
- [8. License](#8-license)
- [9. Citation](#9-citation)
- [Appendix: Repository File Index](#appendix-repository-file-index)

---

## 1. Dataset Overview

The dataset consists of two parts: **real-robot teleoperation data** and **egocentric (EGO) first-person data**, both collected by real human operators.

| Dataset part | Task episodes | Reference duration (h) | Covered scenes |
| --- | ---: | ---: | --- |
| Real-robot teleoperation data | 1,119,781 | 15,563.03 | Household / Industrial / Service |
| Egocentric (EGO) first-person data | 6,292 (glove / V3) | 11,743.81 | Household / Industrial / Service / Education |

**Notes on conventions**

1. Task episodes count the number of data records; this is not the same as the number of task types. When one detailed entry covers multiple task names, its episode count and reference duration are the aggregated values for that entry.
2. Reference duration is measured in hours (h) and rounded to two decimal places in the tables; totals are computed from unrounded values, so summing the displayed figures may produce minor last-digit rounding differences.

---

## 2. Scene Coverage

### 2.1 Real-Robot Teleoperation Data

The real-robot teleoperation data are organized in a three-level hierarchy: **scene category → scene → sub-scene**, covering three scene categories.

**Scene category summary**

| Scene category | Task episodes | Reference duration (h) |
| --- | ---: | ---: |
| Household | 648,731 | 9,743.54 |
| Industrial | 348,574 | 4,365.40 |
| Service | 122,476 | 1,454.09 |
| **Total** | **1,119,781** | **15,563.03** |

**Scene-level breakdown**

| Scene category | Scene | Sub-scene | Task episodes | Reference duration (h) |
| --- | --- | --- | ---: | ---: |
| Household | Office | Executive office, office | 3,006 | 39.81 |
|  | Healthcare | Hospital, pharmacy | 2,201 | 7.63 |
|  | Education | Living room, study | 50,802 | 891.09 |
|  | Household chores | Home (living room, dining room, etc.) | 518,230 | 7,040.60 |
|  | Household chores | Room (living room, dining room, etc.) | 2,819 | 58.91 |
|  | Pharmacy & healthcare | Pharmacy | 3,991 | 65.44 |
|  | Household chores | Household tidying | 16,640 | 544.10 |
|  | Household chores | Dining room | 40,003 | 877.52 |
|  | Education & training | Block building | 1,601 | 20.21 |
|  | Creative workshop | Candle-making workshop | 7,497 | 163.44 |
|  | Office setting | Office | 1,860 | 29.57 |
|  | Personal care | Beauty salon | 47 | 2.51 |
|  | Household chores | Living room | 34 | 2.72 |
| Industrial | Logistics | Sorting station | 87,620 | 828.82 |
|  | Agriculture | Workshop room | 1,040 | 8.51 |
|  | Factory | Production workshop | 257,083 | 3,482.16 |
|  | Factory | Packaging line | 737 | 11.41 |
|  | Factory | Assembly line | 30 | 0.99 |
|  | Warehousing & transport | Logistics warehouse | 2,064 | 33.51 |
| Service | Supermarket retail | Supermarket | 113,196 | 1,133.85 |
|  | Retail & consumer goods | Supermarket | 9,164 | 313.38 |
|  | Household chores | Household tidying | 116 | 6.86 |

### 2.2 Egocentric (EGO) First-Person Data

The EGO first-person data cover four scene categories: **Household, Industrial, Service, and Education**. The scene distribution of each collection project is as follows:

| Project | Scene category | Scene | Sub-scene | Task episodes | Reference duration (h) |
| --- | --- | --- | --- | ---: | ---: |
| DJI (Action 5 Pro / Action 6) | Household | Household chores | Home, desktop |  | 3,330.21 |
| RGB with depth | Household | Household chores | Home |  | 877.87 |
| RGB | Household | Household chores | Home |  | 2,491.22 |
| Insta360 | Household | Office | Home |  | 3,513.67 |
| Spatial capture | Education / Industrial / Household / Service | School; factory; office; foyer; workshop; healthcare; room | Teaching space; warehouse; factory workshop; personal work area; semi-outdoor transition area; administrative support area; creative workshop; healthcare service space; indoor space |  | 692.06 |
| EGO-EXO | Industrial / Service / Household | Household chores; healthcare; factory; shop; food store | Education-office-residential; medical (hospital, pharmacy); warehousing logistics (food); retail shops (supermarket, store); life-services repair (hardware, repair); food categories (pastry, restaurant); production workshop; industrial manufacturing workshop |  | 747.80 |
| Data-collection glove | Industrial / Service / Household | Factory; pharmacy & healthcare; household chores; education & training; retail & consumer goods | Production workshop; assembly line; pharmacy; household tidying; toy house; supermarket | 5,736 | 86.67 |
| Data-collection glove V3 | Industrial / Service / Household | Factory; office setting; pharmacy & healthcare; household chores; education & training; retail & consumer goods | Production workshop; office; pharmacy; home; toy house; supermarket | 556 | 4.31 |

### 2.3 Scene Photo Wall

> The four slots below will show real photos of each scene category; the placeholder images will be replaced one by one once the original photos are provided.

| Household scenes | Industrial scenes |
| --- | --- |
| ![Household scene placeholder](assets/scenes/life.png) | ![Industrial scene placeholder](assets/scenes/industry.png) |
| Home, living room, dining room, study, tidying & storage, cooking and housework, etc. | Production workshop, assembly line, packaging line, sorting station, logistics warehouse, etc. |

| Service scenes | Education scenes |
| --- | --- |
| ![Service scene placeholder](assets/scenes/service.png) | ![Education scene placeholder](assets/scenes/education.png) |
| Supermarket retail, pharmacy & healthcare, convenience repair, creative workshop, etc. | School teaching space, block building, handcraft workshop, puzzle-based operation, etc. |

### 2.4 Demo Videos

> The two slots below will show representative clips of real-robot teleoperation and first-person recording; the placeholder posters will be replaced once the original videos are provided.

**Real-robot teleoperation demo clip**

![Robot demo clip placeholder](assets/video/robot-demo.png)

Raw single-arm / dual-arm robot operation clips, each 5–20 seconds and shot in one take, showing teleoperation tasks such as grasping, assembly, sorting, and tidying.

**EGO first-person demo clip**

![EGO first-person clip placeholder](assets/video/ego-egocentric.png)

First-person clips from the data-collection glove, handheld cameras, and spatial capture, each 10–30 seconds, showing home, office, factory, and shop scenes from the first-person view.

---

## 3. Real-Robot Configurations and Collection Setup

The real-robot teleoperation data cover **16 configurations**, all collected at 30fps.

| # | Configuration | Arm type | End effector | Force/tactile | Cameras (count & placement) | Camera resolution | Depth cameras (count & placement) | Depth resolution | Detailed entries | Task episodes | Reference duration (h) |
| ---: | --- | --- | --- | :---: | --- | --- | --- | --- | ---: | ---: | ---: |
| 1 | KUAVO |  | Gripper / dexterous hand (two groups) | No | 1 head, 2 wrist | 848×480 | 1 head, 2 wrist | 848×480 | 12 | 1,026,881 | 13,342.84 |
| 2 | ROKAE single-arm AR5 + DH-Robotics | Single-arm | Desktop single arm + gripper | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 10 | 10,606 | 180.33 |
| 3 | ROKAE single-arm AR5 + Inspire | Single-arm | Desktop single arm + dexterous hand | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 6 | 2,502 | 48.43 |
| 4 | ROKAE single-arm CR7 + DH-Robotics | Single-arm | Desktop single arm + gripper | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 9 | 9,014 | 216.91 |
| 5 | ROKAE single-arm CR7 + Inspire | Single-arm | Desktop single arm + dexterous hand | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 2 | 21 | 0.18 |
| 6 | ROKAE single-arm SR5 + DexRobot | Single-arm | Desktop single arm + dexterous hand | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 1 | 37 | 1.16 |
| 7 | ROKAE single-arm SR5 + BrainCo | Single-arm | Desktop single arm + dexterous hand | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 5 | 4,263 | 72.41 |
| 8 | ROKAE single-arm SR5 + Inspire | Single-arm | Desktop single arm + dexterous hand | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 7 | 8,522 | 165.18 |
| 9 | ROKAE dual-arm AR5 + DH-Robotics | Dual-arm | Desktop dual arm + gripper | Yes | 1 head / 2 wrist | 640×480 | 1 head / 2 wrist | 640×480 | 10 | 9,674 | 303.45 |
| 10 | ROKAE dual-arm AR5 + Inspire | Dual-arm | Desktop dual arm + dexterous hand | Yes | 1 head / 2 wrist | 640×480 | 1 head / 2 wrist | 640×480 | 5 | 2,861 | 68.43 |
| 11 | UR single-arm UR7e + Inspire | Single-arm | Desktop single arm + dexterous hand | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 5 | 1,535 | 18.46 |
| 12 | UR dual-arm UR7e + pika | Dual-arm | Desktop dual arm + gripper | Yes | 1 head / 2 wrist | 640×480 | 1 head / 2 wrist | 640×480 | 9 | 7,688 | 211.03 |
| 13 | UR dual-arm UR7e + DH-Robotics | Dual-arm | Desktop dual arm + gripper | Yes | 1 head / 2 wrist | 640×480 | 1 head / 2 wrist | 640×480 | 8 | 7,266 | 209.23 |
| 14 | UR dual-arm UR7e + Inspire | Dual-arm | Desktop dual arm + dexterous hand | Yes | 1 head / 2 wrist | 640×480 | 1 head / 2 wrist | 640×480 | 8 | 21,077 | 562.26 |
| 15 | UR modular dual-arm UR7e + pika | Modular dual-arm | Desktop dual arm + gripper | Yes | 2 wrist | 640×480 | 2 wrist | 640×480 | 5 | 2,292 | 37.98 |
| 16 | UR modular dual-arm UR7e + Inspire | Modular dual-arm | Desktop dual arm + dexterous hand | Yes | 2 wrist | 640×480 | 2 wrist | 640×480 | 6 | 5,542 | 124.75 |
|  | **Total** |  |  |  |  |  |  |  | **108** | **1,119,781** | **15,563.03** |

**KUAVO end-effector breakdown**

| End effector | Detailed entries | Task episodes | Reference duration (h) |
| --- | ---: | ---: | ---: |
| Gripper | 8 | 916,872 | 12,266.09 |
| Dexterous hand | 4 | 110,009 | 1,076.75 |
| **Total** | **12** | **1,026,881** | **13,342.84** |

**Setup notes**

- **Force/tactile sensing**: KUAVO has no force/tactile sensing; the other 15 configurations are annotated as having force/tactile collection.
- **Arm type**: The 15 ROKAE / UR configurations are divided into single-arm, dual-arm, and modular dual-arm.
- **Data source**: All data are collected by real human operators, not replayed from simulation.

**Configuration photos**

> The slot below will show on-site photos of the 16 configurations (robot body, end effector, and workbench), corresponding row by row to the configuration table above; the placeholder image will be replaced once photos are provided.

![Configuration photos placeholder](assets/configs/config-strip.png)

**Collection sites**

> The slot below will show photos of the teleoperation site, wearable / handheld collection site, and teaching-space collection site; the placeholder image will be replaced once photos are provided.

![Collection site placeholder](assets/collection/collection-site.png)

**Task catalog**

The 108 detailed task entries of the real-robot teleoperation data are available in [data/robot-task-catalog.csv](data/robot-task-catalog.csv).

---

## 4. Egocentric (EGO) First-Person Data

The EGO first-person data record hand operations and scene roaming across household, industrial, service, and education scenes, supporting cross-embodiment learning, action pretraining, and scene understanding.

**Collection projects and scale**

- There are 8 collection projects: DJI (Action 5 Pro / Action 6), RGB with depth, RGB, Insta360, Spatial capture, EGO-EXO, Data-collection glove, and Data-collection glove V3, with a combined reference duration of 11,743.81 hours.
- The data-collection glove and glove V3 carry task names and episode counts, totaling 6,292 episodes; the other six projects are summarized by project-level reference duration and scene coverage.

**Collection setup**

- Data-collection glove / glove V3: hand actions and force/tactile signals recorded synchronously; 1 head RGB stream at 1920×1080 and 1 head depth stream at 848×480, 30fps.
- DJI (Action 5 Pro / Action 6), RGB with depth, RGB: human-hand operation with 1 head RGB camera.
- Spatial capture: 1 handheld RGB camera, covering education, industrial, household, and service sub-scenes.
- Insta360, EGO-EXO: first-person scene recording, covering household, industrial, and service sub-scenes.

**Data catalog**

The scene coverage, collection setup, and task details of all 8 EGO collection projects are available in [data/ego-catalog.csv](data/ego-catalog.csv).

---

## 5. Tasks and Operation Types

Based on the 108 task names in the real-robot teleoperation data and the task names in the glove / V3 data, the operation types can be grouped into the following families:

- **Household tidying & storage**: tidying, storing, folding clothes, book organizing, placing modules, placing boxes, arranging / stacking water bottles, arranging bottles and jars, storing fruit / goods, storing tools, placing paper cups / paper balls, plant care
- **Cleaning & sweeping**: cleaning, floor sweeping, waste disposal, tossing waste paper into the bin, grasping paper balls, lint-roller dusting, personal cleaning
- **Dining & kitchen operations**: cookware handling, pouring water / soup, stirring and mixing, opening cans / bottles, adding condiments, grasping ladles, grasping pot lids, plating / fruit plating, picking steamed buns, steamed twisted rolls, steamed bread, and xiaolongbao, grasping food, picking seaweed packages
- **Object grasping & retail stocking**: grasping / picking fruit (apples, bananas, potatoes, etc.), water bottles, batteries, snacks, eggs, parts and loose items; stocking / arranging goods, inventory organizing; grasping toys, dolls, plush figures, cosmetics, models, pipes, clips, and other objects
- **Factory assembly & loading/unloading**: feeding, unloading, assembling tools, picking parts, packing parts, twisting bottle caps, placing bottle caps, putting tools into a bag, arranging / storing tools, unwrapping packages, removing packaging bags, picking up rubber tubes
- **Logistics sorting & carrying**: parcel sorting, barcode scanning, grasping / carrying blocks, grasping cubes, carrying building blocks, rubber tube handling
- **Medicine bottle & medical assistance**: grasping / stacking / placing / boxing medicine bottles, picking medicine bottles, medication and expiry-date management
- **Building & manipulation**: building blocks, placing / grasping / picking blocks, grasping Lego; appliance control; pressing buttons, inserting power strips / sockets / plug boards; twisting door locks / keys; lighting candles; pruning and seedling care; document delivery and reception; writing

**Task combination summaries**

The detailed entry counts, task episodes, reference duration, and average episode duration aggregated by task-name combination are in the two tables below:

- Real-robot teleoperation task combination summary (66 task combinations covering 108 detailed entries): [data/task-summary-robot.csv](data/task-summary-robot.csv)
- EGO task combination summary (9 task combinations covering 12 detailed entries of the glove / V3): [data/task-summary-ego.csv](data/task-summary-ego.csv)

**Task thumbnails**

> The slots below will show single-frame thumbnails of representative tasks; the placeholder images will be replaced one by one once task videos / single frames are provided.

| Household tidying & storage | Cleaning & sweeping | Dining & kitchen operations |
| --- | --- | --- |
| ![Task thumbnail placeholder 01](assets/gallery/task-thumb-01.png) | ![Task thumbnail placeholder 02](assets/gallery/task-thumb-02.png) | ![Task thumbnail placeholder 03](assets/gallery/task-thumb-03.png) |

| Object grasping & stocking | Assembly & loading/unloading | Sorting & carrying |
| --- | --- | --- |
| ![Task thumbnail placeholder 04](assets/gallery/task-thumb-04.png) | ![Task thumbnail placeholder 05](assets/gallery/task-thumb-05.png) | ![Task thumbnail placeholder 06](assets/gallery/task-thumb-06.png) |

---

## 6. Collection Modalities and Data Organization

**Confirmed collection modalities**

- Multi-stream RGB video: head-view and wrist-view cameras (arranged according to single-arm / dual-arm configuration).
- Depth images: same source and resolution as the RGB streams, aligned frame by frame (annotated entries).
- Force/tactile data: configurations with force sensing include six-axis force / gripping force collection; KUAVO has no force sensing.
- Hand-action synchronization: the data-collection glove / V3 records human-hand actions and force/tactile signals.

Data field specifications, units, coordinate-system definitions, sampling alignment, and the real directory structure will be provided together with the official dataset release.

---

## 7. Samples and Access

> The slot below will show a preview of the sample data pack; sample data packs and the download entry will be opened at the official release.

![Sample pack preview placeholder](assets/sample/sample-placeholder.png)

The sample pack is planned to contain one complete record each of: gripper configuration, dexterous-hand configuration, data-collection glove, and EGO-EXO, preserving the original directory structure.

---

## 8. License

This repository currently serves as a dataset introduction framework. The data usage license and copyright terms are subject to the company's written agreement at the official release; the license type, commercial-use terms, application procedure, and redistribution rules will be specified in this section and in the [`LICENSE`](LICENSE) file at that time.

---

## 9. Citation

The official English and Chinese dataset names, author and institution attribution order, DOI, and BibTeX citation information will be announced in this section upon the official dataset release.

---

## Appendix: Repository File Index

| File | Contents |
| --- | --- |
| [data/robot-task-catalog.csv](data/robot-task-catalog.csv) | 108 detailed task entries of the real-robot teleoperation data: configuration, arm type, end effector, scene hierarchy, task episodes, reference duration, average episode duration (s), frame rate, cameras, resolution, force/tactile sensing |
| [data/ego-catalog.csv](data/ego-catalog.csv) | All 8 EGO collection projects: scene coverage, collection setup, task episodes, reference duration, and average episode duration |
| [data/task-summary-robot.csv](data/task-summary-robot.csv) | Real-robot teleoperation task combination summary: detailed entry counts, task episodes, reference duration, and average episode duration for 66 task combinations |
| [data/task-summary-ego.csv](data/task-summary-ego.csv) | EGO task combination summary: detailed entry counts, task episodes, reference duration, and average episode duration for 9 task combinations |
