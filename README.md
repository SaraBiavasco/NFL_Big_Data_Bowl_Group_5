# NFL Big Data Bowl - DDAM project, Group 5

Elena Fuschi, Sara Biavasco, Alessia La Conca
Distributed Data Analysis and Mining, A.Y. 2026/2027

PySpark analysis of the NFL Big Data Bowl data: three analytical questions (A1-A3), clustering of receiver movements (M1) and pass completion prediction (M2). Methods and results are described in the report.

## Data

The data are the 9 CSV files of the NFL Big Data Bowl dataset on Kaggle (about 2.3 GB). They are already in data/raw/; the large files are stored with Git LFS, so after cloning run:

```bash
git lfs install
```

```bash
git lfs pull
```

Otherwise download them from Kaggle and put them in data/raw/ with the original names.

## Environment

We used Python 3.13, Java 17, PySpark 4.2, pandas, numpy, pyarrow, matplotlib, seaborn, scipy and stumpy (only for M1).

```bash
conda create -n ddam -c conda-forge python=3.13 openjdk=17 pyspark=4.2 pandas numpy pyarrow matplotlib seaborn scipy stumpy jupyter
```

Spark runs in local mode.

## Structure

```
data/raw/          original CSV files
data/processed/    Parquet files created by the 02 notebooks
notebooks/
  01_data_understanding/   one notebook per table
  02_data_preparation/     tracking cleaning and sequences
  03_analytic_questions/   A1, A2, A3
  04_unsupervised_question.ipynb   M1
  05_supervised_question.ipynb     M2
archive/           old drafts, not used
```

## Order

1. `01_data_understanding`: exploration only, nothing is saved.
2. `02a_prep_tracking_to_parquet`, then `02b_prep_tracking_off_field`, then `02c_prep_tracking_sequences`. They create `game_tracking.parquet` and `tracking_sequences.parquet` in `data/processed/`. 02b overwrites the file written by 02a, so to start over re-run 02a.
3. `03a_question1`, `03b_question2`, `03c_question3`: they read only the raw CSV files.
4. `04_unsupervised_question` and `05_supervised_question`: they need the output of step 2.
