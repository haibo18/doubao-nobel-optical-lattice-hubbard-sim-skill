# 光晶格哈伯德模型量子模拟与量子气体显微镜（诺贝尔物理学奖轨道候选）

- **日期 Date**：2026-12-13 06:10（Asia/Shanghai）
- **学科 Field**：Physics / 物理学（超冷原子、光晶格、类比量子模拟、强关联多体物理、量子气体显微镜）
- **状态 Status**：Open — formal statement, NOT proved（开放命题占位，未完成证明）
- **许可 License**：Apache-2.0

> 诚实边界：本仓库「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。本课题为实验物理研究档案，不提供单一可证明数学定理，Lean 脚手架仅为仓库一致性保留，云端不编译、不验证。

## 一、研究背景

强关联多体物理（高温超导、量子磁性、金属—绝缘体转变等）的核心困难在于：粒子数增加后希尔伯特空间指数膨胀，经典计算机难以精确求解，而真实固体又充满声子、缺陷与杂质，参数难以独立调控。1982 年 Richard P. Feynman 提出用遵循量子规律的机器去模拟量子系统，以绕过经典算力的「指数墙」。激光冷却（1997 年诺贝尔物理学奖）与玻色—爱因斯坦凝聚（2001 年诺贝尔物理学奖）使超冷原子气体成为可操控的实验平台，而光晶格——由多束激光干涉形成的周期性势阱阵列——把原子像固体晶格中的电子一样逐个囚禁起来，且隧穿能与相互作用能可由激光强度独立调节。

## 二、核心议题（实验物理档案框架，非可证明定理）

本课题追踪：如何把光晶格中的超冷玻色子与费米子做成玻色/费米—哈伯德模型的类比量子模拟器，在干净、可调的平台上复现并观测超流—莫特绝缘量子相变、反铁磁关联、赝能隙金属到费米液体的演化、多体局域化与拓扑物态；以及量子气体显微镜如何以单原子、单格点、单自旋分辨率原位成像这些多体态。这一议题属于实验凝聚态与量子模拟范畴，不提供可证明的数学定理。

## 三、里程碑论文与证据（据官方与公开来源）

- **1998《Cold bosonic atoms in optical lattices》**（Jaksch, Bruder, Cirac, Gardiner, Zoller，Phys. Rev. Lett. 81:3108–3111）：理论提出用光晶格中的超冷玻色原子实现玻色—哈伯德模型，格点间隧穿 t 与格点内 onsite 相互作用 U 的竞争可给出超流态与莫特绝缘态，为后续实验量子模拟奠定方案。
- **2002《Quantum phase transition from a superfluid to a Mott insulator in a gas of ultracold atoms》**（Greiner, Mandel, Esslinger, Hänsch, Bloch，Nature 415:39–44）：在 Hänsch 支持下，Bloch 作为项目负责人与 Greiner 等首次在光晶格中观测到玻色子从超流到莫特绝缘体的量子相变，被视为超冷原子量子模拟时代的开端。
- **2009《A quantum gas microscope for detecting single atoms in a Hubbard-regime optical lattice》**（Bakr, Gillen, Peng, Fölling, Greiner，Nature 462:74–77）：Greiner 团队（Harvard）实现高数值孔径荧光成像，在哈伯德区间光晶格的单个格点上以近于 1 的保真度探测单个原子，把探测从系综平均推进到单原子分辨。
- **2010《Single-atom-resolved fluorescence imaging of an atomic Mott insulator》**（Sherson, Weitenberg, Endres, Cheneau, Bloch, Kuhr，Nature 467:68–72）：Bloch 团队以单原子、单格点分辨率荧光成像强相互作用玻色莫特绝缘体，从单张图像重建格点原子分布、识别单个激发，并测得近零熵的莫特平台与仅约一个格点宽的高熵环。
- **费米体系与强关联**：Bloch 团队在单格点、单自旋分辨率下直接观测费米—哈伯德体系的反铁磁关联，并追踪掺杂后从磁极化子、赝能隙金属到费米液体的演化，为理解高温超导等强关联现象提供微观图像；平台还用于多体局域化、Haldane 模型、分数量子霍尔态等拓扑与非平衡物态。

## 四、人物与机构

- **Immanuel F. Bloch**：德国实验物理学家，马克斯·普朗克量子光学研究所（MPQ, Munich）主任、慕尼黑大学（LMU）教授；把超冷原子光晶格建立为研究强关联多体量子相的高可控平台，观测超流—莫特绝缘相变、开创量子气体显微镜、研究多体局域化并观测费米莫特绝缘体向赝能隙金属与费米液体的演化。
- **Markus Greiner**：Harvard 大学教授，2009 年量子气体显微镜（Bakr 等）的通讯作者，2002 年超流—莫特相变论文的第一作者。
- **Tilman Esslinger**：ETH Zürich 教授，2002 年相变论文合作者，费米子量子模拟的重要推动者。
- **理论先驱**：Dieter Jaksch、Peter Zoller、J. Ignacio Cirac、C. W. Gardiner（1998 玻色—哈伯德方案）；Theodor W. Hänsch（2005 年诺贝尔物理学奖得主，Bloch 的导师）。

