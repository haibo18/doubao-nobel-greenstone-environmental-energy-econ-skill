# 迈克尔·格林斯通：因果环境与能源经济学、空气质量寿命指数与社会碳成本（诺贝尔经济学奖轨道候选）

- **日期**：2026-12-12 23:12（Asia/Shanghai）
- **学科**：Economics / 经济学（环境与能源经济学 / 因果识别 / 污染—健康估值 / 社会碳成本）
- **状态**：Open — formal statement, NOT proved（开放命题占位，未完成证明）
- **许可**：Apache-2.0

> 诚实边界：本仓库的「有望获奖」标签是基于公开热度与影响力的选题判断，**不构成获奖预测，也不代表原创科研成果**。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。本仓库为经济学研究档案，`candidateStatement` 为占位 True，经验因果估计（颗粒物对预期寿命的影响、社会碳成本）是统计量而非可证明的数学定理，Lean 脚手架仅为一致性保留，不在云端编译验证。

## 1. 研究背景

环境质量长期被视为难以定价的「外部性」：污染损害分散在大量人群的健康与寿命中，缺乏可观测的市场价格，传统研究多受混杂因素干扰，难以把污染与健康结果建立因果联系。迈克尔·格林斯通（Michael Greenstone，1968 年 12 月 6 日生于美国）一脉把劳动与发展经济学的**准实验因果识别方法**（工具变量、断点回归、享乐价格法）系统引入环境与能源经济学，用可比较的对照组把「污染—健康—经济价值」的链条量化，为规制成本收益分析、社会碳成本与能源转型提供经验基础。

他的学术轨迹：1991 年获斯沃斯莫尔学院（Swarthmore College）经济学学士，1998 年获普林斯顿大学经济学博士；1998–2000 年在加州大学伯克利分校任 Robert Wood Johnson 学者，2003–2006 年任芝加哥大学助理教授，2006–2014 年任麻省理工学院 3M 环境经济学讲席教授，2014 年回到芝加哥大学，任米尔顿·弗里德曼杰出服务教授（Milton Friedman Distinguished Service Professor），并出任跨学科的能源政策研究所（EPIC）主任，2023 年起任气候与可持续增长研究所创始主任。

在奥巴马政府第一任期，他担任经济顾问委员会（CEA）首席经济学家，牵头开发美国政府的**社会碳成本**（social cost of carbon, SCC），把每一吨二氧化碳排放的未来损害货币化，用于联邦规制的成本收益评估。他还曾领导汉密尔顿计划（The Hamilton Project），并作为联合主任参与气候影响实验室（Climate Impact Lab）。

## 2. 待解命题（经济研究框架，非可证定理）

本档案梳理格林斯通如何用准实验方法把环境外部性转化为可估计的因果量：清洁空气法非达标县状态与衰退引致的污染冲击如何识别污染对婴儿死亡率的因果效应；住房市场如何为空气质量支付意愿定价；中国淮河供暖政策的断点如何量化长期颗粒物暴露对预期寿命的代价，并由此派生空气质量寿命指数（AQLI）；以及社会碳成本测度如何连接排放、气候损害与规制决策。课题属经验经济学，不包含可证明的数学定理，相关量为统计估计值，需随样本与模型稳健性检验。

## 3. 里程碑履历与论文（据 NBER、AEA、PNAS、校方官方资料）

- **教育与任职**：Swarthmore BA 1991；Princeton PhD 1998；UC Berkeley Robert Wood Johnson Scholar 1998–2000；芝加哥大学助理教授 2003–2006；MIT 3M Professor of Environmental Economics 2006–2014；2014 年起芝加哥大学 Milton Friedman 杰出服务教授、EPIC 主任；2017–2023 年兼任 Becker Friedman Institute 主任；2023 年起气候与可持续增长研究所创始主任。
- **2002**：Greenstone，《The Impacts of Environmental Regulations on Industrial Activity: Evidence from the 1970 and 1977 Clean Air Act Amendments and the Census of Manufactures》，*Journal of Political Economy* 110(6):1175–1219，评估清洁空气法修正案对污染行业生产活动的影响。
- **2003**：Chay & Greenstone，《The Impact of Air Pollution on Infant Mortality: Evidence from Geographic Variation in Pollution Shocks Induced by a Recession》，*Quarterly Journal of Economics* 118(3):1121–1167，利用衰退引致的地理污染冲击识别 TSPs 下降对婴儿死亡率的因果效应。
- **2004**：Ashenfelter & Greenstone，《Using Mandated Speed Limits to Measure the Value of a Statistical Life》，*Journal of Political Economy* 112(2, S2):S226–S267，用法定限速变化估计统计生命价值（VSL）。
- **2005**：Chay & Greenstone，《Does Air Quality Matter? Evidence from the Housing Market》，*Journal of Political Economy* 113(2):376–424，用住房市场享乐价格法测度家庭对空气质量改善的支付意愿。
- **2009–2010**：奥巴马政府 CEA 首席经济学家，联合牵头美国政府社会碳成本（SCC）的跨部门开发。
- **2013**：Chen, Ebenstein, Greenstone & Li，《Evidence on the Impact of Sustained Exposure to Air Pollution on Life Expectancy from China's Huai River Policy》，*PNAS* 110(32):12936–12941，以淮河免费煤炭供暖政策做断点回归（RDD），发现北方总悬浮颗粒物（TSPs）高约 55%、预期寿命低约 5.5 年，长期每多 100 μg/m³ TSPs 与约 3.0 年预期寿命下降相关。
- **2014**：Greenstone & Hanna，《Environmental Regulations, Air and Water Pollution, and Infant Mortality in India》，*American Economic Review* 104(10):3038–3072，评估印度环境规制对空气与水污染及婴儿死亡率的影响。
- **2017**：Ebenstein et al.（含 Greenstone），《New Evidence on the Impact of Sustained Exposure to Air Pollution on Life Expectancy from China's Huai River Policy》，*PNAS* 114(39):10384，更新估计：PM₁₀ 每增加 10 μg/m³，预期寿命减少 0.64 年。
- **AQLI**：EPIC 基于上述中国准实验研究开发空气质量寿命指数（Air Quality Life Index, AQLI），把各地 PM₂.₅ 浓度换算为达标可获得的预期寿命增益，面向全球政策与公众传播。

