# Sentiment

An early prototype of a text sentiment scorer in Node.js. It is meant to normalize and spell-correct a piece of text, score it against the AFINN word list in [`natural`](https://www.npmjs.com/package/natural) plus a custom word list, and report a category such as Positive or Negative. A small Express server is meant to expose that as `POST /analyze`.

**It does not run as committed.** The pieces were written against each other but never joined; see [Status and limitations](#status-and-limitations). This README describes what is in the repository, not a working tool.

## What is in the repository

| File | Purpose |
| --- | --- |
| `index.js` | Express server. `POST /analyze` takes `text` (a string of 1 to 5000 characters, JSON or form body) and runs `python analyzer.py <text>` with a 10 second timeout, returning `{ "sentiment": ... }`. Port from `PORT`, default 3000. |
| `analyzer.js` | Command-line entry: `node analyzer.js "some text"` normalizes, spell-corrects, stems and scores the text, then prints a score and a category. |
| `utils/textUtilities.js` | Text normalization, spelling correction (`spellchecker`), tokenizing and stemming. |
| `utils/analysisUtilities.js` | `TextAnalysisUtilities`: scoring and category helpers built on `natural`. |
| `data/customWordlist.json` | Custom words grouped by sentiment, each with a score. |
| `data/sentimentTestSamples.json` | Labelled sample sentences (`positive`, `negative`, `neutral`). |
| `data/sentementFragmentSamples.json` | More sample fragments. |
| `tests/testSentimentAnalysis.js`, `tests/evaluateSentiment.py` | Test and evaluation scripts, which do not match the current file layout. |
| `Dockerfile`, `docker-compose.yml`, `compose-dev.yaml` | Container setup for a Jupyter base image. Not verified. |

Dependencies (`package.json`): `express`, `natural`, `node-fetch`, `spellchecker`. `requirements.txt` lists Python packages for the evaluation script and the Docker image. The project uses ES modules (`"type": "module"`).

## Install

```bash
git clone https://github.com/zachshallbetter/Sentiment.git
cd Sentiment
npm install      # spellchecker is a native module and needs a build toolchain
```

## Status and limitations

Checked by running the files in this repository:

- `node analyzer.js "text"` fails at startup: it imports `./utils/textUtilities` without a file extension, which ES modules do not allow, and `textUtilities.js` uses `module.exports`.
- `utils/analysisUtilities.js` has a syntax error (`export const TextAnalysisUtilities = TextAnalysisUtilities;`) and imports `/utils/textUtilities` (an absolute path) and `../analyzer` (no extension), and reads a `config/customWordlist.json` that is in `data/`.
- `index.js` starts, but its route runs `analyzer.py`, which is not in the repository (the analyzer is `analyzer.js`), so every request would return a 500.
- `npm test` is the npm placeholder and exits with an error. `tests/evaluateSentiment.py` calls `sentimentAnalyzer.js` and reads `./testData/sentimentTestSamples.json`; neither exists (the samples are in `data/`).
- The `Dockerfile` has not been built or run. It also contains a Datadog agent install step that does not belong to this project.
- No accuracy figure has been measured.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). A change that makes `analyzer.js`, the `/analyze` route and the sample evaluation work together is the most useful one. Security reports: [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).
