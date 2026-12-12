# Michael Greenstone: Causal Environmental and Energy Economics, the Air Quality Life Index and the Social Cost of Carbon (Nobel Memorial Prize in Economic Sciences track candidate)

- **Date**: 2026-12-12 23:12 (Asia/Shanghai)
- **Field**: Economics (environmental and energy economics / causal identification / pollution-health valuation / social cost of carbon)
- **Status**: Open — formal statement, NOT proved
- **License**: Apache-2.0

> Honesty boundary: this repository's "likely laureate" label is a topic-selection judgment based on public prominence and influence. It is **not a prediction of the award and does not claim original research**. There is no Lean toolchain or Mathlib cache in the cloud runtime, so `lake build` is not guaranteed and `sorry` is not a completed proof. This is an Economics research dossier; `candidateStatement` is a placeholder True, and empirical causal estimates (particulate-matter effects on life expectancy, the social cost of carbon) are statistical quantities rather than a provable mathematical theorem. The Lean scaffold is retained only for repository consistency and is not compiled or verified in the cloud.

## 1. Research Background

Environmental quality has long been an externality that is hard to price: pollution damage is dispersed across the health and longevity of large populations, lacks an observable market price, and traditional studies are confounded so that a causal link between pollution and health outcomes is hard to establish. The line associated with Michael Greenstone (born 6 December 1968, United States) systematically brings quasi-experimental causal identification methods (instrumental variables, regression discontinuity, hedonic pricing) from labor and development economics into environmental and energy economics, using comparable control groups to quantify the chain "pollution — health — economic value," providing an empirical basis for regulatory cost-benefit analysis, the social cost of carbon, and the energy transition.

His academic path: BA in economics, Swarthmore College, 1991; PhD in economics, Princeton University, 1998; Robert Wood Johnson Scholar at UC Berkeley 1998–2000; assistant professor at the University of Chicago 2003–2006; 3M Professor of Environmental Economics at MIT 2006–2014; returned to the University of Chicago in 2014 as Milton Friedman Distinguished Service Professor and Director of the interdisciplinary Energy Policy Institute at Chicago (EPIC); founding director of the Institute for Climate and Sustainable Growth from 2023.

During the first Obama administration he served as Chief Economist on the Council of Economic Advisers (CEA) and co-led development of the United States Government's social cost of carbon (SCC), monetizing the future damage of each ton of CO2 emissions for federal regulatory cost-benefit assessment. He has also directed The Hamilton Project and serves as co-director of the Climate Impact Lab.

## 2. Open Topic (economic research framework, not a provable theorem)

This dossier traces how Greenstone turns environmental externalities into estimable causal quantities: how Clean Air Act nonattainment status and recession-induced pollution shocks identify the causal effect of pollution on infant mortality; how the housing market prices willingness to pay for air quality; how the China Huai River heating-policy discontinuity quantifies the life-expectancy cost of sustained particulate exposure and gives rise to the Air Quality Life Index (AQLI); and how the social-cost-of-carbon measurement connects emissions, climate damage, and regulatory decisions. The topic belongs to empirical economics and contains no provable mathematical theorem; the relevant quantities are statistical estimates subject to sample and model robustness checks.

## 3. Milestones and Papers (per NBER, AEA, PNAS, and official university sources)

- **Education and appointments**: Swarthmore BA 1991; Princeton PhD 1998; UC Berkeley Robert Wood Johnson Scholar 1998–2000; University of Chicago assistant professor 2003–2006; MIT 3M Professor of Environmental Economics 2006–2014; from 2014 Milton Friedman Distinguished Service Professor at Chicago and Director of EPIC; 2017–2023 also Director of the Becker Friedman Institute; founding director of the Institute for Climate and Sustainable Growth from 2023.
- **2002**: Greenstone, "The Impacts of Environmental Regulations on Industrial Activity: Evidence from the 1970 and 1977 Clean Air Act Amendments and the Census of Manufactures," *Journal of Political Economy* 110(6):1175–1219, assessing the effect of Clean Air Act amendments on polluting industries' production activity.
- **2003**: Chay & Greenstone, "The Impact of Air Pollution on Infant Mortality: Evidence from Geographic Variation in Pollution Shocks Induced by a Recession," *Quarterly Journal of Economics* 118(3):1121–1167, using recession-induced geographic pollution shocks to identify the causal effect of TSPs reduction on infant mortality.
- **2004**: Ashenfelter & Greenstone, "Using Mandated Speed Limits to Measure the Value of a Statistical Life," *Journal of Political Economy* 112(2, S2):S226–S267, estimating the value of a statistical life (VSL) from mandated speed-limit changes.
- **2005**: Chay & Greenstone, "Does Air Quality Matter? Evidence from the Housing Market," *Journal of Political Economy* 113(2):376–424, using hedonic housing-market pricing to measure households' willingness to pay for cleaner air.
- **2009–2010**: Chief Economist on Obama's CEA; co-led the interagency development of the US Government's social cost of carbon (SCC).
- **2013**: Chen, Ebenstein, Greenstone & Li, "Evidence on the Impact of Sustained Exposure to Air Pollution on Life Expectancy from China's Huai River Policy," *PNAS* 110(32):12936–12941, a regression-discontinuity design on the free-coal winter heating policy: northern total suspended particulates (TSPs) about 55% higher and life expectancy about 5.5 years lower; long-run additional 100 ug/m3 TSPs associated with about 3.0 years lower life expectancy.
- **2014**: Greenstone & Hanna, "Environmental Regulations, Air and Water Pollution, and Infant Mortality in India," *American Economic Review* 104(10):3038–3072, evaluating Indian environmental regulation on air/water pollution and infant mortality.
- **2017**: Ebenstein et al. (including Greenstone), "New Evidence on the Impact of Sustained Exposure to Air Pollution on Life Expectancy from China's Huai River Policy," *PNAS* 114(39):10384, updating the estimate that each additional 10 ug/m3 of PM10 reduces life expectancy by 0.64 years.
- **AQLI**: EPIC developed the Air Quality Life Index from these China quasi-experimental studies, converting local PM2.5 concentrations into the life-expectancy gain attainable by meeting standards, for global policy and public communication.

