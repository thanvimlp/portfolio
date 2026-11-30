# Recent Content Patterns in Indian Finance YouTube

An Excel project that examines what 50 selected Indian finance YouTube channels published in the 72 hours before a data collection on 20 November 2026. It compares topics, publishing activity across channels, video formats, and public performance metrics.

## Analysis scope and findings

| Measure | Result |
| --- | ---: |
| Unique videos in the full snapshot | 4,981 |
| Selected channels | 50 |
| Videos in the 72-hour window, across formats | 378 |
| Channels posting in the 72-hour window | 39 of 50 |
| Recent uploads from the top four channels | 223 of 378 (59.0%) |

- **Finance and economy news led the classified topics.** It accounted for 60 of the 378 recent videos, followed by stocks and investing (46) and mutual funds and SIPs (38). Another 184 videos (48.7%) fell into the **Other / Unclear** classification bucket.
- **Publishing activity was concentrated.** moneycontrol, Zee Business, CNBC Awaaz, and ET Now Swadesh contributed 223 recent uploads. All four hit the 100-video collection cap, which limits comparisons across channels and rolling periods.
- **The rolling 24-hour bands had 276, 50, and 52 videos**, from most recent to oldest. With the four capped channels excluded, the counts were 53, 50, and 52. The change shows how much the collection cap shapes the observed distribution.

## Dashboard

The screenshot shows the workbook filtered to **Regular** videos with capped channels **included**. It displays **223 recent videos from 30 channels**, with **154 uploads (69%)** from the four capped channels. The matching count of 223 in the all-format table is a separate measure: the total uploaded by the four leading channels across formats.

![Excel dashboard showing the Regular-video filter, recent topic and channel counts, format and duration charts, and an IST publishing heatmap](screenshots/dashboard.png)

Open the **Dashboard** tab in Excel to explore the video-type and capped-channel filters. The recent topic and channel summaries respond to these controls. The format, duration, and publishing-time charts provide broader snapshot context.

## Workbook structure and method

| Tab | What it contains |
| --- | --- |
| `README` | Workbook guide, collection notes, and metric definitions |
| `Raw_Data` | The imported public YouTube video and channel metadata |
| `Clean_Data` | Derived fields for recency, duration, topic, approximate views per day, and engagement |
| `Topic_Codebook` | Topic definitions, keyword rules, and manual overrides |
| `Analysis` | Formula-based summaries, performance comparisons, and data-quality checks |
| `Dashboard` | Filterable charts and tables for exploring the snapshot |

The analysis checked video IDs for duplicates, classified videos using title keywords with descriptions as a fallback, and manually reviewed titles in the 72-hour window. Excel formulas, including `COUNTIFS`, support the topic and channel summaries. Views per day is approximated by dividing views by the video's age in days, with a minimum denominator of one day. Engagement is calculated as likes plus comments divided by views where the required counts are available.

## Interpretation limits

- The sample represents publishing activity from selected channels at one point in time. Public views, likes, and comments provide descriptive context. Audience demand and growth would require additional evidence.
- The workbook assumes UTC for the collection timestamp. It flags 197 rows for future or time-zone checks and one unreadable timestamp. Treat the publishing-time heatmap as exploratory.
- The clean data labels 48 rows **Need Review**, while the format summary and presentation label that group **Live**. Treat the format of those rows as unresolved. **Shorts Candidate** is also a workbook classification.

## Project files

- [Excel workbook](Indian-Finance-YouTube-72hr-Analysis.xlsx) — Open in Excel and start on the **Dashboard** tab. The workbook includes the imported metadata and analysis.
- [Presentation PDF](Recent-Content-Patterns-in-Indian-Finance-YouTube.pdf) — Nine-page summary of the method, findings, and limitations.
- [Dashboard screenshot](screenshots/dashboard.png) — A static preview of the Regular-video dashboard view.
