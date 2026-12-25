# Film Analyzer (`film-analyzer`)

A static web app that lists a personal movie archive in a single view, featuring **short spoiler-free synopses**, posters, and **similar popular movie recommendations**.

🌐 **Live Site (GitHub Pages):** https://gokayyilmaz.github.io/film-analyzer/

## Features

- **Instant search:** Search by title, cast, similar movies, or synopsis (with Turkish character support).
- **Filtering:** Filter by genre and year, or click any genre/similar-movie tag for quick filtering.
- **Sorting:** Sort by title (`A → Z`, `Z → A`) and release year (`Newest → Oldest`, `Oldest → Newest`).
- **Spoiler-free synopses:** Short, 3-sentence summaries for all 36 movies designed for quick scanning.
- **Poster preview:** Click any poster to inspect it in a full-size modal view.
- **Responsive dark UI:** Works smoothly across desktop, tablet, and mobile screens.

## Project Structure

```text
.
├── index.html   # App UI, styles, search/filter logic, and embedded movie data
├── movies.json  # Movie catalog data (36 movies: title, year, genres, cast, synopsis, similar)
└── posters/     # Movie poster images
```

## Local Usage

No build step or dependencies are required. After cloning the repository, open `index.html` directly in your browser or serve it locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Roadmap & Notes

Upcoming ideas and improvements are tracked in [GitHub Issues](https://github.com/gokayyilmaz/film-analyzer/issues).
