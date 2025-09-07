 Asymmetric Beta Analysis of NIFTY100 Companies  

📌 Overview  
This project investigates **asymmetric betas** of NIFTY100 companies using ~500 trading days of data. By estimating positive (β⁺) and negative (β⁻) betas separately, it analyzes whether companies and sectors respond more strongly to bullish or bearish market conditions. Statistical tests validate the significance of asymmetry, and sector-level differences are explored.  

 🛠️ Methodology  
1. Extracted daily prices for **NIFTY100 companies** and **NIFTY50 (market proxy)**.  
2. Computed **log returns** and split data into bull vs bear days.  
3. Estimated **β⁺ and β⁻ per company**.  
4. Calculated **β⁺/β⁻ ratio**.  
5. Performed **paired t-tests** to test significance.  
6. Aggregated at **sector level** (equal-weighted & market-cap weighted).  
7. Generated descriptive + inferential results with **plots and Excel summaries**.  

 📊 Key Results  
- **Average Beta Ratio:** 1.47  
- **Median Beta Ratio:** 1.04  
- **Bullish-sensitive stocks (β⁺/β⁻ > 1):** 52  
- **Bearish-sensitive stocks (β⁺/β⁻ < 1):** 48  

Top Significant Asymmetries:**  
- Canara Bank, Dr. Reddy’s, Bharat Electronics, Vedanta, Zydus, SBI, etc.  
- Sector-level analysis showed **IT and growth-oriented sectors** exhibit higher upside asymmetry, while **Financials and Defensives** show downside sensitivity.  

 📂 Repository Structure  
- **Code-File.ipynb** → Jupyter Notebook with implementation.  
- **NIFTY100_Beta_Advanced.xlsx** → Detailed company-level beta results.  
- **NIFTY100_Beta_Summary.xlsx** → Summary statistics of β⁺, β⁻, and ratios.  
- **NIFTY100_Final_Research_Report.docx** → Final project report with methodology, results, and conclusions.  

 📈 Visualizations  
- Volcano plots of asymmetry  
- P-value rankings  
- Sectoral difference heatmaps  

 ✅ Conclusion  
This study shows that while many NIFTY100 companies exhibit asymmetric betas, only a subset is statistically significant. Insights are useful for **portfolio managers** in designing **risk-adjusted allocation** and **hedging strategies**.  

