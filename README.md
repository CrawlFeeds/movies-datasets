# Movies Dataset — 2,500 Records | CrawlFeeds

A free, structured movies dataset combining data from three sources — TMDB, Letterboxd, and Rotten Tomatoes — covering 2,500 records across English, Hindi, Korean, Spanish, French, Japanese, and more. Built for ML training, recommendation engines, NLP research, and data science projects.

**More movie and TV datasets → [crawlfeeds.com/movies-tv-datasets](https://crawlfeeds.com/movies-tv-datasets)**
**Browse full catalog → [crawlfeeds.com/data-categories/TV-shows-and-movies-datasets](https://crawlfeeds.com/data-categories/TV-shows-and-movies-datasets)**

---

## Dataset Overview

| Property | Value |
|---|---|
| Total records | 2,500 |
| TMDB records | 1,000 |
| Letterboxd records | 500 |
| Rotten Tomatoes records | 1,000 |
| Fields | 24 |
| Languages covered | English, Hindi, Korean, Spanish, French, Japanese, German, Italian, Portuguese |
| Year range | 1970 – 2026 |
| Format | CSV + JSON |
| License | CC BY 4.0 |
| Last updated | July 2026 |

---

## What Makes This Dataset Different

Most free movie datasets pull from a single source. This dataset combines three — giving you rating diversity, review perspective, and audience signal that no single source provides alone.

**TMDB (1,000 records)** — structured metadata: title, original title, release date, genre, runtime, language, country, budget, revenue, cast, director, overview, tagline, and poster URL.

**Letterboxd (500 records)** — community film ratings and reviews from Letterboxd's cinephile audience. Includes Letterboxd average rating, number of ratings, number of reviews, number of watches, and number of lists the film appears on. Particularly strong for arthouse, independent, and international cinema.

**Rotten Tomatoes (1,000 records)** — critic and audience scores. Includes Tomatometer score (critic %), audience score (%), critic consensus text, content rating (G/PG/PG-13/R), and number of critic reviews.

---

## Fields

### Core fields (all sources)

| Field | Type | Description |
|---|---|---|
| `movie_id` | string | Unique identifier prefixed by source (tmdb\_, lt\_, rt\_) |
| `title` | string | Movie title in English |
| `original_title` | string | Title in original language |
| `release_year` | integer | Year of release |
| `release_date` | date | Full release date (YYYY-MM-DD) |
| `genre` | string | Pipe-separated genre list |
| `genre_list` | array | Genres as JSON array |
| `runtime_min` | integer | Runtime in minutes |
| `original_language` | string | ISO 639-1 language code |
| `language_name` | string | Full language name |
| `production_country` | string | Primary production country |
| `production_country_code` | string | ISO 3166-1 alpha-2 country code |
| `director` | string | Director name(s) |
| `overview` | string | Plot summary text |
| `status` | string | Release status |
| `source` | string | Data source (tmdb / letterboxd / rottentomatoes) |

### TMDB-specific fields

| Field | Type | Description |
|---|---|---|
| `tmdb_id` | integer | TMDB movie ID |
| `imdb_id` | string | IMDb identifier |
| `tmdb_rating` | float | TMDB average rating (0–10) |
| `tmdb_vote_count` | integer | Number of TMDB votes |
| `cast_top5` | string | Top 5 cast, pipe-separated |
| `tagline` | string | Official movie tagline |
| `budget_usd` | integer | Production budget in USD |
| `revenue_usd` | integer | Box office revenue in USD |
| `poster_url` | string | TMDB poster image URL |

### Letterboxd-specific fields

| Field | Type | Description |
|---|---|---|
| `letterboxd_rating` | float | Letterboxd average rating (0–5) |
| `letterboxd_ratings_count` | integer | Number of Letterboxd ratings |
| `letterboxd_reviews_count` | integer | Number of written reviews |
| `letterboxd_watches` | integer | Number of members who watched |
| `letterboxd_lists` | integer | Number of lists the film appears on |
| `letterboxd_url` | string | Letterboxd film page URL |

### Rotten Tomatoes-specific fields

| Field | Type | Description |
|---|---|---|
| `rt_tomatometer` | integer | Critic score percentage (0–100) |
| `rt_audience_score` | integer | Audience score percentage (0–100) |
| `rt_critic_consensus` | string | Critic consensus summary text |
| `rt_content_rating` | string | Content rating (G / PG / PG-13 / R / NR) |
| `rt_critic_count` | integer | Number of critic reviews counted |
| `rt_url` | string | Rotten Tomatoes film page URL |

---

## Sample Records

```json
[
  {
    "movie_id": "tmdb_496243",
    "title": "Parasite",
    "original_title": "기생충",
    "release_year": 2019,
    "release_date": "2019-05-30",
    "genre": "Comedy|Drama|Thriller",
    "genre_list": ["Comedy", "Drama", "Thriller"],
    "runtime_min": 132,
    "original_language": "ko",
    "language_name": "Korean",
    "production_country": "South Korea",
    "production_country_code": "KR",
    "director": "Bong Joon-ho",
    "overview": "All unemployed, Ki-taek's family takes a special interest in the wealthy Park family...",
    "status": "Released",
    "source": "tmdb",
    "tmdb_id": 496243,
    "imdb_id": "tt6751668",
    "tmdb_rating": 8.5,
    "tmdb_vote_count": 17842,
    "cast_top5": "Song Kang-ho|Lee Sun-kyun|Cho Yeo-jeong|Choi Woo-shik|Park So-dam",
    "tagline": "Act natural.",
    "budget_usd": 11000000,
    "revenue_usd": 258710540,
    "poster_url": "https://image.tmdb.org/t/p/w500/7IiTTgloJzvGI1TAYymCfbfl3vT.jpg"
  },
  {
    "movie_id": "lt_parasite",
    "title": "Parasite",
    "original_title": "기생충",
    "release_year": 2019,
    "release_date": "2019-05-30",
    "genre": "Comedy|Drama|Thriller",
    "genre_list": ["Comedy", "Drama", "Thriller"],
    "runtime_min": 132,
    "original_language": "ko",
    "language_name": "Korean",
    "production_country": "South Korea",
    "production_country_code": "KR",
    "director": "Bong Joon-ho",
    "overview": "All unemployed, Ki-taek's family takes a special interest in the wealthy Park family...",
    "status": "Released",
    "source": "letterboxd",
    "letterboxd_rating": 4.4,
    "letterboxd_ratings_count": 987432,
    "letterboxd_reviews_count": 142810,
    "letterboxd_watches": 3241098,
    "letterboxd_lists": 218743,
    "letterboxd_url": "https://letterboxd.com/film/parasite-2019/"
  },
  {
    "movie_id": "rt_parasite",
    "title": "Parasite",
    "original_title": "기생충",
    "release_year": 2019,
    "release_date": "2019-05-30",
    "genre": "Comedy|Drama|Thriller",
    "genre_list": ["Comedy", "Drama", "Thriller"],
    "runtime_min": 132,
    "original_language": "ko",
    "language_name": "Korean",
    "production_country": "South Korea",
    "production_country_code": "KR",
    "director": "Bong Joon-ho",
    "overview": "All unemployed, Ki-taek's family takes a special interest in the wealthy Park family...",
    "status": "Released",
    "source": "rottentomatoes",
    "rt_tomatometer": 99,
    "rt_audience_score": 90,
    "rt_critic_consensus": "An urgent, brilliantly layered portrait of two families whose class struggle becomes a darkly comic thriller.",
    "rt_content_rating": "R",
    "rt_critic_count": 428,
    "rt_url": "https://www.rottentomatoes.com/m/parasite_2019"
  }
]
```

---

## Source Distribution

| Source | Records | Key fields |
|---|---|---|
| TMDB | 1,000 | Metadata, cast, budget, revenue, poster |
| Letterboxd | 500 | Community ratings, watches, lists |
| Rotten Tomatoes | 1,000 | Critic score, audience score, consensus |

---

## Language Distribution (TMDB records)

| Language | Records | % |
|---|---|---|
| English | 450 | 45% |
| Hindi | 140 | 14% |
| Korean | 100 | 10% |
| Spanish | 90 | 9% |
| French | 70 | 7% |
| Japanese | 60 | 6% |
| German | 40 | 4% |
| Italian | 30 | 3% |
| Portuguese | 20 | 2% |

---

## Use Cases

- **Multi-source rating comparison** — compare TMDB, Letterboxd, and Rotten Tomatoes scores for the same film across critic and audience perspectives
- **Recommendation engines** — rich feature set across ratings, genres, language, country, runtime, and community signals
- **NLP and text analysis** — `overview`, `tagline`, and `rt_critic_consensus` provide clean text for summarization, sentiment analysis, and embedding tasks
- **Critic vs audience analysis** — Rotten Tomatoes Tomatometer vs audience score divergence analysis
- **Cinephile vs mainstream gap** — compare TMDB/RT popularity signals with Letterboxd community reception for arthouse vs blockbuster films
- **Multilingual film research** — language distribution, cross-cultural reception, and international box office analysis
- **ML model training** — genre classification, rating prediction, content rating classification

---

## Quick Start

```python
import pandas as pd

df = pd.read_csv('movies_dataset_2500.csv')

# All three sources
print(df['source'].value_counts())

# TMDB records only
tmdb = df[df['source'] == 'tmdb']

# Rotten Tomatoes — critic vs audience gap
rt = df[df['source'] == 'rottentomatoes'].copy()
rt['gap'] = rt['rt_tomatometer'] - rt['rt_audience_score']
print(rt.nlargest(10, 'gap')[['title', 'rt_tomatometer', 'rt_audience_score', 'gap']])

# Letterboxd — most watched films
lt = df[df['source'] == 'letterboxd'].copy()
print(lt.nlargest(10, 'letterboxd_watches')[['title', 'letterboxd_rating', 'letterboxd_watches']])

# Language distribution
print(tmdb['language_name'].value_counts())
```

---

## More Movie & TV Datasets

This is a 2,500-record free sample. For larger and more comprehensive datasets:

- **Browse all movie & TV datasets** → [crawlfeeds.com/movies-tv-datasets](https://crawlfeeds.com/movies-tv-datasets)
- **Full category catalog** → [crawlfeeds.com/data-categories/TV-shows-and-movies-datasets](https://crawlfeeds.com/data-categories/TV-shows-and-movies-datasets)

Available in the full catalog:
- TMDB Movies Dataset — 500,000+ records
- Netflix Shows & Movies Dataset
- IMDb Top Rated Movies Dataset
- Box Office Revenue Dataset
- TV Series Episode Data
- Movie Reviews & Ratings Dataset
- Custom movie/TV datasets on request

---

## License

Released under **Creative Commons Attribution 4.0 (CC BY 4.0)**.

Free to use for any purpose including commercial, with attribution.

Data sourced from [TMDB](https://www.themoviedb.org/), [Letterboxd](https://letterboxd.com/), and [Rotten Tomatoes](https://www.rottentomatoes.com/). This product uses the TMDB API but is not endorsed or certified by TMDB.

---

## Citation

```
CrawlFeeds (2026). Movies Dataset — 2,500 Records [Data set].
Retrieved from https://github.com/crawlfeeds/movies-dataset
crawlfeeds.com/movies-tv-datasets
```

---

## About CrawlFeeds

[CrawlFeeds](https://crawlfeeds.com) provides structured web data and ready-to-use datasets across e-commerce, entertainment, reviews, travel, and more. 500+ datasets available for instant download.

⭐ **Star this repo** if you find it useful — helps others discover it.

Issues, suggestions, or pull requests welcome.