## 4. Recognition (not the Nobel Prize)

- Member of the American Academy of Arts and Sciences; Econometric Society Fellow; Carnegie Fellow ("Brainy Award"); former editor of the Journal of Political Economy.
- Directed The Hamilton Project; co-chair of the Energy and Environment sector at J-PAL.
- Greenstone has not received the Nobel Memorial Prize in Economic Sciences.

## 5. Expected Contribution

- Provides a traceable person-and-method dossier for the Economics track: quasi-experimental identification, pollution-health valuation, the SCC and AQLI, with key papers and institutional roles in place.
- Presents the methodological line "turning externalities into estimable causal quantities": from Clean Air Act and recession shocks, to the Huai River discontinuity, to a globalized PM2.5-to-life-expectancy index, linking micro-identification to macro climate policy.
- Supplies a factual baseline for later work on environmental regulation evaluation, energy-transition cost-benefit analysis, and monetized climate damage; every key fact traces to the References.

## 6. Limitations and Risks

- The candidate label is a topic-selection judgment based on public prominence and influence, not a prediction of the award; the Sveriges Riksbank Prize in Economic Sciences is decided by the Royal Swedish Academy of Sciences, which often makes unexpected choices.
- This dossier is empirical economics and has no formalized theorem; `candidateStatement` is a placeholder True, `sorry` is unproved, and the cloud has no Lean toolchain or Mathlib, so `lake build` is not guaranteed.
- Causal estimates depend on specific quasi-experimental settings, samples and models; external validity and robustness must be checked case by case. The Huai River RDD and Clean Air Act IV results cannot be extrapolated as universal dose-response relations.
- Avoidance and distinction: William Nordhaus received the 2018 Nobel Prize in Economic Sciences for integrated-assessment climate modeling (DICE); this topic is empirical causal environmental economics, distinct from his macro integrated modeling, and is distinguished from the covered Dasgupta natural-capital/biodiversity accounting theory and from the broader Card/Angrist causal-revolution method (the subject here is environmental and energy policy application).

## 7. References (traceable)

1. University of Chicago, Institute for Climate and Sustainable Growth — official Michael Greenstone page (CEA/SCC, EPIC, AQLI, AAAS/Econometric Society/Carnegie Fellow, former JPE editor): https://climate.uchicago.edu/people/michael-greenstone
2. NBER — Michael Greenstone author page (Chay–Greenstone 2003 QJE, 2005 JPE, Greenstone 2002 JPE, Ashenfelter–Greenstone 2004 JPE, etc.): https://www.nber.org/people/Michael_Greenstone
3. Chen, Ebenstein, Greenstone & Li 2013, PNAS 110(32), China Huai River Policy RDD (northern TSPs about 55% higher, life expectancy about 5.5 years lower): https://www.pnas.org/doi/abs/10.1073/pnas.1300018110
4. Ebenstein et al. 2017, PNAS 114(39):10384, each +10 ug/m3 PM10 reduces life expectancy by 0.64 years: https://www.pnas.org/content/pnas/114/39/10384.full.pdf
5. American Economic Association — Greenstone & Hanna 2014 AER 104(10):3038–72: https://www.aeaweb.org/articles?id=10.1257/aer.104.10.3038
6. EPIC Air Quality Life Index (AQLI) methodology page (based on Chen et al. 2013, Ebenstein et al. 2017): https://aqli.epic.uchicago.edu/hi/about/methodology

## 8. Repository Structure

```
doubao-nobel-greenstone-environmental-energy-econ-skill/
├── README.md          # Chinese abstract (this file's counterpart)
├── README.en.md      # English abstract (section-by-section alignment)
├── Topic.lean        # Lean 4 open-problem stub (namespace NobelDaily; sorry unproved)
├── lakefile.toml     # lake config; defaultTargets and lean_lib named NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 9. License

This repository is released under Apache-2.0. The biographical and paper dossier is for research reference only and does not endorse any policy position.
