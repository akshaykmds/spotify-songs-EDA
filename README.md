# Spotify Songs EDA

Exploratory data analysis of Spotify track popularity across playlist genres, subgenres, and audio features.

The project looks at how popularity changes by genre, and whether features such as danceability, energy, acousticness, instrumentalness, and loudness line up with track popularity.

## Notebook

Open [`Spotify_songs_EDA.ipynb`](Spotify_songs_EDA.ipynb).

The notebook covers:

1. Loading the data
2. Initial exploration
3. Treatment of variables
4. Summary statistics
5. Marginal distributions
6. Relationships among variables
7. Relationships grouped by genre and subgenre
8. Findings and discussion

## Dataset

The analysis uses the TidyTuesday Spotify songs dataset from January 21, 2020.

- Source: [TidyTuesday Spotify songs](https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-01-21)
- File loaded in the notebook: `https://raw.githubusercontent.com/rfordatascience/tidytuesday/master/data/2020/2020-01-21/spotify_songs.csv`

The file has 32,833 rows and 23 columns. Each row is a track on a Spotify playlist, with popularity, genre, subgenre, and audio features.

The six playlist genres are pop, rap, rock, latin, r&b, and edm.

## Questions

- Do some playlist genres and subgenres have higher track popularity than others?
- Are danceability, energy, acousticness, instrumentalness, and loudness associated with popularity?
- How are major and minor modes distributed across genres?
- Do those feature and popularity relationships change by genre or subgenre?
- Which of the examined variables show the strongest association with popularity?

## Findings

Track popularity is not explained well by any single audio feature. The correlations with danceability, energy, acousticness, instrumentalness, and loudness are weak.

Playlist genre and subgenre show clearer differences. Pop and latin tracks tend to have higher popularity, while EDM tends to be lower. Major mode is more common than minor mode across genres, but a few subgenres lean minor, including neo soul, hip hop, trap, big room, and progressive electro house.

At the subgenre level, the feature relationships are mixed. Instrumentalness is often negatively associated with popularity. Loudness is more positively associated in some Latin-related subgenres. Danceability is more positive in some pop and rap subgenres, and mostly flat elsewhere.

Overall, popularity looks more useful to study by group than from one global audio-feature relationship.

## Setup

```bash
git clone https://github.com/akshaykmds/spotify-songs-EDA.git
cd spotify-songs-EDA
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Spotify_songs_EDA.ipynb
```

The notebook reads the CSV from the TidyTuesday GitHub URL, so you need an internet connection the first time you run it.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
