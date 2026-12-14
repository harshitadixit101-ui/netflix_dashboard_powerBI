# 🎬 Netflix Content Performance Dashboard (Power BI)

An interactive Business Intelligence dashboard built using **Microsoft Power BI** to analyze a dataset of **100 Indian movies across 15 genres** available on Netflix. Designed with a custom dark-mode Netflix theme (black and red palette), the report enables stakeholders to evaluate financial ROI, language distribution, director contributions, and lead actor ratings at a single glance.

![Netflix Power BI Dashboard](movie.PNG)

---

## 📊 Executive Overview (All 100 Movies)
- **Total Movies Analyzed:** 100 (across 15 genres & 5 languages)
- **Total Production Budget:** ₹12,067 Crore (~₹12K Cr)
- **Total Box Office Collection:** ₹40,007 Crore (~₹40.01K Cr)
- **Net Profit:** ₹27,940 Crore (~2.3x overall return on budget; 91 out of 100 movies recovered their cost)
- **Average Audience Rating:** 7.10 / 10

---

## 🎭 Genre-Wise Performance Breakdown

| Genre | Movies | Total Budget (Cr) | Box Office (Cr) | Net Profit (Cr) | Avg Rating | Key Highlight |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Horror** | 10 | ₹1,482 | ₹5,318 | ₹3,836 | 7.23 | Highest net profit among main genres (~2.6x ROI) |
| **Thriller** | 10 | ₹1,186 | ₹4,200 | ₹3,014 | 7.36 | Second highest profit & strong audience rating |
| **Drama** | 13 | ₹1,414 | ₹4,310 | ₹2,896 | 7.06 | Largest movie volume in the dataset |
| **Romance** | 11 | ₹1,532 | ₹3,860 | ₹2,328 | 7.04 | High box office volume led by Ranveer Singh & Imtiaz Ali |
| **Comedy** | 10 | ₹1,146 | ₹3,380 | ₹2,234 | 6.86 | Led by Rohit Shetty, Imtiaz Ali & Ranbir Kapoor |
| **Animation** | 8 | ₹824 | ₹2,920 | ₹2,096 | 7.64 | Highest average rating among major genres |
| **Crime** | 9 | ₹1,429 | ₹3,480 | ₹2,051 | 6.80 | Led by Zoya Akhtar & Ajay Devgn |
| **Adventure** | 5 | ₹666 | ₹2,547 | ₹1,881 | 6.60 | Highest ROI multiplier (~2.8x budget return) |
| **Sci-Fi** | 8 | ₹1,198 | ₹2,900 | ₹1,702 | 6.60 | Moderate financial return |
| **Action** | 8 | ₹907 | ₹2,604 | ₹1,697 | 6.81 | Strong profit (~3x return on ₹907 Cr budget) |
| **Comedy/Drama** | 4 | ₹182 | ₹1,586 | ₹1,404 | 8.18 | Highest-rated sub-genre (includes *3 Idiots*, *PK*, *Barfi!*) |

---

## 💡 Key Analytical Findings

1. **Language Dominance:** Regional Indian languages make up **76% of the dataset** (Hindi: 27 movies, Malayalam: 19, Telugu: 16, Tamil: 14), while English accounts for 24 movies. **Hindi** leads in total profit (₹8,982 Cr), average rating (7.32), and ROI (~3.4x).
2. **Top Performers (Actors & Directors):**
   - **Highest Profit Actor:** Aamir Khan (₹5,661 Cr profit across 12 films, ~3.8x return).
   - **Highest Avg Rated Actors:** Ajay Devgn (7.54), Ranbir Kapoor (7.50), and Alia Bhatt (7.45).
   - **Top Directors:** S. S. Rajamouli generated the highest total profit (₹3,860 Cr), while Rohit Shetty balanced high volume (11 films), strong ROI (~3.0x), and a 7.44 average rating.
3. **Top Blockbusters:** *Dangal* (₹1,954 Cr profit on ₹70 Cr budget), *Stree* (₹1,027 Cr), *Special 26* (₹979 Cr), *Veer-Zaara* (₹856 Cr), and *Om Shanti Om* (₹828 Cr).
4. **Budget vs. Rating Correlation:** Budget and Box Office show a moderate positive correlation (**0.57**), whereas Budget and Audience Rating show a weak negative correlation (**-0.14**), proving that higher production budgets boost revenue potential but do not guarantee higher audience ratings.

---

## 🛠️ Tools & Technical Workflow
- **Microsoft Power BI Desktop:** Interactive report design and dark-mode UI/UX.
- **Power Query Editor (ETL):** Data profiling, null/duplicate handling, text standardization (`Trim`, `Clean`), and splitting multi-genre strings (`Primary Genre` & `Genre Bridge` table with a one-to-many relationship on `Movie ID`).
- **DAX (Data Analysis Expressions):** Custom dynamic measures for `Total Movies`, `Total Budget`, `Total Box Office`, `Total Profit`, `ROI %`, and `Average Rating` with cross-filtering genre slicers.
- **Dashboard Visuals:** KPI Cards, Interactive Genre Button Slicers, Language Pie Chart, Director Donut Chart, Budget vs. Box Office Dual-Line Chart, Lead Actor Rating Bar Chart, and Rating Gauge Chart.

---

## 👩‍💻 Author
**Harshita Dixit**  
M.Sc. Data Science | Vikram University, Ujjain (Govt. Arts & Science College, Ratlam)  
[GitHub Profile](https://github.com/harshitadixit101-ui)
