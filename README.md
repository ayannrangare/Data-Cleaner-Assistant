# AI-Based Research Data Cleaning Assistant

A browser tool that cleans research CSV files:

- normalizes column names and null values
- removes exact duplicate rows
- fills missing values (median for numbers, mode for text)
- flags unusual rows with an Isolation Forest, without deleting them
- exports the cleaned CSV and a JSON audit report

The website is plain HTML and JavaScript. The Isolation Forest is implemented in JavaScript, so results can differ from scikit-learn. Files are processed in your browser and are not uploaded.

## Run

Open `index.html` (internet is needed once to load the CSV library, PapaParse).

## Publish with GitHub Pages

1. Create a public repository and upload `index.html` and `README.md`.
2. Open Settings, then Pages.
3. Choose "Deploy from a branch", select `main` and `/ (root)`, then Save.
