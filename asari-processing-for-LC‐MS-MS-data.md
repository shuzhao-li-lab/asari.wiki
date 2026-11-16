
LC-MS/MS data (data-dependent acquisition, DDA) contains MS1 scans and fragmentation spectra. Asari's `LCMSMS` workflow does two things in one run: it builds an MS1 feature table, and it assigns the MS/MS spectra to mass tracks and clusters similar spectra from the same mass track into one representative. The MS/MS spectra are then searched against a spectral library with `asari annotate`.

This page takes you from a DDA file to a table of spectral-library matches in five steps, using public data.

**Data:** the pooled DDA run of the BM21 dataset (human plasma and vegetable juice mixtures, HILIC positive mode; [Zenodo, doi:10.5281/zenodo.23535889](https://doi.org/10.5281/zenodo.23535889)), searched against the positive-mode MassBank spectra distributed by the Li lab.

**You need:** a terminal, Python 3.12 and about 2 GB of free disk space.

## 1. Install

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install "asari-metabolomics==1.18.5" "khipu-metabolomics==2.0.4"
asari --version
```

## 2. Get the data

The DDA run is one file inside the BM21 archive. Download the archive, then extract only that file:

```bash
mkdir -p msms/data
curl -L -o msms/BM21V8_hilicpos.zip "https://zenodo.org/records/23535889/files/BM21V8_hilicpos.zip?download=1"
unzip -q msms/BM21V8_hilicpos.zip "BM21V8_hilicpos/MT_20211013_007.mzML" -d msms/data
```

Download the spectral library (MassBank, positive mode, in MSP format):

```bash
curl -L -o msms/Anno_data.zip "https://github.com/shuzhao-li-lab/data/raw/main/data/Anno_data_202707.zip"
unzip -q msms/Anno_data.zip "Anno_data/MSMS-Pos-MassBank.msp" -d msms
```

Asari reads **centroid mzML**. These files already are. For your own vendor files, convert them with [ProteoWizard msconvert](https://proteowizard.sourceforge.io/) or, for Thermo `.raw`, [ThermoRawFileParser](https://github.com/compomics/ThermoRawFileParser).

## 3. Build a searchable database

`asari annotate` searches a pre-indexed database: a pickled [Flash Entropy](https://msentropy.readthedocs.io) index. Build one from the MSP file once, and reuse it for any number of projects. The file is about 250 MB.

```python
import pickle
import numpy as np
from ms_entropy import FlashEntropySearch
from asari.tools.msp_parser import MSP_dict, parse_msp_to_listdict, msp_standarize

library = msp_standarize(parse_msp_to_listdict("msms/Anno_data/MSMS-Pos-MassBank.msp"), MSP_dict)

spectra = []
for entry in library:
    if not entry.get("PRECURSORMZ") or not len(entry["peaks"]):
        continue
    entry = dict(entry)
    entry["precursor_mz"] = float(entry["PRECURSORMZ"])
    entry["peaks"] = np.asarray(entry["peaks"], dtype=np.float32)
    spectra.append(entry)

index = FlashEntropySearch()
index.build_index(spectra)
with open("msms/MassBank_pos.pkl", "wb") as fh:
    pickle.dump(index, fh)
print(len(spectra), "spectra indexed")
```

## 4. Process the DDA data

```bash
asari process -m pos -i msms/data/BM21V8_hilicpos \
              -o msms/results -j lcmsms_run -c 4 --workflow LCMSMS
```

| Option | Meaning |
|---|---|
| `-m pos` | Positive ionization mode (`neg` for negative) |
| `-i` | Directory of mzML files (every DDA file of a project can go here) |
| `-o`, `-j` | Output prefix and project name. The result folder is `<o>_<j>_<timestamp>` |
| `-c 4` | CPU cores |
| `--workflow LCMSMS` | Build the MS1 feature table and cluster the MS/MS spectra |

The result folder:

```text
msms/results_lcmsms_run_<timestamp>/
├── preferred_Feature_table.tsv      # MS1 features
├── project.json                     # parameters and history of this run
└── export/
    ├── full_Feature_table.tsv
    ├── ms2_spectra.json             # one representative MS/MS spectrum per cluster
    └── ms2_spectra.msp              # the same spectra in MSP format
```

Each entry in `ms2_spectra.json` has a precursor `precursor_mz`, a retention time `rtime` in seconds, the fragment `peaks`, the `cluster_size` (how many scans were merged), and the `parent_masstrack_id` that links it to the MS1 feature table.

## 5. Search the MS/MS spectra

```bash
asari annotate --db msms/MassBank_pos.pkl \
               -i msms/results_lcmsms_run_<timestamp>/export/ms2_spectra.json \
               -o msms/results_lcmsms_run_<timestamp>/ -j anno --workflow LCMSMS
```

Asari writes `anno_MS2_annotation.tsv` and `.json` into a new folder `annotation_anno_<timestamp>` inside the output directory. Take a first look:

```python
import glob, pandas as pd
f = sorted(glob.glob("msms/results_lcmsms_run_*/annotation_anno_*/anno_MS2_annotation.tsv"))[-1]
hits = pd.read_csv(f, sep="\t")
strong = hits[hits["number_matched_peaks"] >= 3].sort_values(["cosine_score", "number_matched_peaks"], ascending=False)
print(f"{len(hits)} database entries matched; {len(strong)} share at least 3 fragment peaks")
print(strong[["NAME", "expt_precursor_mz", "expt_rtime", "cosine_score",
              "entropy_score", "number_matched_peaks"]].head(10).to_string(index=False))
```

| Column | Meaning |
|---|---|
| `NAME`, `database_key` | Matched library entry and its InChIKey |
| `expt_precursor_mz`, `expt_rtime` | Precursor m/z and retention time (seconds) of the experimental spectrum |
| `cosine_score`, `entropy_score` | Spectral similarity (0 to 1) by two measures |
| `number_matched_peaks` | Number of fragment peaks shared with the library spectrum |
| `spid` | ID of the experimental MS/MS cluster, as in `ms2_spectra.json` |

Matches that share more fragment peaks are better supported, which is why the snippet above keeps entries with at least three.

## Citation

- Li S, et al. Trackable and scalable LC-MS metabolomics data processing using asari. *Nat Commun* 14, 4113 (2023). [doi:10.1038/s41467-023-39889-1](https://doi.org/10.1038/s41467-023-39889-1)
- Mitchell JM, et al. Common data models to streamline metabolomics processing and annotation, and implementation in a Python pipeline. *PLOS Comput Biol* 20(6), e1011912 (2024). [doi:10.1371/journal.pcbi.1011912](https://doi.org/10.1371/journal.pcbi.1011912)
- Li Y, Fiehn O. Flash entropy search to query all mass spectral libraries in real time. *Nat Methods* 20, 1475-1478 (2023). [doi:10.1038/s41592-023-02012-9](https://doi.org/10.1038/s41592-023-02012-9)
- Horai H, et al. MassBank: a public repository for sharing mass spectral data for life sciences. *J Mass Spectrom* 45, 703-714 (2010). [doi:10.1002/jms.1777](https://doi.org/10.1002/jms.1777)
- Thapa M. Metabolomics benchmark dataset on serial mixtures of human plasma and vegetable juice (v1). Zenodo (2026). [doi:10.5281/zenodo.23535889](https://doi.org/10.5281/zenodo.23535889)
