# Heat-Mortality-Gap
HEAT MORTALITY
The Global Counting Gap: A Framework and Research Agenda
William Hess  |  2026  |  Open Framework  |  Apache 2.0

"Heat disasters are not defined by how hot it gets. They are defined by how long systems fail to cool. The data to understand this exists — it is simply not yet being used the right way."

 
Abstract
Official estimates attribute roughly 550,000 deaths per year globally to heat. This document argues that figure is a significant undercount — potentially by a factor of 3 to 10 — due to two compounding gaps: a cardiovascular attribution gap (heat-triggered cardiac deaths recorded as cardiac deaths, with heat absent from the certificate) and a regional coverage gap (the largest global study directly covered only 46% of the world's population, extrapolating the rest with an assumption that missing regions behave like covered ones).

This framework formalizes both gaps mathematically, maps existing data sources for the missing 54% of global population, identifies the specific studies that do and do not exist, and proposes a minimal calibration strategy for producing a defensible corrected range. The honest corrected range is approximately 1.6 million to 5.3 million heat-attributable deaths per year — compared to the official 550,000.

Key finding: The countries with the worst heat exposure have the weakest death registration systems. This is not a random gap. It is a structural blind spot that systematically undercounts the populations most at risk.

 
1. The Core Framework: Heat Risk as Capacity Failure
Standard heat risk models treat temperature as the primary variable. The framework developed here treats heat risk as a multidomain capacity failure — risk emerges not from peak temperature alone but from the balance between cumulative thermal load and the combined recovery capacity of biological, infrastructural, behavioral, and financial systems.

1.1 The Core Equation
Heat load accumulates over time according to:

L(t) = ∫ [E(t) − R(t)] dt  Failure occurs when: L(t) ≥ C_bio  Where E(t) = exposure rate, R(t) = recovery rate, C_bio = biological tolerance ceiling

Peak temperature is insufficient as a standalone indicator. A city experiencing 38°C for one day recovers differently than a city experiencing 34°C for seven consecutive days without nighttime cooling. The latter is more dangerous — and more commonly missed by standard monitoring.

1.2 Five Nonlinear Accelerants
Heat disasters emerge when five mechanisms align simultaneously:

•	Cumulative load accumulation — heat absorbed above threshold grows daily when recovery fails
•	Thermal inertia (built environment) — urban materials store and slowly release heat, canceling nighttime cooling. Buildings retain heat overnight, partially canceling ambient temperature recovery and accelerating load accumulation in ways that ambient temperature readings miss entirely
•	Information latency — behavioral response lags physical load by a perception delay τ. During this window, systems appear stable while load accumulates. Once perception catches up, synchronized demand for cooling, water, and medical services spikes at a higher baseline load, producing abrupt mortality
•	Correlated infrastructure stress — simultaneous stress across electricity and water networks violates standard N-1 reliability assumptions. Failures become correlated, not sequential, collapsing effective system throughput nonlinearly
•	Labor and insurance discontinuities — under extreme wet-bulb conditions, sustained outdoor labor becomes physiologically impossible, hitting supply chains with a thermodynamic ceiling. Insurance withdrawal based on backward-looking risk baselines removes financial recovery capacity before physical collapse occurs

1.3 The Risk Progression
Stage	Indicators	What Standard Monitoring Sees
Stable (Absorbing)	Low/resetting CHL, minimal hot night excess, normal grid demand	Normal — no alert triggered
Straining (Capacity Crossover)	Rising multi-day CHL, elevated hot nights 2+ consecutive, emerging grid stress	Possibly elevated temps — advisory level at best
Failure (Cascade)	Very high CHL + hot night excess, long compound streaks, grid outages, overwhelmed services	Crisis — but majority of load already accumulated

Key insight: Mortality spikes look sudden because standard monitoring only detects the Failure stage. The Straining stage — where most of the cumulative biological load accumulates — is invisible to conventional temperature-based warning systems.

 
2. The Mortality Counting Problem
2.1 Two Methods, Two Very Different Numbers
There are two ways to count heat deaths, and they produce radically different results:

Method	How It Works	Annual US Heat Deaths	Global Estimate
Death Certificate (Narrow)	Doctor writes heat as cause on certificate	~1,200	~60,000–80,000
Excess Mortality (Broad)	Compare actual deaths to expected on hot vs. normal days	~10,000–12,000	~550,000+

The gap between these two methods — roughly 10x in the US — reflects a structural attribution problem: heat is a trigger, not a cause in the traditional medical sense. When heat stress causes a heart attack, the death certificate records the cardiac event. Heat never appears.

Approximately 50% of deaths during heatwaves are cardiovascular in nature. A hospital recording a heat-wave cardiac death has no blood test or scan that proves heat causation. The evidence only appears statistically — by comparing death rates on extreme heat days to baseline rates over large populations and long time series.

2.2 The Cold vs. Heat Comparison
Cold currently kills more people annually than heat globally — roughly 8.52% of all deaths versus 0.91% for heat (approximately 5.1 million vs. 550,000 per year). Some use this to argue warming is net-beneficial. The argument fails for three reasons:

•	Cold kills more because there are more cold days, not because cold is more lethal per event. Heat kills approximately 4 deaths per million people per hot day; cold kills approximately 3 per cold day. Heat is deadlier per event.
•	Cold deaths and heat deaths fall on largely different populations in largely different geographies. The trade is not symmetric.
•	Most cold deaths occur at moderately cool temperatures — not extreme cold. Warming eliminates some of the worst cold days but does not eliminate the moderate-cold days that do most of the killing. Meanwhile it adds genuinely dangerous new hot days with no historical precedent in many regions.

Between 2000 and 2019, cold-related deaths decreased by 0.51% while heat-related deaths increased by 0.21%. The trajectories are moving in opposite directions. By 2050, the cold-surplus is projected to shrink substantially or reverse in many regions.

 
3. The Mathematical Framework for Correcting the Undercount
3.1 Anchors
Variable	Value	Source
Global deaths per year (D)	60,000,000	UN/WHO
Temperature-related share	9.43%	Gasparrini et al., Lancet (largest global study, 130M deaths, 43 countries)
Heat share (p_c, covered regions)	0.91%	Same study
Cold share	8.52%	Same study
Study coverage (w_c)	46% of global population	Same study
Uncovered population (w_u)	54% of global population	Extrapolated
Official heat deaths	~546,000/year	Derived: 60M × 0.0091

3.2 The Accounting Identity
p_global = w_c × p_c + w_u × p_u  H = D × p_global  Where p_u = true heat death fraction in uncovered regions (what we are bracketing) The official estimate assumes p_u = p_c = 0.91% (uncovered regions behave like covered ones)

3.3 Exposure Correction Scenarios
The assumption that uncovered regions (primarily Sub-Saharan Africa and South Asia) have the same heat attributable fraction as covered regions (primarily Europe, East Asia, high-income countries) is structurally fragile. Uncovered regions have higher baseline temperatures, lower AC penetration, weaker nighttime recovery, denser informal housing with higher thermal mass, and weaker healthcare infrastructure.

Scenario	p_u (uncovered)	p_global	Heat Deaths/Year
Baseline (official assumption)	0.91%	0.91%	546,000
Mid-Low correction	1.3%	1.12%	672,360
Mid correction	1.5%	1.23%	737,160
High correction	2.0%	1.50%	899,160
Upper bracket	2.5%	1.77%	1,061,160

3.4 Adding the Cardiovascular Attribution Gap
The excess mortality method captures cardiovascular deaths when run at sufficient scale. However, evidence suggests significant undercounting remains — the US shows a 10x gap between certificate-based and excess-mortality counting. Applying a conservative 3x to 5x multiplier to the exposure-corrected bracket:

Base Estimate	Multiplier (3x)	Multiplier (5x)
Conservative floor (546,000)	1,638,000	2,730,000
Mid-Low correction (672,360)	2,017,080	3,361,800
Upper bracket (1,061,160)	3,183,480	5,305,800

Combined envelope: approximately 1.6 million to 5.3 million heat-attributable deaths per year globally.  Compared to the official estimate of ~550,000, this represents a plausible undercount of 3x to 10x.  This is not speculation — it is a formally bounded range with explicit, testable assumptions.

 
4. Data Sources: What Exists and Where the Gaps Are
4.1 The Coverage Map
The Lancet study covering 46% of global population drew primarily from high and upper-middle income countries with mature civil registration systems. Death registration coverage ranges from approximately 98% in Europe down to approximately 10% in the African region. Globally, roughly 40% of all deaths are unregistered.

This gap is not random. It is systematically concentrated in the regions with the highest heat exposure and the least adaptive capacity — the regions where the official extrapolation is most likely to be wrong.

4.2 Primary Data Sources for the Uncovered 54%
Source	Coverage	Data Type	Utility for p_u Calibration
INDEPTH Network (HDSS)	44 sites, 20 countries, 32 in Sub-Saharan Africa	Longitudinal births/deaths in defined populations	HIGH — can support site-level temperature-mortality curves and heat attributable fractions under real low-AC conditions
India Sample Registration System (SRS)	National, long-running sample	Mortality estimates from sampled units	HIGH — 1.4 billion people; pairing with gridded temperature produces India-specific p_u
China DSP Surveillance	National surveillance points, nationally representative	Cause-of-death from surveillance sites	HIGH — can derive China-specific heat attributable fraction
WHO Verbal Autopsy Standards	Global instrument for low-registration settings	Standardized cause assignment where medical certification is weak	MEDIUM — crucial for SSA calibration where vital registration is <10%
DHS Program (Mali, Niger)	Individual-level birth and death records, month-level precision	Survey-based mortality with geographic detail	MEDIUM-HIGH — monthly precision sufficient for temperature correlation with ERA5 reanalysis data
WHO Mortality Database	Partial global coverage	Underlying cause-of-death, often annual aggregates	MEDIUM — aggregated annually, limiting temperature lag analysis
IHME Global Burden of Disease	Global modeled estimates	Modeled mortality by cause and risk factor	MEDIUM — attempts to fill gaps but uses its own extrapolation assumptions

4.3 Empirical Anchors Currently Available
The following studies provide actual observed heat attributable fractions (not just relative risks) that can be used as empirical anchors for p_u calibration:

Region	Study	Heat AF	Notes
Global (covered regions)	Gasparrini et al., Lancet (43 countries, 130M deaths)	0.91%	Primary anchor — but covers only 46% of population, skewed toward high-income countries
South Africa	Scovronick et al. (national, 1997–2013, 8.8M deaths)	0.4%	Only published heat AF for Sub-Saharan Africa using actual mortality data and DLNM. Best-case SSA scenario (most developed infrastructure on continent)
India (Pune)	City-level all-cause time series	0.84%	Below global average — but cardiovascular study from Puducherry shows up to 17% of CVD deaths attributable to non-optimal temperature, suggesting the all-cause number undercounts via CVD attribution gap
India (10 cities)	Heatwave compound analysis	Not reported as AF	97th percentile temps for 2+ consecutive days associated with 14.7% increase in daily mortality — confirms cumulative load mechanism
Burkina Faso (Sahel)	16-year HDSS study	Not reported as AF	High burden of death from extreme weather; cardiovascular deaths in 65+ increase with extreme heat on 7-day cumulative lag — confirms CHL mechanism but no clean p_u number
SSA multi-site	11 HDSS sites, 50,289 deaths (2005–2015)	Not reported as AF	Increasing mortality risk during nighttime/compound heatwaves — nighttime recovery constraint confirmed but no attributable fraction
Mali (Bamako)	WWA 2024 Sahel heatwave attribution	Not reported as AF	Gabriel Toure hospital: 102 deaths in 4 days (April 1–4, 2024) vs. 130 for all of April 2023 — implies ~6x spike above baseline but no formal AF from systematic data

4.4 The Specific Gap
South Africa (0.4%) is the empirical lower bound for SSA — but South Africa is the best-case SSA scenario by every relevant metric: most developed infrastructure, highest AC penetration, best death registration, most temperate climate by African standards. The Sahel — Mali, Niger, Burkina Faso — is hotter, less resourced, and has weaker nighttime recovery.

The upper bound for SSA p_u is currently inference, not measurement. The Mali hospital spike implies something dramatically higher than 0.4% during events. The 11-site HDSS study confirms the direction. But no published study has run a DLNM-style analysis with an attributable fraction output for a Sahelian country.

The specific missing study: A DLNM analysis of heat-attributable mortality in Mali, Niger, or Burkina Faso using DHS Program individual-level mortality data paired with ERA5 gridded temperature reanalysis.  This analysis is possible with existing public data. It has not been published. It would provide the upper SSA anchor needed to formally bound p_u.

 
5. Regional Risk Patterns and System Interactions
The mortality undercount problem is not uniform across regions. Each region has distinct mechanisms that determine how heat load accumulates and how systems fail. Understanding these patterns is necessary for calibrating regional p_u estimates and for designing appropriate warning systems.

5.1 Humid Tropics and Monsoon Regions
•	Primary drivers: heat + humidity + flooding
•	Risk governed by cumulative thermal load, not peak temperature — multi-day events without nighttime recovery are more dangerous than single extreme days
•	Thermal inertia in dense built environments means buildings retain heat overnight, partially canceling ambient cooling and accelerating load accumulation in ways ambient temperature readings miss
•	Information latency creates a deceptive stability window: system can be advancing toward failure while appearing stable, because behavioral responses track perceived conditions (grid failures, visible casualties) rather than actual physiological load
•	Agricultural productivity limits and health/labor productivity decline are compounding effects

5.2 Arid and Semi-Arid Basins
•	Primary driver: water availability
•	Water-energy coupling means electricity demand and water stress peak simultaneously, violating node-independence assumptions in standard infrastructure models — failures become correlated, not sequential
•	Institutional thresholds (governance, policy, water rights) often determine outcomes before physical thresholds are reached
•	Increasing drought pressure makes water allocation rules increasingly critical

5.3 Coastal Cities and Deltas
•	Primary drivers: sea-level rise + compound flooding
•	During heat events, simultaneous stress across power, water, and cooling infrastructure violates standard N-1 reliability assumptions — correlated failures collapse system capacity nonlinearly
•	Insurance and capital markets often signal risk early — insurance withdrawal is a leading indicator of structural fragility, often preceding physical collapse
•	Adaptation pathways (protection infrastructure, managed retreat, residual risk markets) all have different threshold dynamics

5.4 Wildland-Urban Interface (WUI) Regions
•	Primary challenge: safety vs. reliability tradeoffs
•	Power shutoffs (PSPS) and outages remove cooling access, directly reducing recovery capacity
•	Outages during multi-day heat events are compounding failures, not isolated ones — each night without cooling accelerates cumulative load
•	Grid safety vs. service continuity tradeoff has no clean resolution under current infrastructure design

5.5 Informal Settlements and Low-Income Areas (Global Cross-Cutting)
•	Risk can be very high even when hazards are lower due to limited services, poor housing quality, and health vulnerabilities
•	Behavioral and economic constraints limit exposure reduction: labor dependence, energy unaffordability, and regulatory gaps mean residents cannot reduce effective exposure even when threat is recognized
•	Poor housing with high thermal mass and limited ventilation amplifies thermal inertia effects — indoor temperatures remain dangerous long after outdoor air cools
•	Behavioral synchronization under stress (everyone seeking cooling or emergency services simultaneously) reduces throughput and access precisely when demand is highest

 
6. The Research Agenda
The framework described in this document identifies specific, actionable research gaps. These are not vague calls for "more data" — they are precisely defined analyses that could be conducted with existing public data sources:

Priority 1: SSA Upper Anchor (Sahel)
Run a DLNM analysis of heat-attributable all-cause mortality for Mali, Niger, or Burkina Faso using:
•	DHS Program individual-level mortality records (month-level precision available)
•	ERA5 gridded temperature reanalysis data at matching geographic resolution
•	Distributed lag non-linear model to estimate heat attributable fraction
This would provide the empirical upper bound for SSA p_u currently missing from the literature. The analysis requires no new data collection — only linkage of existing public datasets that have not yet been connected.

Priority 2: India State-Level Disaggregation
India's SRS provides national estimates but the country spans enormous climate variability — Rajasthan versus Kerala versus Bihar are essentially different climate regimes. State-level heat attributable fractions would allow the India contribution to p_u to be properly weighted by heat exposure rather than treated as uniform.

Priority 3: Symmetric Excess Mortality Accounting
The Lancet study applied excess mortality methodology symmetrically to cold and heat. This approach should be:
•	Extended to China using DSP surveillance data
•	Extended to West Africa using INDEPTH HDSS sites
•	Updated to post-2019 data given the documented increase in heat-related deaths during that period
•	Disaggregated by age group and housing type to capture the vulnerability amplification described in the capacity failure framework

Priority 4: Real-Time Coupling of Weather and Mortality Data
Current heat warning systems issue weather hazard alerts. They do not estimate expected excess deaths. A real-time automated framework coupling weather forecasts with epidemiological models — generating continuous maps of expected excess deaths by age group during heat events — is technically feasible with existing public infrastructure. The obstacle is institutional, not technical: weather services and health ministries do not routinely share data pipelines.

Priority 5: Cardiovascular Attribution Protocol Standardization
The 10x gap between certificate-based and excess-mortality counting of heat deaths in the US reflects inconsistent clinical documentation practices, not genuine uncertainty about mechanism. Standardized protocols for when heat should be listed as a contributing cause on death certificates — similar to how COVID-19 attribution was rapidly standardized in 2020 — would immediately improve counting accuracy without requiring new data systems.

 
7. Summary and Conclusions
The official estimate of ~550,000 heat-attributable deaths per year is a floor, not a ceiling.  The corrected range — accounting for regional exposure differences in the uncovered 54% of global population and the cardiovascular attribution gap — is approximately 1.6 million to 5.3 million deaths per year.  The gap is not random. It is largest precisely where heat exposure is worst: Sub-Saharan Africa, South Asia, and informal settlements globally.

Five conclusions follow from this analysis:

•	Heat mortality is already a major global cause of death, not an emerging future risk. Even the official 550,000 figure places it among the leading preventable causes of death globally.
•	The countries dying most from heat are the least represented in the data used to count heat deaths. This is a structural problem, not a data quality problem — it requires deliberate linkage of existing public datasets, not new data collection.
•	Peak temperature is an insufficient risk indicator. Cumulative thermal load, nighttime recovery, infrastructure correlation, and behavioral synchronization dynamics are all missing from standard heat warning systems.
•	The specific analyses needed to formally bound the corrected death toll can be conducted with existing public data. The DHS Program, ERA5 reanalysis, INDEPTH HDSS, and India SRS collectively cover most of the missing 54%. What is missing is linkage and analysis, not underlying data.
•	Insurance withdrawal, labor productivity collapse, and infrastructure correlation are financial and economic failure modes that precede physical collapse. Risk frameworks that model only meteorological and physiological variables will systematically underestimate total system fragility.

 
About This Framework
This framework was developed by William Hess in 2025–2026, beginning from a baseline of food, water, and shelter as the fundamental human survival requirements and working outward through public data and structured reasoning to build a computable, domain-agnostic risk architecture.

All frameworks, demonstrations, and supporting tools are publicly available under the Apache 2.0 license:

•	Heat Risk as Capacity Failure (core framework): github.com/williamhess1986/Heat-Risk-as-Capacity-Failure-A-Computable-Public-Data-Framework
•	Cross-Domain Reasoning Framework: github.com/williamhess1986/Will-s-Cross-Domain-Reasoning-Framework
•	Climate Risk Intelligence Wizard: github.com/williamhess1986/Climate-Risk-Intelligence-Wizard
•	Heat Compound Risk Demo: github.com/williamhess1986/-Heat-Compound-Risk-Demo-
•	Flood Risk Demo: github.com/williamhess1986/Flood-Risk-Demo
•	Wildfire Risk Demo: github.com/williamhess1986/Wild-Fire-Risk-Demo
•	Wind Compound Risk Demo: github.com/williamhess1986/Wind-Compound-Risk-Demo
•	Coastal Flood Demo: github.com/williamhess1986/Coastal-Flood-Demo

All underlying data referenced in this document is publicly available. The framework is designed to be usable by anyone with access to an AI assistant and public datasets — no specialized training or institutional affiliation required.

"The real AI superpower is not secret information or predictions. It is connecting public data that is hard to read. Data Asked Right + AI = Useful." — W. Hess

