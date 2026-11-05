# asari in 5 minutes: from mzML files to a feature table

This page takes you from raw LC-MS files to a feature table in four steps, using a public benchmark dataset.

**Data:** BM21, serial mixtures of human plasma and vegetable juice, HILIC positive mode ([Zenodo, doi:10.5281/zenodo.23535889](https://doi.org/10.5281/zenodo.23535889)). The dataset has 47 centroid `.mzML` files: blanks, plasma QCs, one DDA MS/MS run and the dilution series.

**You need:** a terminal, Python 3.12 and about 1 GB of free disk space.

## 1. Install

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install "asari-metabolomics==1.18.5" "khipu-metabolomics==2.0.4"
asari --version
```

## 2. Get the data

```bash
mkdir -p bm21/data
curl -L -o bm21/BM21V8_hilicpos.zip "https://zenodo.org/records/23535889/files/BM21V8_hilicpos.zip?download=1"
unzip -q bm21/BM21V8_hilicpos.zip -d bm21/data
```

asari reads **centroid mzML**. For your own files, convert them with [ProteoWizard msconvert](https://proteowizard.sourceforge.io/) or, for Thermo `.raw`, [ThermoRawFileParser](https://github.com/compomics/ThermoRawFileParser).

## 3. Process

The archive contains one DDA MS/MS run (`MT_20211013_007`). Leave it out by giving asari an explicit file list:

```bash
ls "$PWD"/bm21/data/BM21V8_hilicpos/*.mzML | grep -v "MT_20211013_007" > bm21/asari_input_files.txt

asari process -m pos --files bm21/asari_input_files.txt \
              -o bm21/results -j asari_run -c 4 --anno True
```

| Option | Meaning |
|---|---|
| `-m pos` | Positive ionization mode (`neg` for negative) |
| `--files` | Text file with one mzML path per line (use `-i DIR` to take every mzML in a folder) |
| `-o`, `-j` | Output prefix and project name. The result folder is `<o>_<j>_<timestamp>` |
| `-c 4` | CPU cores |
| `--anno True` | Annotate features (default MS1 annotation) |

Defaults (5 ppm m/z tolerance) suit Orbitrap data. Run `asari -h` for all options.

## 4. Look at the output

```text
bm21/results_asari_run_<timestamp>/
├── preferred_Feature_table.tsv      # use this one
├── Feature_annotation.tsv           # candidate annotations (MS1 only)
├── project.json                     # parameters and history of this run
└── export/full_Feature_table.tsv    # all peaks that pass signal and shape filters
```

`preferred_Feature_table.tsv` has one row per feature and one intensity column per sample. Take a first look:

```python
import glob, pandas as pd
res = sorted(glob.glob("bm21/results_asari_run_*"))[-1]
ft = pd.read_csv(f"{res}/preferred_Feature_table.tsv", sep="\t")
n_desc = ft.columns.get_loc("detection_counts") + 1       # descriptor columns come first
print(f"{len(ft)} features x {ft.shape[1] - n_desc} samples")
print(ft.iloc[:5, :n_desc].round(2).to_string())
```

The first columns describe each feature: `mz`, `rtime` (seconds), `peak_area`, `snr`, and `detection_counts` (the number of samples in which the peak was found). The sample columns after them are named after the input files.

## Citation

- Li S, et al. Trackable and scalable LC-MS metabolomics data processing using asari. *Nat Commun* 14, 4113 (2023). [doi:10.1038/s41467-023-39889-1](https://doi.org/10.1038/s41467-023-39889-1)
- Mitchell JM, et al. Common data models to streamline metabolomics processing and annotation, and implementation in a Python pipeline. *PLOS Comput Biol* 20(6), e1011912 (2024). [doi:10.1371/journal.pcbi.1011912](https://doi.org/10.1371/journal.pcbi.1011912)
- Thapa M. Metabolomics benchmark dataset on serial mixtures of human plasma and vegetable juice (v1). Zenodo (2026). [doi:10.5281/zenodo.23535889](https://doi.org/10.5281/zenodo.23535889)
