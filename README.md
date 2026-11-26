# Social Media Virality & Engagement Analytics (Power BI)

An end-to-end **Business Intelligence & Analytics** project built in **Microsoft Power BI** to uncover what drives organic engagement and virality across **Facebook**, **Instagram**, and **Twitter** (`social_media_engagement1`).

> *"The data speaks."* — Turning raw social engagement metrics into actionable content, timing, and sentiment decisions.

---

## Business Goal
**Maximize organic engagement and virality efficiency** by identifying which platforms, content formats (`poll`, `carousel`, `video`, `image`, `text`), publishing windows (days, time slots, and seasonal months), and sentiment tones (`positive`, `negative`, `neutral`) generate the highest engagement per post and strongest share/comment momentum.

---

## Data Preparation & Modeling Highlights
* **Safe Date/Time Parsing:** Handled `post_time` stored as text strings (e.g., `MM/DD/YYYY HH:MM`) via locale-aware conversion / text-parsing logic to extract `Post Hour`, `Time Slot` (`Morning`, `Afternoon`, `Evening`, `Late Night`), and a clean date field linked to a dedicated `Calendar` table.
* **Post Tier Classification:** Segmented posts into performance tiers (`🔥 Viral Hit`, `💎 Hidden Gem`, `👍 Crowd Pleaser`, `📉 Low Performer`) based on `likes` and `shares` relative to dataset averages, alongside engagement tiering (`Normal_Post`, `Super Post`, `Ultra Post`).
* **Custom DAX Measures:** Built reusable metrics including:
  * `Total Posts` & `Total Engagement` (`likes + comments + shares`)
  * `Avg Engagement per Post`
  * `Weighted Virality Score` (`SUMX` weighting `likes * 1`, `comments * 3`, and `shares * 5` divided by total posts)

---

## Dashboard Structure & Key Insights
1. **Publishing Cadence Across Time Slots (Donut Chart):** Publishing volume is fairly balanced across dayparts (~24%–26% per slot: Late Night, Afternoon, Morning, Evening).
2. **Monthly Virality Trajectory by Platform (Line Chart):** Instagram and Facebook alternate leadership with seasonal peaks (including strong mid-to-late-year momentum for Facebook up to September and a sharp November spike for Instagram), while Twitter stays lower overall.
3. **Publishing Volume vs. Engagement Efficiency by Day (Combo Chart):** **Sunday** stands out with the highest average engagement per post (~3.5K) on moderate post volume, whereas **Monday** sees the lowest average engagement.
4. **Post Volume by Platform: Weekdays vs. Weekends (Stacked Column Chart):** Weekday posting dominates across all platforms, while Twitter has a comparatively larger weekend share.
5. **Engagement Breakdown by Sentiment Tone (Clustered Bar Chart):** Positive posts lead total likes (~110K+), while negative posts generate share volume (~15K) close to positive posts (~16K) and well above neutral (~10K).
6. **Average Engagement by Content Format (Treemap):** **Polls** lead average engagement per post, followed by **carousels** and **videos**, while **text** and **image** posts trail behind.

---

## Tech Stack & Tools
* **BI & Visualization:** Microsoft Power BI Desktop (DAX, Power Query, Conditional Formatting, Custom Tooltips & Drill-throughs)
* **Dataset:** Social Media Trends & Engagement Dataset (`Facebook`, `Instagram`, `Twitter`)

---

## Suggested Repository Structure
```text
social-media-virality-powerbi-analytics/
├── data/
│   └── social_media_engagement1.csv
├── powerbi/
│   └── social_media_virality_dashboard.pbix
├── dax/
│   ├── measures.dax
│   └── calculated_columns.dax
├── assets/
│   └── dashboard_overview.png
└── README.md