## 五、认可（非诺贝尔奖）

- 2025 年墨子量子奖（Micius Quantum Prize）：Bloch 与 Esslinger、Greiner 共享，表彰「在光晶格中实验实现玻色子与费米子哈伯德模型，作为强相互作用多体系统的类比量子模拟器，系统研究量子物相、输运与拓扑现象」。
- 2026 年沃尔夫物理学奖（Wolf Prize in Physics）：Bloch 与叶军（Jun Ye，光晶格钟方向）共享，表彰「在超冷原子系统操控方面所取得的变革性、广泛适用的进展」。
- 截至建仓，Bloch 及本方向核心人物**尚未获得诺贝尔物理学奖**。

## 六、预期贡献

- 为物理学奖轨道提供一份可追溯的实验档案：1998 理论方案、2002 超流—莫特相变、2009/2010 量子气体显微镜、费米强关联与拓扑模拟齐备，关键论文年份、期刊与合作者可回溯；
- 展示「干净可调的类比量子模拟器 + 单原子分辨成像」这一现代量子模拟范式，与已覆盖的光晶格钟（Katori/Ye，精密计量）、Cirac–Zoller 离子阱量子门、Rydberg 中性原子阵列、玻色采样优越性实验形成区分；
- 为后续强关联材料机理、专用量子模拟器与量子信息平台比较研究提供事实基线。

## 七、局限与风险

- 「有望获奖」为公开热度与影响力选题判断，不构成获奖预测；物理学奖由瑞典皇家科学院评选，Bloch 等尚未获得该奖，评选常出人意料；
- 本课题属实验物理，不提供数学形式化命题，`candidateStatement` 为占位 `True`、`sorry` 未完成证明，云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build`；
- 类比模拟器在可控范围内复现模型，与真实固体的定量对应（有效参数标定、有限尺寸、有限温度）仍需谨慎，高温超导等目标物态尚未在平台上完整实现；
- 与已获奖方向划界：激光冷却（1997）、BEC（2001）、光频梳/光钟（2005）、宏观量子隧穿电路（2025 Clarke/Devoret/Martinis）、纠缠光子贝尔实验（2022 Aspect/Clauser/Zeilinger）、腔 QED（2012 Haroche/Wineland）均已获奖，本课题聚焦光晶格哈伯德量子模拟与单原子分辨，不重复上述方向。

## 八、References（关键资料，可追溯）

1. Bakr, Gillen, Peng, Fölling, Greiner 2009 Nature 462:74–77《A quantum gas microscope for detecting single atoms in a Hubbard-regime optical lattice》：https://www.nature.com/articles/nature08482
2. Sherson, Weitenberg, Endres, Cheneau, Bloch, Kuhr 2010 Nature 467:68–72《Single-atom-resolved fluorescence imaging of an atomic Mott insulator》：https://www.nature.com/articles/nature09378.pdf
3. Wolf Foundation 2026 物理学奖 Bloch 官方介绍（超流—莫特相变、量子气体显微镜、多体局域化、费米莫特→赝能隙金属→费米液体）：http://www.wolffund.org.il
4. MPQ 2025 墨子量子奖公告（Bloch–Esslinger–Greiner，玻色/费米哈伯德模型类比量子模拟）：https://www.mpq.mpg.de/7090982/08-micius-quantum-prize-for-immanuel-bloch
5. 中国科学院量子信息与量子科技创新研究院《2026 年度沃尔夫物理学奖深度解读》（Jaksch–Zoller–Cirac 1998、Greiner–Bloch 2002、Bakr/Greiner 2009、Sherson/Bloch 2010、2025 Micius、2026 Wolf）：https://www.quantumcas.ac.cn/2026/1012/c24874a755749/page.htm
6. Jaksch, Bruder, Cirac, Gardiner, Zoller 1998 PRL 81:3108《Cold bosonic atoms in optical lattices》：https://doi.org/10.1103/PhysRevLett.81.3108
7. Greiner, Mandel, Esslinger, Hänsch, Bloch 2002 Nature 415:39–44《Quantum phase transition from a superfluid to a Mott insulator in a gas of ultracold atoms》：https://doi.org/10.1038/415039a

## 九、仓库结构

```
doubao-nobel-optical-lattice-hubbard-sim-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 英文摘要（章节逐条对齐）
├── Topic.lean         # Lean 4 开放命题占位 stub（namespace NobelDaily；sorry 未完成）
├── lakefile.toml     # lake 配置，defaultTargets 与 lean_lib 名 NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 十、许可

本仓库以 Apache-2.0 许可发布。事实档案仅供研究参考，不构成政策主张或对任何机构的背书。
