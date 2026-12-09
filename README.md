# Historical Trends in Popular Music

Interactive Tableau dashboards exploring how the sound of popular music changed from 1980 to 2020, covering audio features and genres over time, and how Billboard Hot 100 hits differ from non-hits. Built using Python for data preparation and Tableau for interactive visual analytics, with approximately 13,900 songs across four interactive visualizations.

Team project (Berkeley MIDS W209, Data Visualization) by Anstonia Ma, Amanda Ly, Esther Chen, and Sumedh Shah.

**My contribution:** conceived the project idea, identified and sourced the underlying data, and designed the "Audio Feature Trends of Hit vs Non-Hit Songs" visualization. Anstonia, Amanda, and Esther designed the other three.

**Live demo:** [Interactive Tableau story](https://public.tableau.com/views/w209FinalProjectCombined-HistoricalTrendsinPopularMusic/Story1)

**Video walkthrough:** [YouTube](https://www.youtube.com/watch?v=ld_n3jR6Fmc) — It demos the dashboards; the Berkeley site shown in the video has since been taken down, so use the Tableau link above for the live demo.

**Presentation:** [W209_Final_Presentation.pdf](reports/W209_Final_Presentation.pdf)

**Final report:** [W209_Final_Report.pdf](reports/W209_Final_Report.pdf)

**Note**: the original Berkeley-hosted Flask site (`apps-summer22.ischool.berkeley.edu/...`) has been taken down. The Tableau demo above is the live version — it is hosted on teammate Esther Chen's Tableau Public account.

## Screenshots

![Audio Features Trend Over Time](assets/w209_audio_features_trend.png)

![Song Distribution and Popularity](assets/w209_song_distribution.png)

## What it does

Four interactive views in Tableau:

- **Audio Features Trend Over Time** — radar + line charts for danceability, energy, valence, acousticness, speechiness, and liveness, by genre and year
- **Song Distribution and Popularity** — songs released over time, percentage of hits, and genre distribution
- **Song Exploration of Audio Features** — find songs similar to a favorite by audio-feature values, artist, genre, and year
- **Audio Features Trend of Hit vs Non-Hit Songs** — Billboard Hot 100 hits vs. non-hits, by genre and year

## Data

- Spotify songs, 1980–2020: song, artist, genre, and audio features (danceability, energy, valence, acousticness, speechiness, liveness, instrumentalness, tempo, duration)
- Billboard Hot 100 charts: used to label songs as hits vs. non-hits

Cleaned data is in `data/processed/songs_charts_all_language.csv` (~13,900 rows). Raw files are in `data/raw/`. Cleaning steps are in `src/data/data_cleansing.ipynb`.

## Reproducing it

The cleaned data and cleaning notebook are in this repo. The Tableau workbook itself is not in this repo — the live version is the Tableau Public story linked above.

# Project Organization

    ├── LICENSE
    ├── README.md          <- The top-level README describing the project aims
    ├── data
    │   ├── external       <- Data from third party sources.
    │   ├── interim        <- Intermediate data that has been transformed.
    │   └── processed      <- The final data set.
    ├── reports            <- Generated analysis as HTML, PDF, LaTeX, etc.
    └── src                <- Source code for use in this project.
        └── data           <- Scripts to download or generate data.
        └── webpage        <- Python and HTML code used to generate webpage.

Repository structured based on [cookiecutter data science](https://drivendata.github.io/cookiecutter-data-science).
