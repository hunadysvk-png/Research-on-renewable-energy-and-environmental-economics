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
