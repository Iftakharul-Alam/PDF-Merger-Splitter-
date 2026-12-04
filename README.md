# PDF Merger & Splitter

Python desktop application for merging, splitting and extracting PDF pages using Tkinter and pypdf.

## Requirements
- Python 3.10+
- Tkinter (included with most Python desktop installations)
- pypdf (see requirements.txt)

## Install
```bash
python -m pip install -r requirements.txt
```

## Run
```bash
python pdf_merger_splitter.py
```

## Merge PDFs
1. Open the **Merge PDFs** tab and click **Add PDFs**.
2. Reorder PDFs using **Move Up** and **Move Down**.
3. Click **Merge Selected PDFs** and choose a new output filename.

## Split PDFs
1. Open **Split PDF** and choose a PDF.
2. Select **Extract selected pages**, **Every page**, or **Every N pages**.
3. For selected pages, use a 1-based expression such as `1-3, 5, 8-10`.
4. Click **Split / Extract PDF** and choose the output path or folder.

## Safety
- The app never intentionally overwrites existing PDFs.
- Originals remain unchanged.
- Passwords are requested for encrypted input PDFs and kept only in memory while the app runs.
- Splitting creates unencrypted output PDFs, so protect output files appropriately.
- Existing digital signatures, interactive forms, annotations, bookmarks, and complex PDF structures may not be fully preserved when pages are copied. Verify results before sharing.
- Large documents may use significant memory; the GUI can pause while processing.

## License
MIT. See LICENSE.
