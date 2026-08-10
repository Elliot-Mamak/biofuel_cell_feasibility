\# Biofuel Cell Feasibility



This repository evaluates the geometric feasibility of integrating an enzymatic biofuel cell with the Medtronic Micra AV2 leadless pacemaker to extend device battery life using physiological blood glucose.



\--- <br>
\# Introduction

Cardiac pacemakers are among the most widely used implantable medical devices, restoring normal heart rhythm in patients with bradyarrhythmias and other conduction disorders (1). Modern pacemakers have significantly improved patient outcomes and quality of life, allowing long-term management of heart conditions that would otherwise result in severe symptoms or mortality (1). As populations age and cardiovascular disease remains prevalent worldwide, the demand for reliable implantable pacing systems continues to increase (1).

Despite advances in device miniaturization and efficiency, battery lifespan remains a major limitation of implantable pacemakers. Conventional leaded pacemakers rely on finite lithium/iodide internal batteries that, despite maintaining decade-long lifespans, eventually require replacement procedures once depleted (1). These procedures, while necessary to replace the pacemaker, pose a heightened risk of infection due to the reopening of previous surgical pockets (1). Although battery longevity has improved over time, replacement surgeries still expose patients to procedural risks, healthcare costs, and potential complications (1). The development of leadless pacemakers, such as the Medtronic Micra® AV2, which are implanted via the femoral vein, has reduced many complications associated with transvenous leads and thoracic cavity surgery (2); however, these devices remain constrained by finite battery capacity. The Medtronic Micra® AV2 is currently among the smallest commercially available leadless pacemakers and supports 76 programmable pacing configurations, making it a useful platform for evaluating energy-harvesting feasibility (3). Due to endothelialization and tissue integration over time, long-term retrieval of implanted leadless pacemakers is often impractical, resulting in replacement devices being implanted alongside existing units (4). Consequently, multiple devices may accumulate within the right ventricle over a patient's lifetime, potentially contributing to reduced cardiac space and increased risk of complications (4).

One potential strategy for extending implantable device lifespan is the use of enzymatic biofuel cells. These systems generate electrical energy by oxidizing biologically available fuels, such as glucose, that are naturally present in body fluids (5). Glucose oxidase (GOx)-based biofuel cells have received particular attention because glucose is continuously available within the human bloodstream and interstitial fluid (5). Previous studies have demonstrated the feasibility of harvesting energy from physiological glucose concentrations, suggesting that glucose-powered systems may supplement or partially replace conventional battery power in low-energy implantable devices (5).

Although glucose-based energy harvesting has been investigated in a variety of biomedical applications, limited research has evaluated its potential integration with modern leadless pacemakers operating under realistic device-specific power requirements (5). Furthermore, the effects of varying blood glucose concentrations and pacing configurations on the feasibility of glucose-powered supplementation remain insufficiently characterized. Because modern pacemakers can operate in numerous programmable modes with substantially different power demands, understanding the relationship between device settings and achievable energy harvesting is essential for evaluating practical implementation. In particular, the physical dimensions of a biofuel cell must remain compatible with the limited surface area available on an implantable leadless pacemaker, making geometric feasibility a critical design constraint.

This study develops a theoretical model of a glucose oxidase-based energy harvesting system integrated with the Medtronic Micra® AV2 leadless pacemaker. Using diffusion and enzyme-kinetic modeling, energy generation was estimated across physiological glucose concentrations and compared against 59 unique power-consumption profiles derived from 76 programmable pacing configurations. The objective was to determine whether sufficient energy could be generated within the geometric constraints of the device to sustainably power the pacemaker under varying physiological and operational conditions. 
\---

\## Research Question

To what extent do physiological blood glucose concentrations and programmable pacing configurations affect the geometric feasibility of a glucose oxidase-based biofuel cell integrated with a Medtronic Micra AV2 leadless pacemaker?



\---



\# Abstract


