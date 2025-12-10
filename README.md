# 🏏 Data Analysis of T20I Cricket Batting Statistics

This project focuses on analyzing **T20 International (T20I) batting statistics** using data scraped from **ESPNcricinfo**. It covers the full pipeline from **web scraping → data cleaning → EDA → insights & visualizations**.

---

## 📁 Project Structure
```
┣ 📓 Web_Scrapping_Process.ipynb  
┣ 📓 Data_Cleaning_&_Visualization.ipynb  
┣ 📊 ESPN_Cricinfo_Analysis.pptx  
┣ 📄 README.md  
```
---

## 🎯 Project Objectives

- Scrape T20I player statistics from ESPN Cricinfo  
- Extract player performance details (Runs, Matches, Strike Rate, Avg, 50s, 100s)  
- Convert scraped HTML tables into structured Pandas DataFrames  
- Clean and preprocess the data for accuracy  
- Prepare the dataset for Exploratory Data Analysis (EDA)

---

## ❓ Key Analytical Questions

1. How can we extract structured data from ESPN Cricinfo using BeautifulSoup?  
2. What data cleaning steps are needed for scraped HTML tables?  
3. How do we convert text-based scraped values into numeric formats?  
4. What initial insights can be gained from T20I batting statistics?  
5. How can the cleaned dataset be used for advanced analytics and dashboards?

---

## 📊 Insights Summary

### 🔹 Player Performance
- Extracted variables include: **Runs, Matches, Average, Strike Rate, 50s, 100s, Country**  
- Players with more matches tend to show better consistency  
- Strike rate above **140** indicates strong aggressive batting capability  

### 🔹 Country-wise Performance
- India, England, Pakistan, and West Indies dominate top performer charts  
- Top cricketing nations contribute the highest run aggregates  

### 🔹 Milestones
- 50s are significantly more common than 100s in T20Is  
- Only a handful of players reach multiple centuries  

### 🔹 Data Cleaning Highlights
- Removed unwanted characters and symbols  
- Split player names and country names into separate columns  
- Converted mixed data types into numeric format  
- Handled missing or inconsistent values  

---

## 🛠 Tech Stack

- **Python**  
- **Libraries:** Requests, BeautifulSoup, Pandas, NumPy  
- **IDE:** Jupyter Notebook  
- **Visualization:** Matplotlib, Seaborn (for later EDA)

---

## 🚀 Future Enhancements

- Automate scraping periodically  
- Add scraping of ODI and Test records  
- Extract bowling, fielding, and match-wise stats  
- Build an interactive Power BI or Tableau dashboard  
- Combine multi-format datasets for deep cricket analytics  

---

## 👤 Author

**Rushi Thorat**  
_Data Science & AI Learner_

If you find this project helpful, consider ⭐ starring the repository!
