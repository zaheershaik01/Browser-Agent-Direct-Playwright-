# Browser assistant: simple project guide

This folder uses Direct Playwright. It has three features: website browsing, document reading (Chandra OCR), and the NMC College and Course Search.

## Files

| File in src/ | Job |
| --- | --- |
| agent.mjs | General browsing: ask the model for a browser action, check it, run it, and read the result. |
| safety.mjs | Check the browsing agent's requested tools and addresses. |
| nauip.mjs | Connect to the AI service and handle model responses/retries. |
| ocr-pdf.mjs | Read document options, optionally ask a question, and save reports. |
| ocr.mjs | Read PDF text directly; use the image reader for scanned pages. |
| college-search.mjs | Collect search filters, ask for anything missing, fill https://nmc.org.in/information-desk-college-and-course-search, click View Results, fetch all result rows, print and save them. |

`search.example.json` is a sample filter file. Copy it to `search.json` (kept out of Git) and edit it.

## College and Course Search

The page has six filters. The agent needs an answer for **every one** of them; "all" is a valid answer.

| Filter | What you give | Notes |
| --- | --- | --- |
| Course Name | e.g. `MBBS`, `M.D. Anaesthesiology` | 134 courses, read live from the page |
| Year | e.g. `2026-27` | 2014-15 to 2027-28 |
| State | e.g. `Andhra Pradesh` | |
| Management | `all`, `government`/`govt`, `private`/`pvt` | |
| University | e.g. `NTR`, or `all` | List is narrowed by the chosen state |
| College Name | e.g. `RVS`, or `all` | List is narrowed by state and university |

You do **not** need to supply the full option lists. The agent reads the real dropdown options from the website each run. Partial names work; if a name matches several options, the agent shows a numbered list and asks you to pick. If something is missing or not found, it asks (or, with `--no-prompt`, stops and lists what is missing).

Flow: your filters -> check against live options -> ask for missing/unclear ones -> fill page (state reloads university/college lists) -> confirm -> View Results -> fetch every page of results -> show table -> save JSON, CSV and screenshot in `artifacts/`.

The page has no CAPTCHA and the agent only reads; nothing is submitted to NMC.

### Headless vs visible

- `npm run search` runs headless and sets dropdowns through the page's own code (fast).
- `npm run search:show` (same as `--show`, `--headed` or `--allow-actions`) opens a maximised Chromium window and does every step with real clicks and typing. If a dropdown can't be clicked, it falls back to the headless method for that field and tells you.
- After the results appear in visible mode, the terminal offers:
  - `n`: start a new search (the agent asks for the filters again),
  - `r`: you changed filters in the browser yourself; the agent clicks View Results, fetches every row and saves them,
  - Enter: finish and close the browser.
- With `--no-prompt --show`, the window stays open until you close it.

## Main commands

| Command | Purpose |
| --- | --- |
| npm run search | Ask for every filter, then search. |
| npm run search -- --course MBBS --year 2026-27 --state "Andhra Pradesh" --management private --university all --college all | Search with everything given; no questions. |
| npm run search -- --data search.json | Use a saved filter file; missing keys are asked. |
| npm run search -- --ask "private MBBS colleges in Andhra Pradesh" | The AI model reads your sentence; the agent asks for what it left out. |
| npm run search:show | Visible browser: the agent opens each dropdown, types, picks the option, ticks Management and clicks View Results on screen. The window stays open afterwards. |
| npm run search:show -- --course MBBS --state andhra | Visible mode with some filters given; it asks for the rest. |
| npm run search:show -- --slow 400 | Slower on-screen actions (milliseconds; default 150). |
| npm run search -- --max-rows 5000 | Fetch more rows (default 1000). |
| npm run search -- --help | Show all search options. |
| npm start -- "YOUR TASK" | Browse/read a website. |
| npm run models | List model names from your configured service. |
| npm run ocr -- "PDF_URL" | Extract a supported document. |
| npm run ocr -- --ask "Summarise this document" "PDF_URL" | Extract it and request a summary. |
| npm run install-browser | Install Playwright's Chromium if needed. |
| npm ci | Restore dependency versions from the lockfile. |

Note: when a Year is selected, the NMC site itself returns no seat/recognition values, so those columns are blank.