Leadless cardiac pacemakers eliminate many complications associated with transvenous pacing systems but remain constrained by finite battery lifespans. Enzymatic biofuel cells offer a potential method of supplementing device power by harvesting energy from physiological glucose. This study evaluated the geometric feasibility of integrating a glucose oxidase (GOx)-based biofuel cell with the Medtronic Micra® AV2 leadless pacemaker under varying blood glucose concentrations and pacing configurations.

A theoretical model was developed to estimate the minimum hydrogel surface area required to sustainably provide power for the device by recharging its battery over time using the oxidation of blood glucose. Manufacturer-projected battery lifespans for 76 programmable pacing configurations, corresponding to 59 unique power-consumption profiles, were converted into continuous power requirements. Glucose transport through a poly(2-hydroxyethyl methacrylate) (pHEMA) hydrogel was modeled using Fickian diffusion under diffusion-limited conditions. Minimum surface area requirements were calculated for hypoglycemic (3 mol/m³), normoglycemic (5 mol/m³), and hyperglycemic (10 mol/m³) glucose concentrations and compared with the Medtronic Micra® AV2's usable surface area of 5.45 cm².

Geometric feasibility was achieved for 34, 49, and 57 of 59 unique power-consumption profiles under hypoglycemic, normoglycemic, and hyperglycemic conditions, respectively. Device power consumption produced substantially larger changes in required surface area than glucose concentration. These findings suggest that glucose-powered supplementation may be geometrically feasible across a substantial portion of the Medtronic Micra® AV2 operating range, providing a foundation for future experimental investigation.

Keywords: Leadless pacemaker; Medtronic Micra® AV2; Enzymatic biofuel cell; Glucose oxidase (GOx); Energy harvesting; Implantable medical devices; Biomedical engineering; Diffusion modeling; Fick's law; Geometric feasibility; Cardiac pacing; Hydrogel; Poly(2-hydroxyethyl methacrylate) (pHEMA); Theoretical modeling; Implantable power systems.


\---


\## Methodology

1\. \*\*Device Power Derivation:\*\*

&#x20;  Baseline device parameters were established using the manufacturer's specifications (3) for the Medtronic Micra® AV2 leadless pacemaker (Medtronic plc, Minneapolis, MN, USA). The device's mean usable battery capacity (Q = 142 mAh) and initial operating voltage (Vdevice = 3.2 V) were recorded alongside the manufacturer-projected lifespans ($t$, in years) for 76 programmable pacing configurations, consisting of both VVD (Ventricular, Dual, Dual) and VVIR (Ventricular, Ventricular, Inhibited, Rate-Responsive) pacing options. Because multiple pacing configurations shared identical manufacturer-projected battery lifespans, the 76 configurations corresponded to 59 unique power-consumption profiles, which were used in subsequent calculations. To determine the continuous power requirement ($P$) for each operational profile, the battery lifespans were converted from years to total operational hours ($t_{hours}$). The continuous current draw ($I_{device}$) and subsequent power consumption ($P$) were calculated using equations (1) and (2):

&#x20;  $$I\_{\\text{device}} = \\frac{Q}{t\_{\\text{hours}}} \\cdot \\frac{1\\text{ A}}{1000\\text{ mA}}$$

&#x20;  $$P = I\_{\\text{device}} \\cdot V\_{\\text{device}}$$





2\. \*\*Target Biocell Current Generation:\*\*

&#x20; To power the device via an integrated enzymatic biofuel cell, the required electrical power ($P$) must be sustained by the enzymatic biofuel cell’s operating voltage ($V_{EBC}$) of 0.19 V (6). 0.19 V was selected based on a highly similar glucose/O2 biocell that exhibited a maximum power density of 0.058 mW $\text{cm}^\text{-2}$ at that voltage (6). The electrical current ($I_{cell}$, Amps) required to recharge the battery over time was then calculated based on these using equation (3).

&#x20;  $$I\_{\\text{cell}} = \\frac{P}{V\_{\\text{EBC}}}$$



3\. \*\*Stoichiometric Conversion:\*\*

