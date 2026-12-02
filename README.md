# 📊 Data Jobs Salary Dashboard

An end-to-end data analysis project built during **Alura's Data Immersion** program: data cleaning with Pandas, exploratory data analysis, and an interactive **Streamlit** dashboard that lets anyone explore salaries in the data field.

🔗 **Live app:** https://projeto-dados-alura.streamlit.app/

> The app is hosted on Streamlit Community Cloud and goes to sleep after a period without visits. If it is asleep, click **"Yes, get this app back up!"** and wait a few seconds, or check the screenshots below.

<img width="1853" height="776" alt="Dashboard overview: filters, KPI cards and charts" src="https://github.com/user-attachments/assets/271aef7b-d3ab-4938-9480-deed68652981" />

---

## 🎯 Goal

Clean and explore a public dataset of salaries for data-related jobs (2020–2025) and present the results in a way that a non-technical user can filter and interpret on their own.

## 📂 Dataset

- Source: public `salaries.csv` dataset provided in the Alura course ([guilhermeonrails/data-jobs](https://github.com/guilhermeonrails/data-jobs)).
- **133,339 records** after cleaning, with year, seniority, contract type, job title, salary (local currency and USD), employee residence, remote ratio, company location and company size.

## 🧹 Data Cleaning (`datacleaning.py`)

- Renamed all columns to clear, consistent names.
- Mapped coded values to readable labels (seniority, contract type, remote ratio, company size).
- Removed the few rows with missing values.
- Converted `year` from float to integer.
- Converted ISO-2 country codes to ISO-3 with `pycountry`, so the countries can be plotted on a choropleth map.

## 🖥️ Interactive Dashboard (`app.py`)

The Streamlit app includes:

- Sidebar filters by **year**, **seniority**, **contract type** and **company size**.
- KPI cards: average and maximum annual salary in USD, number of records and most frequent job title.
- Charts built with Plotly:
  - Top 10 job titles by average salary
  - Salary distribution (histogram)
  - Share of remote, hybrid and on-site work
  - Average Data Scientist salary by country (world map)
- A detailed data table with the filtered records.

> The dashboard interface and category labels are in Portuguese, since the project was built for a Brazilian audience.

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

Python · Pandas · Plotly · Streamlit · pycountry

## ▶️ How to Run Locally

```bash
git clone https://github.com/beatrizgba/imersao_dados_alura.git
cd imersao_dados_alura
pip install -r requirements.txt
streamlit run app.py
```

## 📸 More Screenshots

<img width="1521" height="465" alt="Charts" src="https://github.com/user-attachments/assets/0f42e1d8-056a-4f16-924a-15be9d723c15" />
<img width="1530" height="484" alt="Detailed table" src="https://github.com/user-attachments/assets/00d72f71-d51a-4da5-9aee-69ad69ef5b39" />

## 👩‍💻 Author

**Beatriz Almeida** · [LinkedIn](https://www.linkedin.com/in/beatrizgbalmeida/) · [GitHub](https://github.com/beatrizgba) · [Email](mailto:beatrizgbalmeida@gmail.com)
