# Browser-Agent Direct Playwright

A JavaScript project that uses Playwright and an AI model to interact with websites, read documents, and search the National Medical Commission (NMC) College and Course Catalogue.

## What This Project Does

This project provides three main features:

1. **Website browsing** — gives an AI model a task, such as reading or navigating a website.
2. **PDF and document reading** — downloads a document and extracts readable text or converts scanned pages into text.
3. **NMC college and course search** — fills the NMC website's search filters, collects the results, and saves them as JSON and CSV files.

The project makes repetitive browser tasks easier. Instead of manually opening every page and copying every table row, Playwright controls the browser to perform the work.

## How It Works

A typical browser task follows these steps:

1. The user enters a task or search filters.
2. The AI model interprets the request.
3. Playwright opens Chromium and controls the website.
4. The program navigates pages, fills fields, clicks buttons, or reads text.
5. The results are displayed in the terminal and saved when applicable.

The project uses:

- **JavaScript** for the application logic.
- **Node.js** to run the scripts.
- **Playwright** to open and control Chromium.
- **An AI model API** to interpret user tasks and document questions.
- **PDF.js** to extract text from PDFs.
- **Canvas support** to process scanned document images.

## Project Structure

| File or folder | Purpose |
| --- | --- |
| `src/agent.mjs` | Runs general browser and website tasks. |
| `src/safety.mjs` | Checks browser actions and addresses for unsafe behaviour. |
| `src/nauip.mjs` | Connects to the configured AI service and manages responses. |
| `src/college-search.mjs` | Searches the NMC college and course catalogue. |
| `src/ocr-pdf.mjs` | Downloads PDFs and asks the AI model questions about documents. |
| `src/ocr.mjs` | Extracts text from PDFs and supports image-based OCR. |
| `search.example.json` | Example JSON file containing search filters. |

## Requirements

You need:

- Node.js
- npm
- An internet connection
- Playwright Chromium
- An API key or other configuration required by the AI model service

## Setup

Install project dependencies:

```bash
npm ci
```

Install Chromium for Playwright:

```bash
npm run install-browser
```

Create a `.env` file if the repository does not already provide one, and enter the required AI service configuration.

## Important Commands

### Search for colleges and courses

Run an interactive NMC search:

```bash
npm run search
```

The program asks for the course, year, state, management type, university, and college name.

### Run a search with filters

```bash
npm run search -- --course MBBS --year 2026-27 --state "Andhra Pradesh" --management private --university all --college all
```

### Search using a JSON file

```bash
npm run search -- --data search.json
```

Use `search.example.json` as a guide for creating `search.json`.

### Watch the browser work

```bash
npm run search:show
```

This opens a visible Chromium window so you can observe the automation.

### Read a PDF

```bash
npm run ocr -- "PDF_URL"
```

### Ask a question about a PDF

```bash
npm run ocr -- --ask "Summarise this document" "PDF_URL"
```

### Browse or complete a general website task

```bash
npm start -- "DESCRIBE THE TASK"
```

Example:

```bash
npm start -- "Open the homepage and find the latest news headlines"
```

## How the NMC Search Works

The NMC College and Course Search tool follows a clear process:

1. Collect all required search values.
2. Read the current options directly from the NMC website.
3. Match partial names with valid website options.
4. Fill the course, year, state, management, university, and college fields.
5. Click **View Results**.
6. Read every available result page.
7. Save the complete results to JSON and CSV files.

The tool only reads and searches the website. It does not submit applications or change records on the NMC website.

## Search Results

The search output is saved in the project directory. Depending on the selected options, results may include:

- College name
- State
- University
- Course
- Management type
- Seat and recognition values when provided by the NMC website

When a year is selected, the NMC website may leave some recognition or seat-related values blank.

## Beginner Notes

- Run commands from the project directory, where `package.json` is located.
- Put quotation marks around values containing spaces, such as `"Andhra Pradesh"`.
- The AI model may ask follow-up questions if a search value is missing or unclear.
- Partial names are supported in many filters, but the final value must match an option from the live website.
- Visible browser mode is useful for understanding what the automation is doing.
- The first setup may take time because Playwright downloads Chromium and npm downloads dependencies.

## Output and Safety

Browser tasks are performed locally through Playwright. The safety module checks dangerous operations and restricts unsafe websites or tools. Do not enter private credentials or sensitive information into prompts or configuration files.