&#x20;  The enzymatic biofuel cell’s target current ($I_{cell}$) was then converted to molar electron flux ($J_e$ in $\text{mol e}^-/\text{s}$) using Faraday’s constant ($F = 96485$ C/mol $\text{e}^-$). Given the stoichiometric two-electron oxidation of glucose to gluconolactone by glucose oxidase (GOx) (6), the required molar consumption rate of glucose ($\text{J}_\text{glucose}$, mol/s) was derived using equations (4) and (5):


&#x20;  $$J\_e = \\frac{I\_{\\text{cell}}}{F}$$

&#x20;  $$J\_{\\text{glucose}} = \\frac{J\_e}{2\\text{ mol } e^-}$$



4\. \*\*Mass Transport Modeling:\*\*

&#x20; Substrate transport through the immobilization hydrogel matrix was modeled using Fick’s First Law of Diffusion under steady-state conditions. Poly(2-hydroxyethyl methacrylate) (pHEMA) was selected as the hydrogel matrix due to its established biocompatibility, high water content, and widespread use in biomedical applications requiring diffusion of small molecules such as glucose. The boundary conditions assume a perfect sink environment at the catalytic electrode interface, where the substrate concentration drops to zero ($C_{\text{boundary}} = 0$) because the system is assumed to be a diffusion-limited regime. This assumption linearizes the concentration gradient across the hydrogel thickness ($L = 100\ \mu\text{m}$), simplifying the differential transport equation to a rational function of bulk concentration ($C_{\text{bulk}}$), where $C_{\text{bulk}}$ is the concentration of blood glucose in mol/m³.  A hydrogel thickness of 100 μm was selected to minimize changes to device dimensions while remaining within the size constraints imposed by femoral-vein delivery of the Medtronic Micra® AV2, which has an average diameter of 11.84 mm (7). A diffusion coefficient ($D = 8.110-12  \text{ m}^2/s$) for glucose diffusing through Poly(2-hydroxyethyl methacrylate) (pHEMA) was selected (8). By equating the mass diffusion rate to the required molar glucose consumption rate ($J_{\text{glucose}}$), the minimum required hydrogel surface area ($A$) was algebraically isolated as shown in equations (6) and (7). Note that for equations (1) - (7), a Python program was coded to automatically calculate the minimum hydrogel surface area for each of the unique 59 power-consumption profiles of the Medtronic Micra® AV2. Blood glucose concentrations of 3, 5, and 10 mol/m³ were selected to represent hypoglycemic, normoglycemic, and hyperglycemic physiological conditions, respectively:

&#x20; $$J_{\text{glucose}} = D \cdot A \frac{C_{\text{bulk}} - C_{\text{boundary}}}{L}$$



&#x20;   $$A = \\frac{J\_{\\text{glucose}} \\cdot L}{D \\cdot C\_{\\text{bulk}}}$$


5\. \*\*Verification of perfect sink conditions via enzyme kinetics:
\*\*

