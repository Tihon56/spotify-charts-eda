# Dataset

The source link comes from the original notebook. Obtain the CSV from the dataset page, extract it if necessary and place it at `data/data.csv` relative to the repository root. [Spotify Global Chart Totals & Lyrics on Kaggle](https://www.kaggle.com/datasets/batudev/spotify-global-chart-totals-and-lyrics)

The original notebook describes coverage from 29 September 2013 to 23 July 2026. The CSV contains aggregate records and has no dates for checking these endpoints. The analyzed file is UTF-8, comma-separated, with 8,058 data rows. A newer download may give different results. Its SHA-256 fingerprint is:

```text
C2E3368ABB001E54AB559C911487132615F0DA1F8528EA33827635D4213BBA4F
```

| Column | Meaning |
| --- | --- |
| artist and title | Combined artist and track label as supplied |
| wks | Number of weeks on the chart |
| t10 | Weeks in the top ten |
| pk | Best chart rank (1 is the highest) |
| x? | Reported weeks at the peak rank, encoded as e.g. `(x2)` when present |
| PkStreams | Highest stream count for one chart week |
| total | Streams accumulated during chart weeks |
| artist name | Artist parsed from the combined label |
| song name | Track title parsed from the combined label |
| lyrics | Song text, missing for some entries |

The notebook derives `peak_weeks` from the peak marker or a one-week chart stay. The original CSV has no such column. Repeated labels and incomplete parsed names are retained.

The CSV contains song lyrics. Redistribution rights for the dataset and lyric texts have not been verified. Obtain the data directly from the source for your own permitted use.
