# CPCS PDF Autofill (Python)

A Python utility that **pre-fills CPCS tester paperwork** by reading data files exported from CPCS awarding bodies and layering candidate, tester, and optional machine details onto PDF templates. The tool outputs completed, print-ready PDF packs—saving time and reducing transcription errors.

> Built for operational efficiency and accuracy when preparing CPCS paperwork.

---

## Features

- Parse awarding-body **CSV/XLSX** exports (candidate/tester details, optional machine info)
- Map columns to **form fields** using a configurable mapping
- **Overlay text** onto PDF templates at precise coordinates
- Merge multi-page packs and export per-candidate PDFs
- Designed to keep real templates/data out of the repo (sanitized samples only)

---

## Tech Stack

- **Python 3**
- **PyPDF2** (PDF read/merge)
- **ReportLab** (text overlay)
- **pandas** (CSV/XLSX ingest/cleaning)

---

## Project Overview

- **Input:** awarding-body export (CSV/XLSX)
- **Config:** mapping of input columns → form fields; layout (coordinates, fonts, sizes)
- **Templates:** blank CPCS PDF forms (stored locally, not committed)
- **Output:** one completed PDF per candidate (or merged packs)

Typical flow:
1. Load and validate input rows
2. For each candidate, apply mapping → overlay text on PDF template(s)
3. Merge pages and write final pack to `output/`

---

## 🚀 Usage (high level)

You provide:
- A **mapping** file to tie your input columns to canonical field IDs
- A **layout** file with coordinates for each field on your PDF template
- The **template PDF** file(s)
- The **input file** (CSV/XLSX)

The script processes each row and generates a finished PDF in `output/`.

> Real templates and personal data should be kept out of version control.

---

## Repo Contents

- `README.md` (this file)
- `requirements.txt` (dependencies)
- `config/` — `mapping.example.json`, `layout.example.json`
- `samples/` — sanitized `input.example.csv`, redacted `output.preview.pdf`
- `templates/` — **local only**, not committed (use `.gitkeep`)
- `output/` — generated PDFs (ignored)

---

## Privacy & Disclaimer

- Do **not** commit real candidate/tester data or proprietary CPCS templates.
- “CPCS” may be a trademark of its respective owners. This project is independent and not affiliated with any awarding body.
- Ensure you have permission to automate and pre-fill these forms as per your organization’s policies.

---

## Future Enhancements (ideas)

- Auto-select template based on course/code
- Checkboxes, radio marks, and signatures
- QR/Barcode stamping
- CLI progress display and per-row error reporting

---

## Contact

Questions or suggestions? Open an issue or reach out.