&#x20;  The perfect sink boundary condition applied in Section 4 assumes that the enzymatic reaction velocity at the interface is sufficiently high to prevent local substrate accumulation. To validate this steady-state assumption, the system was subsequently evaluated using a coupled Michaelis-Menten kinetic framework to analyze the transition boundaries between the diffusion-limited and reaction-limited operational regimes. A Michaelis constant (KM = 6.2 mM) was selected (9). The theoretical maximum velocity($V_{\text{MAX}}$ of recombinant nonglycosylated P. amagasakiense (GOx) is reported as 926 U/mg under optimal conditions at pH 6.0 (9). However, because GOx catalytic activity is highly pH-dependent, deploying the enzyme in a physiological cardiac environment (pH 7.4) results in kinetic attenuation. According to the standard pH-activity profile of GOx, the enzyme retains approximately 30% of its peak specific activity at pH 7.4 (10). Therefore, a derated physiological VMAX of roughly 277 U/mg was applied to the Michaelis-Menten kinetic model to prevent the overestimation of the continuous current density. To convert the derated VMAX into SI units, two separate enzyme loading densities were selected. A glucose oxidase (GOx) density of 8 mg/gram hydrogel from physical entrapment was used, along with a GOx density of 1.8 mg/gram hydrogel from a covalent method (11). Both immobilization methods were used in the validation because they represent separate industry standards for balancing loading density with enzyme stability. Lastly, to account for the hydrogel’s density decreasing as it fully hydrates, a poly(2-hydroxyethyl methacrylate) (pHEMA) density of 1.15 g/cm3 was chosen (12). To compare the rate of glucose consumption from GOx and the rate of glucose diffusion, in mol/s, VMAX was converted into SI units using stoichiometry. It was then substituted into the Michaelis-Menten equation, where the concentration of glucose was 5 mol/m3, modeling normal physiological conditions. Once the velocity of recombinant nonglycosylated P. amagasakiense (GOx) was calculated, it was multiplied by its volume to find the total enzyme activity. Its volume was derived from the hydrogel’s thickness and the Medtronic Micra® AV2’s total usable surface area. The Medtronic Micra® AV2’s total usable surface area was calculated as its lateral surface, which was derived from the surface area of a cylinder minus its two ends, as its electrodes impede the placement of a hydrogel layer.  This process was repeated for both enzyme loading densities, as shown in the following validation calculation (1), which proves that enzyme activity, no matter which loading method is used, ranges from ~1000 to ~4500 times faster than the rate of diffusion, validating past steady-state and perfect sink assumptions.

&#x20; ### Covalent Method:

&#x20; $$\frac{1.8\text{ mg GOx}}{1\text{ mg hydrogel}} \cdot \frac{1.15\text{ mg hydrogel}}{\text{cm}^3} = 2.07\text{ mg/cm}^3\text{ GOx}$$

&#x20; $$\frac{277\text{ u}}{\text{mg}} \cdot \frac{2.07\text{ mg}}{\text{cm}^3} = 573.39\text{ u/cm}^3$$

&#x20; $$\frac{573.39\ \mu\text{mol}}{\text{min}\cdot\text{cm}^3} \cdot \frac{1\text{ mol}}{1 \times 10^6\ \mu\text{mol}} \cdot \frac{1\text{ min}}{60\text{ seconds}} \cdot \frac{1\text{ cm}^3}{1 \times 10^{-6}\text{ m}^3} = 9.5565\text{ mol}/(\text{m}^3 \cdot \text{s})$$

&#x20; $$v0 = \frac{V_{\text{max}} \cdot C}{K_m + C}$$

&#x20; $$v0 = \frac{9.5565/(\text{m}^3 \cdot \text{s}) \cdot 5\text{ mol/m}^3}{6.2\text{ mol/m}^3 + 5\text{ mol/m}^3}$$

&#x20; $$v0 = 4.2663\text{ mol}/(\text{m}^3 \cdot \text{s})$$

&#x20; $$A = 5.452\text{ cm}^2 \cdot \frac{1\text{ m}^2}{1 \times 10^4\text{ cm}^2} = 5.452 \times 10^{-4}\text{ m}^2$$

&#x20; $$L = 100\ \mu\text{m} \cdot \frac{1 \times 10^{-6}\text{ m}}{1\ \mu\text{m}} = 1 \times 10^{-4}\text{ m}$$

&#x20; $$V = 5.452 \times 10^{-4}\text{ m}^2 \cdot 1 \times 10^{-4}\text{ m} = 5.452 \times 10^{-8}\text{ m}^3$$

&#x20; $$v0 \cdot V = \text{Covalent Enzyme Activity, or } \gamma$$

&#x20; $$\gamma = 5.452 \times 10^{-8}\text{ m}^3 \cdot 4.2663\text{ mol}/(\text{m}^3 \cdot \text{s}) = 2.3260 \times 10^{-7}\text{ mol/s}$$


&#x20; ### Physical Entrapment:

