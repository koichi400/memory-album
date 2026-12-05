# memory-album

Source code and generation pipeline for a curated memory album of our life together, built from Google Photos Takeout exports.

- `index.html` — Album page source, a single self-contained file deployed as a static page and served privately to the two owners only (the serving address is intentionally not documented here)
- `pipeline/` — Scripts that sort, curate, and chapter the Takeout exports
- `data/` — Where chapter data lives locally (real data is excluded via .gitignore and never committed)

This repository contains code only and is public by design. Configuration values are never embedded in code; they are read from environment variables or external files (.env is gitignored).
The actual photos and videos, and the chapter data (dates, places, GPS), are not stored in this repository — media lives in Amazon Photos / MEGA, and chapter data stays local.
