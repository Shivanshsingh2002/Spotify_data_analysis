# Spotify Data Analysis | Advanced SQL Project

## Project Overview

This project explores Spotify music data using PostgreSQL to identify patterns in track performance, artist popularity, album characteristics, and streaming-platform engagement.

The analysis is structured around 13 business questions, progressing from basic data retrieval and aggregation to advanced SQL techniques such as Common Table Expressions (CTEs), window functions, and subqueries.

## Dataset Information

- **Dataset:** Spotify Cleaned Dataset
- **Rows:** 20,594
- **Columns:** 24
- **Database:** PostgreSQL
- **Source file:** `spotify_cleaned_datatset.csv`

### Key Columns

| Category | Columns |
|---|---|
| Track and album details | `artist`, `track`, `album`, `album_type` |
| Audio features | `danceability`, `energy`, `loudness`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`, `tempo` |
| Engagement metrics | `views`, `likes`, `comments`, `stream` |
| Video details | `title`, `channel`, `licensed`, `official_video` |
| Other attributes | `duration_min`, `energy_liveness`, `most_playedon` |

## Business Questions and SQL Solutions

The following queries are organized by difficulty. They use the column names from the supplied dataset and PostgreSQL syntax.

### Easy Level

#### 1. Retrieve the names of all tracks that have more than 1 billion streams.

```sql
SELECT track
FROM spotify
WHERE stream > 1000000000;
```

#### 2. List all albums along with their respective artists.

```sql
SELECT DISTINCT
    album,
    artist
FROM spotify;
```

#### 3. Get the total number of comments for tracks where `licensed = TRUE`.

```sql
SELECT
    SUM(comments) AS total_number_of_comments
FROM spotify
WHERE licensed = TRUE;
```

#### 4. Find all tracks that belong to the album type `single`.

```sql
SELECT *
FROM spotify
WHERE album_type = 'single';
```

#### 5. Count the total number of tracks by each artist.

```sql
SELECT
    artist,
    COUNT(*) AS total_number_of_tracks
FROM spotify
GROUP BY artist
ORDER BY total_number_of_tracks DESC;
```

### Medium Level

#### 6. Calculate the average danceability of tracks in each album.

```sql
SELECT
    album,
    ROUND(AVG(danceability)::NUMERIC, 2) AS avg_danceability
FROM spotify
GROUP BY album
ORDER BY avg_danceability DESC;
```

#### 7. Find the top 5 tracks with the highest energy values.

```sql
SELECT
    track,
    MAX(energy) AS highest_energy
FROM spotify
GROUP BY track
ORDER BY highest_energy DESC
LIMIT 5;
```

#### 8. List all tracks along with their views and likes where `official_video = TRUE`.

```sql
SELECT
    track,
    SUM(views) AS total_views,
    SUM(likes) AS total_likes
FROM spotify
WHERE official_video = TRUE
GROUP BY track
ORDER BY total_views DESC;
```

#### 9. For each album, calculate the total views of all associated tracks.

```sql
SELECT
    album,
    SUM(views) AS total_views
FROM spotify
GROUP BY album
ORDER BY total_views DESC;
```

#### 10. Retrieve the track names that have been streamed on Spotify more than YouTube.

```sql
SELECT *
FROM (
    SELECT
        track,
        COALESCE(
            SUM(CASE WHEN most_playedon = 'YouTube' THEN stream END), 0
        ) AS streamed_on_youtube,
        COALESCE(
            SUM(CASE WHEN most_playedon = 'Spotify' THEN stream END), 0
        ) AS streamed_on_spotify
    FROM spotify
    GROUP BY track
) AS platform_streams
WHERE streamed_on_spotify > streamed_on_youtube
  AND streamed_on_youtube <> 0;
```

### Advanced Level

#### 11. Find the top 3 most-viewed tracks for each artist using window functions.

```sql
WITH ranked_tracks AS (
    SELECT
        artist,
        track,
        SUM(views) AS total_views,
        DENSE_RANK() OVER (
            PARTITION BY artist
            ORDER BY SUM(views) DESC
        ) AS rnk
    FROM spotify
    GROUP BY artist, track
)
SELECT
    artist,
    track,
    total_views,
    rnk
FROM ranked_tracks
WHERE rnk <= 3
ORDER BY artist, rnk;
```

#### 12. Find tracks where the liveness score is above the average.

```sql
SELECT
    track,
    artist,
    liveness
FROM spotify
WHERE liveness > (
    SELECT AVG(liveness)
    FROM spotify
);
```

#### 13. Calculate the difference between the highest and lowest energy values for tracks in each album using a CTE.

```sql
WITH album_energy AS (
    SELECT
        album,
        MAX(energy) AS highest_energy,
        MIN(energy) AS lowest_energy
    FROM spotify
    GROUP BY album
)
SELECT
    album,
    highest_energy - lowest_energy AS energy_diff
FROM album_energy
ORDER BY energy_diff DESC;
```

## SQL Concepts Demonstrated

- Data retrieval and filtering: `SELECT`, `DISTINCT`, `WHERE`, `ORDER BY`, `LIMIT`
- Grouping and aggregation: `GROUP BY`, `COUNT`, `SUM`, `AVG`, `MAX`, `MIN`
- Conditional logic: `CASE`, `COALESCE`
- Subqueries
- Common Table Expressions (CTEs)
- Window functions: `DENSE_RANK()`, `PARTITION BY`
- Type casting and numeric rounding: `::NUMERIC`, `ROUND()`

## Repository Structure

```text
Spotify-SQL-Project/
├── spotify_cleaned_datatset.csv
├── Spotify_Analysis.sql
└── README.md
```

## Key Learning Outcomes

- Practiced translating business questions into SQL queries.
- Used aggregate functions to summarize track and artist metrics.
- Compared Spotify and YouTube streaming figures.
- Applied window functions to rank tracks within each artist.
- Used CTEs and subqueries to organize analytical logic.
- Explored audio characteristics and audience-engagement metrics.

## Conclusion

This project demonstrates how PostgreSQL can be used to analyze music-streaming data through practical business questions. It documents a progression from foundational SQL operations to more advanced analytical querying.

## Tools

- PostgreSQL
- SQL
- Git and GitHub

---

**Author:** Shivansh Singh  
**Project:** Spotify Data Analysis | Advanced SQL Project