&#x20; $$\frac{8\text{ mg GOx}}{1\text{ mg hydrogel}} \cdot \frac{1.15\text{ mg hydrogel}}{\text{cm}^3} = 9.2\text{ mg/cm}^3\text{ GOx}$$

&#x20; $$\frac{277\text{ u}}{\text{mg}} \cdot \frac{9.2\text{ mg}}{\text{cm}^3} = 2548.4\text{ u/cm}^3$$

&#x20; $$\frac{2548\ \mu\text{mol}}{\text{min}\cdot\text{cm}^3} \cdot \frac{1\text{ mol}}{1 \times 10^6\ \mu\text{mol}} \cdot \frac{1\text{ min}}{60\text{ seconds}} \cdot \frac{1\text{ cm}^3}{1 \times 10^{-6}\text{ m}^3} = 42.473\text{ mol}/(\text{m}^3 \cdot \text{s})$$

&#x20; $$v0 = \frac{V_{\text{max}} \cdot C}{K_m + C}$$

&#x20; $$v0 = \frac{42.473\text{ mol}/(\text{m}^3 \cdot \text{s}) \cdot 5\text{ mol/m}^3}{6.2\text{ mol/m}^3 + 5\text{ mol/m}^3}$$

&#x20; $$v0 = 18.96\text{ mol}/(\text{m}^3 \cdot \text{s})$$

&#x20;$$V = 5.452 \times 10^{-4}\text{ m}^2 \cdot 1 \times 10^{-4}\text{ m} = 5.452 \times 10^{-8}\text{ m}^3$$

&#x20;$$v0 \cdot V = \text{Entrapment Enzyme Activity, or } \beta$$

&#x20;$$\beta = 5.452 \times 10^{-8}\text{ m}^3 \cdot 18.96\text{ mol}/(\text{m}^3 \cdot \text{s}) = 1.034 \times 10^{-6}\text{ mol/s}$$


&#x20; ### Diffusion-limited regime:

&#x20;$$n_{\text{diff}} = J_{\text{glucose}} \cdot A = 4.05 \times 10^{-7}\text{ mol}/(\text{m}^2 \cdot \text{s}) \cdot 5.452 \times 10^{-4}\text{ m}^2 = 2.21 \times 10^{-10}\text{ mol/s}$$

&#x20;$$\gamma > \beta > n_{\text{diff}}$$


\---



\## Limitations

Enzyme degradation was not accounted for when modeling the minimum hydrogel surface area for a feasible biofuel cell. Glucose oxidase (GOx) has been shown to degrade at a more rapid rate in physiological conditions due to a higher temperature of 37 C and a build-up of dihydrogen dioxide, which degrades GOx through thermal denaturation and oxidative inactivation, respectively (13). Because this process was not included in the model, a biofuel cell would likely not be feasible over long periods of time due to glucose oxidase degradation. Furthermore, oxygen was assumed to be in excess for the oxidation of glucose. Because the Medtronic Micra® AV2 is implanted into the right ventricle of the heart, where it is surrounded by deoxygenated blood, the partial pressure of oxygen is about 40 mmHg or 5333 Pascals. At this pressure, hemoglobin is 75% saturated, meaning a high percentage of oxygen is bonded to hemoglobin(14). Since oxygen can only diffuse through poly(2-hydroxyethyl methacrylate) (pHEMA) when it is dissolved in plasma, oxygen limitations would be an issue. Additionally, blood glucose concentrations were treated as constant values representing hypoglycemic, normoglycemic, and hyperglycemic conditions. In vivo glucose levels fluctuate continuously, which may alter instantaneous power generation and long-term system performance. Furthermore, energy was assumed to be conserved while being transferred from the biofuel cell to the pacemaker. A DC-DC circuit would be necessary to transmit electricity from the lower 0.19V biofuel cell to the 3.2V pacemaker battery. The energy output was assumed to remain constant through this process. The Medtronic Micra® AV2 uses a Lithium-hybrid CFx silver vanadium oxide battery, which is non-rechargeable (3). To account for this, future research could analyze alternative cathodes such as Lithium/Vanadium Oxide cells to account for this limitation while maintaining approximately identical operating voltages (15). Lastly, experimental validation was not performed; therefore, the predicted feasibility regions represent theoretical estimates based on literature-derived parameters and simplifying assumptions.

