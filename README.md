# Multimodal Drawing Review System

I built this tool during my engineering co-op to check whether revised drawings
actually made the changes we asked for. It lines up the old and new sheets the way DNA
sequences are aligned, then compares each marked correction and gives me a list of
possible misses to review.

https://github.com/user-attachments/assets/de7ea1df-c432-4912-ae5f-b7f1004bc5f5

*The demo and the examples use generated drawings, not client records.*

## What it does

I used to find each marked correction again in the revised drawing set by hand. A
changed page order or an extra sheet made that harder. Now I give the tool the
marked-up set and the revised set. It pairs the matching sheets, checks each marked
area, and also flags changes nobody asked for. The result is a report with
before-and-after crops for each item.

The output is a list for a person to review, not approval to issue drawings.

## Try it

Use Python 3.12. From the repository root:

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python examples/make_sample_drawings.py
python comparator.py examples/basic_redlined.pdf examples/basic_revised.pdf -o report
```

Open `report/summary.html`. The folder also has a findings CSV, an annotated PDF and
the image crops. The sample leaves one correction undone and adds an unrequested
item. With the default image comparison it reports two possible misses and one
unexpected change: it can see that pixels changed, but can't confirm the requested
text is there.

To also read the changed labels, install [Tesseract](https://github.com/tesseract-ocr/tesseract)
(a free text-recognition program), put it on `PATH` and add `--ocr`:

```sh
python comparator.py examples/basic_redlined.pdf examples/basic_revised.pdf -o report-ocr --ocr
```

On the sample, this confirms one requested label and leaves one possible miss. An
optional vision model run locally with Ollama can look at targets that are still
unclear. Anything uncertain stays in the list for a person to check.

For a browser version:

```sh
python -m streamlit run app.py --server.address=127.0.0.1 --server.port=8501 --server.headless=true --browser.gatherUsageStats=false
```

Open <http://127.0.0.1:8501> and upload the two generated PDFs. Stop it with Ctrl-C.
The [Windows installation guide](INSTALL.md) covers the Windows installer.

## How it works

1. **Match sheets.** Each page becomes a small ink fingerprint, and the two sets are
   aligned in order with the Needleman–Wunsch method used for DNA sequences. That
   handles added, removed and re-plotted sheets.
2. **Line up each pair.** The revised page is shifted to sit exactly over the
   original, so small plotting offsets don't look like edits.
3. **Find changes.** It compares ink density in small cells, both at each marked
   correction and across the rest of the sheet.
4. **Read the label (optional).** Tesseract, and optionally a local vision model,
   read the text at each target to confirm the requested value is there.
5. **Write the report.** HTML with before-and-after crops, a CSV and an annotated
   PDF.

The [comparison reference](docs/comparison.md) explains each step, the settings and
the trade-offs in more detail.

## Results

At work, checking a revision went from about two hours to thirty minutes. That came
from on-the-job use; the public synthetic examples can't reproduce it.

## Tests

```sh
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m pytest -q
```

The 84 tests cover sheet matching, text recognition rules, generated PDF
comparisons and the report files. The one real text-recognition test is skipped if
Tesseract isn't installed. GitHub Actions runs the same tests on each pull request.

## Limits

Scans, unreadable labels, major layout changes and unfamiliar markup styles can
leave work for the reviewer. Check low-confidence sheets in full.

## License

Developed at D.L. Engineering Inc. and published with the firm's written permission.
Client drawings, firm documents, internal identifiers and proprietary data are
excluded.

Original source is MIT; see [LICENSE](LICENSE). PyMuPDF is AGPL-3.0, with source and
licence obligations for combined distributions and some network deployments. Other
dependency terms are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
