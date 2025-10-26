# 🎶 Top 50 World Songs Analysis - Power BI Dashboard

## 🚀 Project Overview

**Top 50 World Songs Analysis** is a **Power BI project** that provides a **Spotify-style interactive dashboard** that analyzes the world's top 50 songs, providing insights into popularity trends, artist performance, song duration, album types, and more.  
The interactive dashboards allow you to explore global music trends, discover top-performing artists, and understand factors that influence song popularity.  

---

## 🖥️ Dashboard Preview  
![Top 5 Songs Dashboard Preview](Top_50_Songs_Dashboard_Preview.png)

---

## 🔗 Live Preview
([Live Dashboard](https://app.powerbi.com/groups/me/reports/6f488f63-d999-48c2-ab0a-da9f28644e28/eed69cbca951896153f3?experience=power-bi))

---

## 📊 Key Features & Insights

- 🎧 **Spotify-Themed Design** – Sleek dark UI replicating Spotify’s look.
- 👩‍🎤 **Artist Insights** – Track top-performing artists and their song counts.
- 💿 **Album Analysis** – Distinguish between album types and popularity levels.
- 📈 **Monthly Popularity Trends** – Line chart showing changes in song popularity over time.
- 🕒 **Duration & Popularity Metrics** – Average duration and popularity of tracks visualized dynamically.
- 🔄 **Dynamic Navigation Tabs** – Seamless page navigation (`Home`, `Overview`, `Artists`, `Songs`).
- 🧠 **Interactive Filters** – Filter data by artist, album type, and month/quarter.

---

## 🗂 Dataset

- **Dataset Name:** `Top 50 World.csv`
- **Source:** Spotify Charts / Kaggle (Top 50 Global Songs)
- **The dataset contains metadata for the top 50 world songs:**

| Column | Description |
|--------|-------------|
| `date` | Chart or streaming date |
| `position` | Song rank on the chart |
| `song` | Song title |
| `artist` | Artist name |
| `popularity` | Popularity score (0-100) |
| `duration_ms` | Song duration in milliseconds |
| `album_type` | Type of album (single, album, compilation) |
| `total_tracks` | Total tracks in the album |
| `release_date` | Original release date of the song |
| `is_explicit` | Explicit content flag (True/False) |
| `album_cover_url` | Album cover image URL |

---

## ⚙️ Power BI Measures Included

  - Total Songs  
  - Distinct Artists  
  - Average Duration  
  - Average Popularity, Max, Min
  - Popularity by Month/Album Type  
  - Total & Average Tracks per Album  
  - Explicit/Non-Explicit Song Counts and %  
  - Average Position & Top 10 %  
  - Most Frequent Artist  
  - Latest / Oldest Release Year, Average Song Age 

  *(Full DAX measures are available in `docs\DAX_Measures.md` for reference.)*

---

## 🖥️ Dashboard Pages

- **Home** – Introduction & design overview
- **Overview** – KPIs, song & artist metrics (main dashboard)
- **Artists** – Detailed artist performance & ranking
- **Songs** – Song-level insights with popularity and duration trends

---

## 📂 Project Structure
```
TuneTrends Top 50 Global Songs Analytics/
│
├── data/
│   └── Top 50 World.csv
│
├── dashboard/
│   └── Top 50 World Songs Analysis.pbix
│
├── images/
│   └── Top 50 Songs Dashboard Preview.png
│ 
├── docs/
│ └─ docs\DAX_Measures.md
│
└── README.md
```

---

## 📈 Insights You Can Explore

- Which artists dominate the Top 50 globally?  
- Do explicit songs perform better than non-explicit songs?  
- How does song duration affect popularity?  
- Are singles or full albums more likely to chart?  
- How does the release year affect chart performance?  

---

## 🔧 How to Use

1. Clone or download the repository.  
2. Open `Top 50 World Songs Analysis.pbix` in **Power BI Desktop**.  
3. Load the dataset from the `Top 50 World.csv` folder if prompted.  
4. Explore the dashboards and interact with filters for artists, dates, and album types.  

---

## 🛠 Technologies Used

- **Power BI Desktop** (Data visualization & interactive dashboards)  
- **DAX** (Measures & KPIs for analytics)  
- **CSV** (Dataset format)  

---

## 👤 Author
**Shadan Tech**   
_Data Analyst_
🔗 [LinkedIn Profile](http://www.linkedin.com/in/shadantech)  
🔗 [Tableau Public Profile](https://public.tableau.com/app/profile/shadan.sarfaraz/vizzes)
🔗 [Newsletter](https://shadantech.substack.com/)

---

## ⭐ Show Your Support

If you found this project insightful, give it a **⭐ Star** on GitHub — it helps others discover it too!  
Connect on **LinkedIn** for more Power BI, Tableau, and Data Analytics projects.
