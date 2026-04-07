# Spotify Streaming Data Analysis Dashboard

## Executive Summary
This project transforms raw, historical Spotify listening data into an interactive Power BI dashboard. By aggregating thousands of individual streaming events, the analysis uncovers deep insights into user consumption habits. The dashboard reveals that over the analyzed period, the user engaged in **10K total streams**, consuming **32K minutes** of music across **2K distinct artists** and **4K unique tracks**. The final report provides a clear visual narrative of listening behavior, identifying peak engagement periods and top-performing content.

## Business Problem
While Spotify provides users with "Wrapped" summaries, the raw, granular data behind those summaries often goes unutilized. For independent analysts, artists, labels, or curious users, this data holds untapped potential. The problem is twofold: raw JSON or CSV streaming history is unreadable at scale, and critical behavioral questions remain unanswered:
* What is the specific Year-over-Year (YoY) or month-to-month growth in listening engagement?
* Which days of the week or months represent peak consumption times?
* Which specific artists and tracks dominate the listening share, and by what margin?

This project solves these problems by providing a standardized analytical framework and visual dashboard to make sense of Spotify's granular streaming history.

## Methodology
The development of this dashboard followed a standard Business Intelligence lifecycle:

1.  **Data Acquisition:** Historical streaming data was requested from Spotify (typically received as JSON or CSV files) covering the user's listening history.
2.  **Data Transformation (Power Query):**
    * Imported raw files into Power BI Desktop.
    * Cleaned data types (e.g., converting milliseconds to minutes, formatting timestamps).
    * Extracted date parts (Day Name, Month Name, Year) to create hierarchical time dimensions.
3.  **Data Modeling:** Established a robust data model with calculated measures.
4.  **DAX Calculations:** Developed key measures to drive the visualizations, including:
    * `Total Streams = COUNTROWS('Fact_StreamingHistory')`
    * `Total Minutes = SUM('Fact_StreamingHistory'[MinutesPlayed])`
    * `Distinct Artists = DISTINCTCOUNT('Fact_StreamingHistory'[ArtistName])`
5.  **Dashboard Design & Visualization:** Created an interactive layout designed to answer the core analytical questions.

*(Image placeholder - Replace 'Spotify Dashboard.png' with your actual image path in the repo)*
![Final Spotify Analytics Dashboard](Spotify%20Dashboard.png)

## Skills Demonstrated
* **Data Integration (ETL):** Power Query (Cleaning, shaping, and transforming raw Spotify JSON/CSV data).
* **Data Modeling:** Creating star schema relationships between streaming facts and date dimensions.
* **Analytical Calculations:** DAX (Developing custom measures for streams, minutes, and distinct counts).
* **Data Visualization:** Dashboard Design in Power BI (KPI cards, bar charts, donut charts, area charts, and slicers).
* **Analytical Thinking:** Translating raw usage logs into behavioral insights.

## Results & Business Recommendation

### Key Analytical Results
* **Engagement Peak Month:** Listening activity hits a peak in `[Look at your chart - looks like it might be May or December]` and a trough in `[Look at your chart - looks like June or October]`.
* **Preferred Listening Days:** Most music streaming occurs on `[Look at chart - Sunday, Friday, and Saturday seem highest]`.
* **Artist Dominance:** The top artist, `[Read Artist Name, looks like The Weeknd]`, drives `[Estimate based on chart]`% of the streams within the top 5, while the next closest artist contributes `[Estimate based on next artist]`. This indicates a high level of artist loyalty.

### Business Recommendations (Hypothetical scenarios)

1.  **For Labels & Artists (Marketing):** Schedule new music releases, tours, or promotional content right before peak listening months `[Month]` to capture maximum audience engagement. Target heavily on `[Peak Day]` when users are most active.
2.  **For Spotify (Product/Retention):** Leverage the day and month name data to create personalized playlists that adapt to a user's known weekly and seasonal patterns to increase session duration and retention.

## Next Step
* **Predictive Analysis:** Integrate a forecasting model in Power BI (e.g., exponential smoothing) to predict future listening trends based on historical data.
* **Real-time API Integration:** Transition from static historical file exports to real-time analysis by connecting the dashboard directly to the Spotify Web API.
* **Genre & Sentiment Analysis:** Perform additional data transformations to analyze genres, lyrics (sentiment), and track audio features (e.g., tempo, danceability) for a more multi-layered analysis.
