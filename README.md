# Web-Scraper

A Python script that collects job listings from a web page and saves them to an Excel spreadsheet.

It reads [Fake Python Jobs](https://realpython.github.io/fake-jobs/), a practice site made for learning web scraping, so the listings are not real jobs.

## What it collects

Each row in the spreadsheet is one job, with these columns:

| Title | Company | Location | Date Posted | Apply Link |
| --- | --- | --- | --- | --- |

## Run it

You need Python 3.

```
pip install requests beautifulsoup4 pandas openpyxl
python scraper.py
```

This creates `jobs.xlsx` in the current folder. Running it again replaces that file.

## How it works

1. `fetch_page` downloads the page with Requests, and stops with an error if the download fails.
2. `parse_jobs` finds each job card in the HTML with Beautiful Soup and picks out its details.
3. `save_to_excel` writes the results to a spreadsheet with pandas.

To scrape a different site, change `URL` and update `parse_jobs` to match that page's HTML. Check the site's terms and `robots.txt` first.

## Ideas for later

- Filter jobs by keyword or location
- Skip a listing with missing details instead of stopping
