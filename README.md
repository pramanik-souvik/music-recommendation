# Music Recommendation (Java, JavaFX, Weka)

![Java](https://img.shields.io/badge/Java-17%2B-007396?logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-21-1f6feb)
![Weka](https://img.shields.io/badge/Weka-3.8.6-5c2d91)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

A desktop app that recommends songs from a filtered pool using K-Means clustering. You pick a genre, an emotion and whether explicit songs are allowed. The app keeps the songs that match, clusters them on six audio features with Weka's `SimpleKMeans`, and shows three songs from the largest cluster.

It started as a small exercise in doing a bit of machine learning from plain Java instead of Python.

## How it works

1. `MusicDataset` loads `songs.csv` from the classpath and parses each row into a `Song` (quoted fields with commas are handled).
2. The JavaFX window (`MainApp`) has three drop-downs: genre, emotion and explicit (Yes/No).
3. Songs that match all three filters are turned into Weka instances with six numeric attributes: tempo, energy, danceability, loudness, liveness and positiveness.
4. `SimpleKMeans` with `k = 3` clusters them. The app returns the first three songs of the largest cluster.

There is also a console entry point, `Main`, which takes the first song in the dataset as a seed and prints its three nearest neighbours by Euclidean distance over the same six features (`Recommender.java`). It does not use Weka.

## Dataset

`app/src/main/resources/songs.csv` has about 39,000 songs (4 MB). Columns:

```
artist, song, emotion, variance, Genre, Release Date, Key, Tempo, Loudness, Explicit,
Popularity, Energy, Danceability, Positiveness, Speechiness, Liveness, Acousticness, Instrumentalness
```

The most common genres are pop, rock, folk, alternative, metal and jazz. The emotion labels in the data are joy, sadness, anger, love, fear and surprise.

## Project structure

```
music-recommendation/
├── settings.gradle.kts
└── app/
    ├── build.gradle.kts
    └── src/main/
        ├── java/com/music/recommender/
        │   ├── MainApp.java        # JavaFX UI and the K-Means recommender
        │   ├── Main.java           # Console demo (nearest neighbours)
        │   ├── MusicDataset.java   # CSV loader
        │   ├── Recommender.java    # Euclidean-distance recommender
        │   └── Song.java           # Song model
        └── resources/
            ├── songs.csv
            └── style.css
```

## Getting started

Requirements: JDK 17 or later and Gradle (tested with Gradle 9.1). Gradle downloads JavaFX 21 and Weka 3.8.6 on the first build.

```bash
git clone https://github.com/pramanik-souvik/music-recommendation.git
cd music-recommendation
gradle run
```

`gradle run` opens the JavaFX window. To only compile, use `gradle build`.

## Known limitations

- The genre and emotion drop-downs include a few values with no matching songs in the dataset (for example `edm`, `k-pop`, `r&b`, `chill`, `romantic`). Picking them shows "Not enough songs for this selection."
- The features are not normalised before clustering, so tempo and loudness dominate the distance.
- The result is the first three songs of the largest cluster, not a ranked list.

## Author

Souvik Pramanik ([@pramanik-souvik](https://github.com/pramanik-souvik))

## License

[MIT](LICENSE)
