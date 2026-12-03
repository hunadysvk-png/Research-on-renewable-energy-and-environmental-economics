# Empirical Research Summaries – Jan Hunady

Structured summaries, key empirical findings, and BibTeX citations for peer-reviewed publications on renewable energy and environmental economics by **doc. Ing. Ján Huňady, PhD.** (Faculty of Economics, Matej Bel University in Banská Bystrica, Slovakia).

* **ORCID:** [0000-0002-7075-2289](https://orcid.org/0000-0002-7075-2289)

---

## 1. Public attitudes and actions towards renewable energy in the EU countries: A micro-level analysis during the energy crisis
* **Authors:** Jan Hunady, Maria Stachová (2026)
* **Journal:** *Energy* (Elsevier), Vol. 367, Article 142989
* **DOI:** https://doi.org/10.1016/j.energy.2026.142989
* **Open Access Full Text:** https://zenodo.org/records/23977480

### Key Findings (Quick Reference)
| Dimension | Details |
| :--- | :--- |
| **Research Questions** | 1. Which socio-economic, demographic, and spatial factors most strongly drive public attitudes toward renewable energy (RE) and household RE adoption in the EU, and how do these determinants differ? <br> 2. To what extent do energy prices, price shocks, and regional factors affect individual attitudes and household RE adoption during the energy crisis? |
| **Data & Sample** | Individual-level microdata from **Flash Eurobarometer Survey No. 514** (*EU's response to energy challenges*, November 23–30, 2022) across **27 EU Member States** (initial sample: 26,325 respondents; final estimation samples: **N = 23,871** for household RE adoption models and **N = 22,677** for RE investment attitude models), merged with **Eurostat NUTS-2 regional indicators** (2021 regional GDP per capita in PPP, 2022 heating and cooling degree days) and 2020–2022 country-level household electricity prices (PPP/kWh). |
| **Methodology** | Binary logistic regression with robust standard errors clustered at the country level, combined with supervised machine learning classification models: **CART** (Classification and Regression Trees, R `rpart`) and **Random Forest** (R `randomForest`, 70:30 train–test split, variable importance evaluated via Mean Decrease Gini). |
| **Main Findings** | 1. **Attitude–Behaviour Gap & Inverse Gap:** High public support for EU RE investment (highest in Malta 94.9%, Portugal 94.8%, Poland 91.9%; lowest in Bulgaria 75.6%, Slovakia 75.7%, Czechia 78.8%) does not automatically translate into household adoption. Women, older respondents ($\beta = 0.0157, p < 0.01$), and parents ($\beta = 0.258, p < 0.01$) hold significantly more positive attitudes toward RE, whereas men ($\beta = 0.115, p < 0.01$), younger individuals ($\beta = -0.0079, p < 0.01$), and childless respondents ($\beta = -0.149, p < 0.01$) report significantly higher household RE adoption. Self-employed individuals ($\beta = -0.232$ for attitudes vs. $\beta = 0.270$ for actions, $p < 0.01$) and managers exhibit an inverse Attitude–Behaviour gap. <br> 2. **Structural & Spatial Prerequisites:** Homeownership ($\beta = 0.385, p < 0.01$) and rural residency ($\beta = 0.360, p < 0.01$) are strongly and positively associated with household RE adoption, while showing no statistically significant association with general attitudes. Higher education ($\beta = 0.141, p < 0.01$) is positively associated with both attitudes and adoption, whereas job seekers ($\beta = -0.238, p < 0.05$) show significantly lower adoption. <br> 3. **Energy Prices, Regional Climate Demand & ML Predictors:** Higher household electricity price levels ($\beta = -1.389, p < 0.05$) and higher regional heating and cooling degree days ($\beta = -0.000303, p < 0.01$) are negatively associated with RE adoption, while 2020–2022 electricity price changes show no statistically significant linear effect in logistic regression. In Random Forest (test accuracy 71.2%) and CART (test accuracy 71.9%), structural and economic barriers—led by **Age** (Mean Decrease Gini = 945.5), **Regional heating and cooling degree days** (580.5), **Regional GDP per capita** (498.9), **Electricity price change** (292.7), and **Electricity price level** (287.6)—override psychological attitudes in predicting final RE adoption. |

### BibTeX Citation
```bibtex
@article{hunady2026renewable,
  author = {Hunady, Jan and Stachov{\'a}, Maria},
  title = {Public attitudes and actions towards renewable energy in the EU countries: A micro-level analysis during the energy crisis},
  journal = {Energy},
  volume = {367},
  pages = {142989},
  year = {2026},
  doi = {10.1016/j.energy.2026.142989}
}```
Markdown
---

## 2. Pro-Environmental Behaviour of EU Citizens: Attitudes to Common Environmental Legislation and Standards
* **Authors:** Marta Orviska, Jan Hunady, Denisa Mlynarova (2019)
* **Journal:** *International Journal of Standardization Research* (IGI Global), Vol. 17, Issue 1, pp. 40–57
* **DOI:** [https://doi.org/10.4018/IJSR.2019010103](https://doi.org/10.4018/IJSR.2019010103)
* **License:** Open Access (CC BY 4.0)

### Key Findings (Quick Reference)
| Dimension | Details |
| :--- | :--- |
| **Research Objective** | Identify socio-economic, demographic, and political factors correlated with EU citizens' daily pro-environmental behaviour, examine how this behaviour relates to public support for common EU environmental legislation and EU assistance to non-EU countries in improving environmental standards, and map European environmental standardization. |
| **Data & Sample** | Individual-level microdata from **Special Eurobarometer Survey 468** (September 23 – October 2, 2017; **27,881** face-to-face interviews across EU Member States). Final estimation samples: **N = 20,512** (pro-environmental behaviour regression), **N = 19,761** (support for EU environmental legislation), and **N = 19,779** (support for EU assisting non-EU countries with environmental standards). Complemented by a mapping of CEN (733 EN standards, including 194 EN ISO), CENELEC, ETSI, and ISO environmental standards aligned with 7 UN SDGs. |
| **Methodology** | **Factor Analysis** on 12 daily pro-environmental actions (overall $\text{KMO} = 0.7453$, extracting 1 latent factor with Eigenvalue $= 1.5442$), **Harman's single-factor test** for common method variance (38.1% variance, below the 50% threshold), **Tetrachoric pair correlation analysis**, **OLS linear regression** ($R^2 = 0.20$), and **Ordered Logistic Regression** with heteroscedasticity-corrected standard errors and EU country fixed effects. |
| **Main Findings** | 1. **Pro-Environmental Behaviour & Policy Support:** All 12 daily eco-friendly activities correlate positively and significantly ($p < 0.01$) with supporting both EU environmental legislation (strongest for reducing water consumption $\rho = 0.119$ and eco-friendly travelling $\rho = 0.100$) and EU assistance for non-EU standards (strongest for buying eco-labelled products $\rho = 0.159$ and avoiding over-packaged goods $\rho = 0.146$); both policy attitudes correlate strongly with each other ($\rho = 0.605, p < 0.01$). In ordered logit models, the pro-environmental behaviour factor is strongly linked to support for EU environmental legislation ($\beta = 0.2972, z = 15.00, p < 0.01$) and assisting non-EU countries ($\beta = 0.3533, z = 17.80, p < 0.01$). <br> 2. **Determinants of Pro-Environmental Behaviour:** Women act significantly more pro-environmentally than men (Men $\beta = -0.1591, p < 0.01$). Both age ($\beta = 0.0186$, $\text{Age}^2 = -0.00019, p < 0.01$) and education age ($\beta = 0.0313$, $\text{Education age}^2 = -0.00028, p < 0.01$) follow inverted U-shaped patterns. Higher political interest ($\beta = 0.1088, p < 0.01$), left-wing orientation ($\beta = 0.0565, p < 0.01$), opinion leadership ($\beta = 0.0454, p < 0.01$), managerial status ($\beta = 0.0626, p < 0.01$), self-employment ($\beta = 0.045, p < 0.05$), city residency ($\beta = 0.0676, p < 0.01$), and life satisfaction ($\beta = 0.092, p < 0.01$) are positively associated with eco-friendly behaviour, whereas financial difficulties paying bills show a significant negative correlation ($p < 0.01$). <br> 3. **Drivers of Support for Legislation & Standards:** Support for EU environmental legislation and helping non-EU countries improve environmental standards is significantly higher among politically interested citizens ($\beta = 0.1962$ and $0.2077, p < 0.01$), left-wing respondents ($\beta = 0.169$ and $0.1364, p < 0.01$), managers ($\beta = 0.119, p < 0.01$; $\beta = 0.0828, p < 0.1$), and higher-educated respondents. Conversely, difficulties paying bills are negatively correlated with support for both EU legislation and non-EU standards assistance ($\beta = -0.1131, p < 0.01$ for non-EU assistance). Results reflect cross-sectional associations rather than strict causality. |

### BibTeX Citation
```bibtex
@article{orviska2019proenvironmental,
  author = {Orviska, Marta and Hunady, Jan and Mlynarova, Denisa},
  title = {Pro-Environmental Behaviour of EU Citizens: Attitudes to Common Environmental Legislation and Standards},
  journal = {International Journal of Standardization Research},
  volume = {17},
  number = {1},
  pages = {40--57},
  year = {2019},
  doi = {10.4018/IJSR.2019010103}
}
```
