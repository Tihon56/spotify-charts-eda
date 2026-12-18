# Spotify global chart EDA

[English](README.md) | [Русский](README.ru.md)

How long do entries stay in the weekly global Spotify chart, and when can we tell how long they held their best rank? This learning project uses Python, pandas and Matplotlib to explore track-level chart totals. The [executed notebook](notebooks/exploratory_data_analysis.ipynb) includes the analysis in Russian and two charts.

## Data and method

The local snapshot contains 8,058 rows and 10 columns. Each row summarizes time spent on the chart. The file has no weekly observations or track IDs. The notebook inspects column types and missing values, checks top-ten weeks against peak rank, parses peak duration and examines repeated artist–title labels before calculating descriptive statistics. All transformations use a copy of the input table. [Dataset details and download instructions](data/README.md)

## Findings

- The median stay was 4 weeks, compared with a mean of 15.51 and a maximum of 457. Exactly 2,257 entries appeared for one week.
- 810 entries reached the top ten. The other 7,248 have a blank top-ten count and a best rank below the top ten, which supports filling those counts with zero.
- Only the 334 entries that reached the top three have a recorded peak duration. Another 2,257 durations follow from a one-week chart stay. Peak duration remains unknown for 5,467 entries.
- There are 85 repeated artist–title labels and no fully identical rows. Counts refer to entries. Without track IDs, merging rows could change chart totals incorrectly.

## Run locally

Use Python 3.14 (tested with 3.14.5). From the repository root, create a virtual environment and activate it.

```sh
python -m venv .venv
```

On Windows PowerShell, run `.\.venv\Scripts\Activate.ps1`. On macOS or Linux, run `source .venv/bin/activate`. Then install the dependencies and start Jupyter.

```sh
python -m pip install -r requirements.txt
python -m notebook
```

Place the source file at `data/data.csv`, open `notebooks/exploratory_data_analysis.ipynb` and choose **Restart Kernel and Run All Cells**. Reading the CSV works from the repository root and from the notebooks directory.

## Run in Google Colab

1. Sign in to Google Colab. On the Colab home page, choose **Upload notebook** and select `notebooks/exploratory_data_analysis.ipynb`.
2. Click **Connect** to start a Python 3 runtime. Open **Files** in the left sidebar.
3. Right-click the empty space below `sample_data`, create a folder named `data` and press Enter. Right-click the new folder, choose **Upload** and select your local `data.csv`. Acknowledge the temporary-storage notice and wait for the upload to finish. The runtime path should be `/content/data/data.csv`.
4. Click **Run all**. With the documented CSV, the shape check prints 8,058 rows and 10 columns. The last code cell displays two charts.

All nine code cells ran in a fresh hosted Python 3 runtime with the preinstalled packages. The CSV stays in session storage. If Colab replaces the runtime, repeat the folder creation and CSV upload.

The CSV is excluded from Git. Notebook previews omit song lyrics. The analysis ends with descriptive statistics and charts. Lyric clustering has not been carried out.