\---



\## Results

\* \*\*Operational Power Range:\*\* Device power demand across the 59 unique profiles ranged from $2.618\\ \\mu\\text{W}$ ($19.8\\text{-year}$ lifespan) to $28.80\\ \\mu\\text{W}$ ($1.8\\text{-year}$ lifespan).

\* \*\*Surface Area Requirements:\*\* Minimum hydrogel surface area requirements varied from $0.8815\\text{ cm}^2$ (hyperglycemic, minimum power) to $32.32\\text{ cm}^2$ (hypoglycemic, maximum power).

\* \*\*Geometric Feasibility:\*\* Comparing required surface area against the Micra AV2’s available lateral surface area ($5.45\\text{ cm}^2$):

&#x20; \* \*\*Hypoglycemic ($3\\text{ mol/m}^3$):\*\* 34 of 59 profiles achieved geometric feasibility (up to $4.845\\ \\mu\\text{W}$).

&#x20; \* \*\*Normoglycemic ($5\\text{ mol/m}^3$):\*\* 49 of 59 profiles achieved geometric feasibility (up to $7.301\\ \\mu\\text{W}$).

&#x20; \* \*\*Hyperglycemic ($10\\text{ mol/m}^3$):\*\* 57 of 59 profiles achieved geometric feasibility (up to $15.708\\ \\mu\\text{W}$).

\* \*\*Dominant Factor:\*\* Changing device power requirements produced an $11\\times$ variance in required surface area, establishing pacing configuration as the primary factor determining feasibility.



\---





\## Future Directions <br>
The logical next steps would involve exploring this current model’s limitations to better analyze its feasibility. Future models revolving around dynamic glucose fluctuations rather than static values would create a more accurate baseline for determining how many programmable modes are feasible. Analyzing the pressure and concentration of oxygen in deoxygenated blood would also be of aid in future models, as doing so would shed light on whether oxygen will limit the oxidation of glucose, therefore slowing the rate of reaction and impeding energy formation. A long-term enzyme stability study would also be of use; determining whether enzyme degradation occurs before significant energy is harvested provides a fuller picture of the biofuel cell’s feasibility.
It should also be considered crucial to test out the Poly(2-hydroxyethyl methacrylate) (pHEMA) membrane in wet lab settings, and later in vivo settings, to experimentally determine feasibility while monitoring device performance. Of course, this work can only be executed after extensive research regarding patient safety and device power feasibility.


\* Integrate time-dependent enzyme degradation kinetics and hydrogen peroxide breakdown pathways into the diffusion model.

\* Model dual-substrate ($O\_2$ and glucose) co-diffusion under venous physiological partial pressures.

\* Simulate continuous physiological glucose profiles over multi-year operational durations.

\* Incorporate empirical efficiency curves for micro-power DC-DC boost converters.

\* Perform \*in vitro\* microfluidic testing of pHEMA hydrogel constructs to validate theoretical mass-transport rates.

\---


\## Sources <br>
 (1) Mulpuru, S. K., Madhavan, M., McLeod, C. J., Cha, Y., & Friedman, P. A. (2017). Cardiac Pacemakers: Function, Troubleshooting, and Management. Journal of the American College of Cardiology, 69(2), 189–210. https://www.jacc.org/doi/full/10.1016/j.jacc.2016.10.061 <br>