## 4. 认可（非诺贝尔奖）

- 美国艺术与科学院（American Academy of Arts and Sciences）院士；Econometric Society Fellow；Carnegie Fellow（「Brainy Award」）；曾任《Journal of Political Economy》编辑。
- 曾领导 The Hamilton Project；J-PAL 能源与环境部门联合主席。
- 格林斯通**迄今未获得诺贝尔经济学奖**。

## 5. 预期贡献

- 为诺贝尔经济学奖轨道提供一份可追溯的环境与能源经济学人物—方法档案：准实验识别、污染健康估值、SCC 与 AQLI 的关键论文与机构角色齐备。
- 呈现「把外部性变为可估计因果量」的方法论脉络：从清洁空气法与衰退冲击，到淮河政策断点，再到全球 PM₂.₅—预期寿命指数化，连接微观识别与宏观气候政策。
- 为后续环境规制评估、能源转型成本收益与气候损害货币化研究提供事实基线，每条关键事实可追溯至 References。

## 6. 局限与风险

- 候选人标签是公开热度/影响力的选题判断，不构成获奖预测；诺贝尔经济学奖由瑞典皇家科学院决定，委员会常作出人意料的选择。
- 本档案为经济学经验研究题材，无数学形式化定理；`candidateStatement` 为占位 True，`sorry` 未证明，云端无 Lean 工具链与 Mathlib，不保证 `lake build`。
- 因果估计依赖特定准实验设定、样本与模型，外部效度与稳健性需逐项检验；淮河 RDD、清洁空气法 IV 的结论不可外推为普适剂量—反应关系。
- 避让与区分：2018 年威廉·诺德豪斯（William Nordhaus）因气候综合评估模型（DICE）获诺贝尔经济学奖，本课题为经验因果环境经济学，与其宏观综合评估建模相区别；与已覆盖的 Dasgupta 自然资本/生物多样性核算理论、Card/Angrist 因果革命总体方法相区分（本课题主体为环境与能源政策应用）。

## 7. References（可追溯）

1. University of Chicago, Institute for Climate and Sustainable Growth — Michael Greenstone 官方页（CEA/SCC、EPIC、AQLI、AAAS/Econometric Society/Carnegie Fellow、前 JPE 编辑）：https://climate.uchicago.edu/people/michael-greenstone
2. NBER — Michael Greenstone 作者页（Chay–Greenstone 2003 QJE、2005 JPE、Greenstone 2002 JPE、Ashenfelter–Greenstone 2004 JPE 等论文）：https://www.nber.org/people/Michael_Greenstone
3. Chen, Ebenstein, Greenstone & Li 2013, PNAS 110(32), China's Huai River Policy RDD（北方 TSPs 高约55%、预期寿命低约5.5年）：https://www.pnas.org/doi/abs/10.1073/pnas.1300018110
4. Ebenstein et al. 2017, PNAS 114(39):10384, PM₁₀ 每+10 μg/m³ 减寿0.64年：https://www.pnas.org/content/pnas/114/39/10384.full.pdf
5. American Economic Association — Greenstone & Hanna 2014 AER 104(10):3038–72：https://www.aeaweb.org/articles?id=10.1257/aer.104.10.3038
6. EPIC Air Quality Life Index (AQLI) 方法论页（基于 Chen et al. 2013、Ebenstein et al. 2017）：https://aqli.epic.uchicago.edu/hi/about/methodology

## 8. 仓库结构

```
doubao-nobel-greenstone-environmental-energy-econ-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md      # 英文摘要（章节逐条对齐）
├── Topic.lean        # Lean 4 开放命题占位（namespace NobelDaily；sorry 未证明）
├── lakefile.toml     # lake 配置，defaultTargets 与 lean_lib 名 NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 9. 许可

本仓库以 Apache-2.0 发布。人物与论文事实档案仅供研究参考，不代表对任何政策立场的背书。
