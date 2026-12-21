# OJS Galley Studio

Turn an accepted Word manuscript (`.docx`) into the three galleys an Open Journal Systems (OJS 3.5) journal publishes: **PDF, HTML and JATS Publishing 1.2 XML**. The JATS file is validated against the official NLM JATS Publishing 1.2 DTD, and every output gets a SHA-256 checksum. A companion PHP script registers the galley files in OJS 3.5 from the command line.

Free software under the GNU GPL v3. It runs on your own machine; nothing is uploaded.

## What it does

`make-galleys.py`

- Converts the DOCX with Pandoc into a standalone HTML5 galley (resources embedded) and a JATS Publishing XML galley.
- Validates the JATS against the JATS Publishing 1.2 DTD with lxml and stops with the validator's errors if it fails.
- Optionally prints a two-column A4 PDF galley from the HTML with Edge or another Chromium browser, and checks the PDF with pypdf.
- Writes `artifact-hashes.json` with a SHA-256 for each galley and referenced file.

`register-galleys.php`

- Native OJS 3.5 CLI companion (verified on OJS 3.5.0.4). Placed beside your OJS install (it expects `./ojs-3.5.0-4`), it creates a disabled test journal and a production-stage submission and registers the galley files. The defaults reproduce the verified fixture run; adapt the editor username and paths to your install and re-run there before production use.

## Requirements

- Python 3 with `lxml`; `pypdf` only for the PDF galley
- Pandoc 3.x
- The JATS Publishing 1.2 DTD (`JATS-journalpublishing1.dtd`) from NLM
- Edge or another Chromium binary, only for the PDF galley
- PHP and a local OJS 3.5 install, only for `register-galleys.php`

## Usage

```
python make-galleys.py article.docx --meta jats.json --out ./galleys \
    --pandoc /path/to/pandoc --dtd /path/to/JATS-journalpublishing1.dtd \
    [--html-meta html.json] [--template article-template.html] [--edge /path/to/msedge]
```

`--meta` is the JATS metadata JSON; `--html-meta` defaults to it with the author flattened. `article-template.html` is a Pandoc HTML template with two-column print CSS. Omit `--edge` to skip the PDF.

## Verification

Fixture run 2026-11-22: DOCX to PDF/HTML/JATS PASS, official JATS Publishing 1.2 DTD PASS, four artifacts checksummed. OJS registration verified 2026-11-20 on native OJS 3.5.0.4.

## License and disclosure

GPL-3.0 (LICENSE.txt). AI-assisted authorship is disclosed per PKP policy; a qualified contributor should review before any external OJS gallery submission.

## Links

- Product page and downloads: https://rhemahq.com/ojs-galley-studio/
- Guide: OJS 3.5 galley production, Word to PDF, HTML and JATS: https://rhemahq.com/guides/ojs-35-galley-production.html
- Guide: validation checklist: https://rhemahq.com/guides/ojs-35-galley-validation-checklist.html
- Production help by email: support@rhemahq.com
