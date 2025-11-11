# 📱 Instagram Virality Dashboard – India (Power BI Project)

**Author:** Devendra Kumar

## 🎯 Objective
Analyze Instagram content performance across India by **category**, **age**, **gender**, **language**, and **state** to identify what drives **virality**.

## 🧩 Files in this repo
- `Instagram_Virality_Dashboard.pbix` – Power BI report (build locally using instructions below)
- `Instagram_Data_India_300.xlsx` – main dataset (300 realistic synthetic rows for India)
- `Instagram_Data_India_300.csv` – same dataset as CSV (optional)
- `README.md` – this guide
- `Insights_Summary.txt` – key findings for quick reference

## 📦 Dataset
Columns:
- `Post_ID`, `Category`, `Post_Type`, `Likes`, `Comments`, `Shares`, `Reach`
- `Age_Group`, `Gender`, `State`, `City`, `Language`
- `Hashtags`, `Caption_Length`, `Post_Day`, `Follower_Count`, `Is_Viral`, `Post_Date`
- Derived in Power Query or DAX: **Engagement Rate** = `(Likes + Comments + Shares) / Reach`

Notes:
- Categories include Fashion, Food, Travel, Tech, Fitness, Finance, Meme, Music
- Indian states & cities: Maharashtra/Mumbai, Delhi, Karnataka/Bengaluru, etc.
- Languages: English, Hindi, Tamil, Telugu, Bengali, Gujarati
- Data is **synthetic** but pattern-aware (Reels & Memes trend higher, 19–25 age boosts engagement)

## 🛠️ Build the report (Power BI Desktop)
1. Open **Power BI Desktop**.
2. **Get Data → Excel** → select `Instagram_Data_India_300.xlsx`.
3. **Transform Data**:
   - Ensure numeric/text data types
   - Add column: `Engagement Rate = (Likes + Comments + Shares) / Reach`
   - Close & Apply
4. **Create Measures (Modeling → New measure):**
```DAX
Viral % =
DIVIDE(
    CALCULATE(COUNTROWS(Sheet1), Sheet1[Is_Viral] = "Yes"),
    COUNTROWS(Sheet1)
)

Avg Engagement Rate = AVERAGE(Sheet1[Engagement Rate])
```
5. **Overview page (recommended visuals):**
   - Cards: **Total Posts**, **Viral %**, **Avg Engagement Rate**
   - Clustered column: **Average Engagement by Category**
   - Map: **Average Engagement Rate by State** (Location = State, Size = Avg Engagement Rate)
6. **Demographics page:**
   - Avg Engagement by **Age Group**, **Gender**, **Language**
   - Stacked column: **Category** (Axis) vs **Engagement Rate** (Values: Average) by **Age Group** (Legend)
   - Slicers: **State**, **Category**, **Language**
7. **Insights page:** add text boxes summarizing the key findings (see `Insights_Summary.txt`).
8. **Theme:** View → Themes → choose *Executive* or *City Park*.
9. Save as `Instagram_Virality_Dashboard.pbix`.

## ✨ Key Insights (from sample data)
See `Insights_Summary.txt` for a concise list. Highlights:
- **19–25** is the most engaging segment.
- **Reels** & **Memes/Travel/Fashion** categories show higher virality.
- **Hindi** content performs strongly in Tier-1 & Tier-2 cities.
- Top states by engagement: **Maharashtra**, **Delhi**, **Karnataka**.
- Weekend **6–9 PM** window trends higher for engagement.

## 📄 License
MIT – free to use for learning and portfolio purposes.

## 🙌 Acknowledgements
Synthetic dataset generated for educational purposes.