(2) Reddy, V. Y., Exner, D. V., Cantillon, D. J., Doshi, R., Bunch, T.J., Tomassoni, G. F., et al. (2015). Percutaneous Implantation of an Entirely Intracardiac Leadless Pacemaker. New England Journal of Medicine, 373(12), 1125–1135. https://www.nejm.org/doi/full/10.1056/nejmoa1507192 <br>
(3) Medtronic. (2023). Micra™ AV2 transcatheter pacing system: Technical specifications (Publication No. M993437A001). https://www.medtronic.com/content/dam/medtronic-wide/public/western-europe/products/cardiac-vascular/cardiac-rhythm/pacing-systems/micra-av2-spec-sheet.pdf <br>
(4) Beurskens, N. E., Tjong, F. V., & Knops, R. (2017). End-of-life Management of Leadless Cardiac Pacemaker Therapy. Arrhythmia & electrophysiology review, 6(3), 129–133. https://doi.org/10.15420/aer.2017:16:1 <br>
(5) Chakraborty, I., Olsson, R. T., Andersson, R. L., & Pandey, A. (2024). Glucose-based biofuel cells and their applications in medical implants: A review. Heliyon, 10(13), Article e33615. https://doi.org/10.1016/j.heliyon.2024.e33615 <br>
(6) Tsujimura, S., Kano, K., & Ikeda, T. (2002). Glucose/O₂ biofuel cell operating at physiological conditions. Electrochemistry, 70(12), 940–942. https://doi.org/10.5796/electrochemistry.70.940 <br>
(7) Fronek, A., Criqui, M. H., Denenberg, J., & Langer, R. D. (2001). Common femoral vein dimensions and hemodynamics including Valsalva response as a function of sex, age, and ethnicity in a population study. Journal of vascular surgery, 33(5), 1050–1056. https://doi.org/10.1067/mva.2001.113496 <br>
(8) Roberts, J. R., Park, J., Helton, K., Wisniewski, N., & McShane, M. J. (2012). Biofouling of polymer hydrogel materials and its effect on diffusion and enzyme-based luminescent glucose sensor functional characteristics. Journal of Diabetes Science and Technology, 6(6), 1267–1275. https://doi.org/10.1177/193229681200600605 <br>
(9) Witt, S., Singh, M., & Kalisz, H. M. (1998). Structural and kinetic properties of nonglycosylated recombinant Penicillium amagasakiense glucose oxidase expressed in Escherichia coli. Applied and Environmental Microbiology, 64(4), 1405–1411. <br>
(10) Wilson, R., & Turner, A. P. F. (1992). Glucose oxidase: An ideal enzyme. Biosensors and Bioelectronics, 7(3), 165–185. https://doi.org/10.1016/0956-5663(92)87013-F <br>
(11) Brahim, S., Narinesingh, D., & Guiseppi-Elie, A. (2002). Kinetics of glucose oxidase immobilized in p(HEMA)-hydrogel microspheres in a packed-bed bioreactor. Journal of Molecular Catalysis B: Enzymatic, 18(1–3), 69-80. https://doi.org/10.1016/S1381-1177(02)00061-9 <br>
(12) Manoli, K., Goustouridis, D., Chatzandroulis, S., Raptis, I., Valamontes, E. S., & Sanopoulou, M. (2006). Vapor sorption in thin supported polymer films studied by white light interferometry. Polymer, 47(17), 6117–6122. https://doi.org/10.1016/j.polymer.2006.06.016 <br>
(13) Harris, J. M., Reyes, C., & Lopez, G. P. (2013). Common causes of glucose oxidase instability in in vivo biosensing: A brief review. Journal of Diabetes Science and Technology, 7(4), 1030–1038. https://doi.org/10.1177/193229681300700428 <br>
(14) Hafen, B. B., & Sharma, S. (2023). Oxygen saturation. StatPearls Publishing. https://www.ncbi.nlm.nih.gov/books/NBK525974/ <br>
(15) Abraham, K. M., Goldman, J. L., & Dempsey, M. D. (1981). Rechargeable lithium/vanadium oxide cells utilizing 2Me-THF / LiAsF₆. Journal of The Electrochemical Society, 128(12), 2493. https://doi.org/10.1149/1.2127279

