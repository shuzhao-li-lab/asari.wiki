# LC-MS data processing with Asari

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23535889.svg)](https://doi.org/10.5281/zenodo.23535889)

A reproducible, end-to-end workflow for untargeted LC-MS metabolomics with [Asari](https://github.com/shuzhao-li-lab/asari): from centroid `.mzML` files to a quality-checked feature table, statistics and annotation. It runs on the **BM21** benchmark dataset ([Zenodo 10.5281/zenodo.23535889](https://doi.org/10.5281/zenodo.23535889)).

| Step | Description | Output |
|---|---|---|
| [1. Setup](#1-setup) | Install required packages | Python environment |
| [2. Data](#2-get-and-inspect-the-data) | Download, verify, inspect | `bm21/asari_input_files.txt` |
| [3. Process](#3-run-asari) | `asari process` | `preferred_Feature_table.tsv` |
| [4. QC](#4-quality-control) | Feature, sample and blank checks | Filtered table |
| [5. Statistics](#5-statistics-pca-and-mixing-ratio-correlation) | PCA, correlation, FDR | Ranked features |
| [6. Annotation](#6-annotation) | MS1 and MS/MS matching | Annotation tables |
| [7. Raw data](#7-explore-raw-data-optional) | EIC and mass tracks | Figures |

```mermaid
flowchart LR
    A[centroid mzML] --> B[mass tracks<br/>per sample]
    B --> C[align and merge<br/>composite mass tracks]
    C --> D[peak detection]
    D --> E[feature tables<br/>full / preferred]
    E --> F[QC and statistics]
    E --> G[annotation<br/>MS1, MS/MS]
```

**The dataset.** BM21 ("Bloody Mary") is a serial-mixture design of human plasma (Qstd) and vegetable juice: in the full design, juice:plasma ratios run from 1024:1 to 1:1024, plus 100% plasma and 100% juice, each in triplicate. Features derived from either matrix are expected to change with the mixing ratio, which makes it a built-in check of quantification ([Li et al. 2023](https://doi.org/10.1038/s41467-023-39889-1)). The Zenodo record is a HILIC-positive subset: LC-MS runs, DDA MS/MS on pooled samples, blank controls and two metadata files.

## 1. Setup

```bash
python3 -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install "asari-metabolomics==1.18.5" "khipu-metabolomics==2.0.4" \
            pymzml seaborn scikit-learn statsmodels 
            
asari --version
```

Reference environment (Python 3.12):

| Package | Version | Package | Version |
|---|---|---|---|
| asari-metabolomics | 1.18.5 | pandas | 3.1.0 |
| khipu-metabolomics | 2.0.4 | numpy | 2.5.4 |
| jms-metabolite-services | 0.5.8 | scipy | 1.18.1 |
| mass2chem | 0.5.0 | statsmodels | 0.15.0 |
| pymzml | 2.6.1 | scikit-learn | 1.9.1 |
| seaborn / matplotlib | 0.13.2 / 3.11.2 |

## 2. Get and inspect the data

Download (~352 MB), verify the checksums published on Zenodo, and unpack:

```python
import hashlib, re, urllib.request, zipfile
from pathlib import Path
import pandas as pd

ROOT = Path("bm21"); DATA = ROOT / "data"; DATA.mkdir(parents=True, exist_ok=True)
BASE = "https://zenodo.org/records/23535889/files/"
MD5 = {
    "BM21V8_hilicpos.zip":           "59194e779886fe84cab2d53eb0bba9de",
    "meta_data_BM21_v8hilicpos.csv": "59656970b314efe2ce963c484abf6215",
    "V8-Seq_001.csv":                "53bb245470a4288d4956a130ee2e4404",
}

def md5sum(path):
    h = hashlib.md5()
    with open(path, "rb") as fh:
        for chunk in iter(lambda: fh.read(1 << 20), b""):
            h.update(chunk)
    return h.hexdigest()

for name, expected in MD5.items():
    dest = ROOT / name
    if not dest.exists():
        urllib.request.urlretrieve(f"{BASE}{name}?download=1", dest)
    assert md5sum(dest) == expected, f"Checksum mismatch: {name}"

with zipfile.ZipFile(ROOT / "BM21V8_hilicpos.zip") as z:
    z.extractall(DATA)
```

List the raw files.

```python
mzml = sorted(p for p in DATA.rglob("*.mzML")
              if "__MACOSX" not in p.parts and not p.name.startswith("._"))
print(len(mzml), "mzML files")
for p in mzml:
    print(p.relative_to(DATA))

meta_raw = pd.read_csv(ROOT / "meta_data_BM21_v8hilicpos.csv")
seq = pd.read_csv(ROOT / "V8-Seq_001.csv", skiprows=1)
display(meta_raw.head()); display(seq.head())        # use print() outside Jupyter
```

The metadata file is the sample list. Its `original_file_name` column is the mzML file name (without extension), `sample` is a renamed sample ID, `sample_type` and `group` describe each run (blank, QC, pooled, DDA, dilution series), and `dilution_factor` is filled for the dilution series. `V8-Seq_001.csv` is the instrument injection sequence (its real header is on the second line).

Asari's default LC workflow ignores MS/MS, and DDA files should not be aligned with the study samples, so select the input files from the metadata. Blanks **stay** in the Asari run so they are aligned with the samples and can be used for blank filtering in [step 4](#4-quality-control).

```python
meta_raw["stem"] = meta_raw["original_file_name"].astype(str).str.replace(r"\.mzML$", "", regex=True)
by_stem = meta_raw.drop_duplicates("stem").set_index("stem")
print(by_stem.groupby(["sample_type", "group"], dropna=False).size())     # what the runs are

dda_stems = set(by_stem.index[by_stem["group"].astype(str).str.contains("DDA", case=False)])
dda  = [p for p in mzml if p.stem in dda_stems]
lcms = [p for p in mzml if p.stem in by_stem.index and p.stem not in dda_stems]
unlisted = [p.name for p in mzml if p.stem not in by_stem.index]
assert dda and lcms, "Check the group column for the DDA runs"
print(f"{len(lcms)} files for Asari, {len(dda)} DDA files; not in metadata (excluded): {unlisted}")

(ROOT / "asari_input_files.txt").write_text("\n".join(str(p.resolve()) for p in lcms) + "\n")
example = next(p for p in lcms if by_stem.loc[p.stem, "group"] == "qstd")   # a plasma QC run for step 7
```

## 3. Run Asari

Check a single file first. `asari analyze` reports scan counts, MS levels, the retention time range, estimated mass accuracy and landmark peak heights, which tell you whether the `--ppm` and `--min_peak_height` defaults are sensible for your data:

```bash
asari analyze -i bm21/data/BM21V8_hilicpos/MT_20211013_001.mzML
```

Then process the whole set:

```bash
asari process -m pos --files bm21/asari_input_files.txt \
              -o bm21/results -j bm21 -c 4 --anno True
```

| Option | Description | Default |
|---|---|---|
| `-m pos\|neg` | Ionization mode | `pos`; HILIC-positive data here |
| `--files FILE` or `-i DIR` | Text file of mzML paths, or a directory of mzML | `--files` lets you exclude DDA files |
| `-o`, `-j` | Output prefix and project name | Result folder is `<o>_<j>_<timestamp>`, e.g. `bm21/results_bm21_1029174048` |
| `-c N` | CPU cores | |
| `--ppm` | m/z tolerance | 5; typical for Orbitrap, use 5–10 for QTOF |
| `--min_peak_height` | Minimum peak height | 100000; `--autoheight true` estimates it |
| `--anno True` | Run default annotation, keep files needed by `asari viz` | |
| `--drop_unaligned_samples` | Drop samples that fail RT alignment | Recommended for data mining |
| `--reference FILE` | Reference sample for RT alignment | Chosen automatically if omitted |
| `-p params.yaml` | Parameter file | Command-line options take priority |

Result folder (with `--anno True`):

```text
results_bm21_<timestamp>/
├── preferred_Feature_table.tsv        # quality-filtered; use this for analysis
├── Feature_annotation.tsv             # default annotation (HMDB, MS1 only)
├── Annotated_empiricalCompounds.json
├── project.json                       # parameters and processing history
├── README.txt
└── export/
    ├── full_Feature_table.tsv         # all peaks passing signal and shape thresholds
    ├── unique_compound__Feature_table.tsv   # one row per empirical compound
    ├── cmap.pickle, epd.pickle        # inputs of the dashboard
    └── _mass_grid_mapping.csv
```

`preferred_Feature_table.tsv` is the recommended table. `full_Feature_table.tsv` also keeps features seen in a single sample, which matters for exposomics-type questions; filtering is left to you. Both tables have one descriptor block followed by one intensity column per sample (named after the file, without `.mzML`):

| Column | Description |
|---|---|
| `id_number` | Feature ID (`F123`) |
| `mz`, `rtime` | m/z and retention time (**seconds**) |
| `rtime_left_base`, `rtime_right_base` | Peak boundaries |
| `parent_masstrack_id` | Mass track the peak came from |
| `peak_area` | Peak area |
| `cSelectivity` | Chromatographic selectivity: 1 means no noise above half the peak height |
| `goodness_fitting` | Fit to a Gaussian peak shape |
| `snr` | Signal-to-noise ratio |
| `detection_counts` | Number of samples in which the peak was detected |

## 4. Quality control

```python
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

RESULT_DIR = max(ROOT.glob("results_bm21_*"), key=lambda p: p.stat().st_mtime)
ft = pd.read_csv(RESULT_DIR / "preferred_Feature_table.tsv", sep="\t")
samples = ft.columns[ft.columns.get_loc("detection_counts") + 1:].tolist()
X = ft.set_index("id_number")[samples]
print(RESULT_DIR.name, f"| {X.shape[0]} features x {X.shape[1]} samples")

# Feature-level quality metrics
fig, axes = plt.subplots(1, 4, figsize=(16, 3.2))
for ax, (col, log) in zip(axes, [("cSelectivity", False), ("goodness_fitting", False),
                                 ("peak_area", True), ("snr", True)]):
    v = ft[col].replace(0, np.nan).dropna()
    sns.kdeplot(np.log10(v) if log else v, fill=True, ax=ax)
    ax.set_title(col + (" (log10)" if log else ""))
plt.tight_layout(); plt.show()

# Sample-level checks: features detected and total signal per sample
per_sample = pd.DataFrame({"n_features": (X > 0).sum(), "log10_total_area": np.log10(X.sum())})
per_sample.plot.bar(subplots=True, legend=False, figsize=(max(6, 0.25 * len(samples)), 5))
plt.tight_layout(); plt.show()
```

Samples that stand out (few features, low total signal) deserve a look in the raw data ([step 7](#7-explore-raw-data-optional)) before analysis. Next, blank filtering and a detection filter:

```python
role = by_stem.loc[samples, "sample_type"].astype(str)
grp  = by_stem.loc[samples, "group"].astype(str)
print(pd.crosstab(role, grp))                      

blanks = [s for s in samples if grp[s] == "blank"]
study  = [s for s in samples if role[s] == "sample"]          # the dilution series
assert blanks and study, "Check sample_type / group values"
# QC, pooled and blank_std (blank + standards) runs stay in the table but are not used below.

# Keep features whose median in study samples exceeds 3x the mean blank signal.
# (3x is a common convention, not an Asari default; tune it for your question.)
blank_ok = X[study].median(axis=1) > 3 * X[blanks].mean(axis=1)
# Keep features detected in at least half of the study samples.
detected = (X[study] > 0).mean(axis=1) >= 0.5
X_qc = X.loc[blank_ok & detected, study]
print(f"{len(blanks)} blanks | features kept: {len(X_qc)} of {len(X)}")
```

## 5. Statistics: PCA and mixing-ratio correlation

The design predicts that many features track the plasma/juice ratio. In the metadata, `dilution_factor` equals (Qstd + Veg) / Veg, so Qstd:Veg = `dilution_factor` − 1. Use `log2(Qstd:Veg)` as the predictor (+10 for 1024:1, −10 for 1:1024). Veg-only samples have no finite ratio, so they stay NaN: they are left out of the correlation but remain in the PCA. The check below compares the computed ratio with the ratio written in each `group` label.

```python
with np.errstate(divide="ignore", invalid="ignore"):
    log2_ratio = np.log2(by_stem["dilution_factor"].astype(float) - 1)
by_stem["log2_ratio"] = log2_ratio.replace([np.inf, -np.inf], np.nan)

lab = by_stem["group"].astype(str).str.extract(r"Qstd:Veg\((\d+):(\d+)\)").astype(float)
with np.errstate(divide="ignore", invalid="ignore"):
    diff = (by_stem["log2_ratio"] - np.log2(lab[0] / lab[1])).replace([np.inf, -np.inf], np.nan).dropna()
print(f"{len(diff)} samples checked, max |difference| from label ratio: {diff.abs().max():.4f}")
assert len(diff) and diff.abs().max() < 0.01, "dilution_factor does not match the group labels; inspect by_stem[['group','dilution_factor']]"

RATIO_COL = "log2_ratio"
x = by_stem.loc[X_qc.columns, RATIO_COL].astype(float)
```

**Transform and PCA.** Intensities are right-skewed, so use log2. Zeros are missing values, replaced by half the feature minimum only for PCA.

```python
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler

L = np.log2(X_qc.where(X_qc > 0))                          # zeros -> NaN
L_imp = L.apply(lambda r: r.fillna(r.min() - 1), axis=1)   # -1 in log2 = half the minimum
Z = StandardScaler().fit_transform(L_imp.T)                # samples x features, each feature scaled
pca = PCA(n_components=2)
pcs = pca.fit_transform(Z)

plt.figure(figsize=(6, 5))
known = x.notna().values
plt.scatter(pcs[~known, 0], pcs[~known, 1], c="lightgray", label="no finite ratio")
sc = plt.scatter(pcs[known, 0], pcs[known, 1], c=x[known], cmap="viridis")
plt.colorbar(sc, label="log2(Qstd:Veg)")
plt.xlabel(f"PC1 ({pca.explained_variance_ratio_[0]:.1%})")
plt.ylabel(f"PC2 ({pca.explained_variance_ratio_[1]:.1%})")
plt.legend(); plt.tight_layout(); plt.show()
```

**Per-feature correlation with FDR control.** Many features are tested at once, so report Benjamini-Hochberg q-values rather than raw p-values.

```python
from scipy.stats import pearsonr
from statsmodels.stats.multitest import multipletests

xv = x.values
def corr(row):
    m = row.notna().values & ~np.isnan(xv)
    if m.sum() < 6 or np.ptp(xv[m]) == 0:
        return pd.Series({"r": np.nan, "p": np.nan, "n": m.sum()})
    r, p = pearsonr(xv[m], row.values[m])
    return pd.Series({"r": r, "p": p, "n": m.sum()})

res = L.apply(corr, axis=1).dropna()
res["q"] = multipletests(res["p"], method="fdr_bh")[1]
res = res.sort_values("p")
res.to_csv(ROOT / "ratio_correlation.tsv", sep="\t")
print(f"{(res.q < 0.05).sum()} of {len(res)} features with q < 0.05")
print(res.head())

top = res.index[0]
plt.figure(figsize=(5, 4)); sns.regplot(x=x, y=L.loc[top])
plt.xlabel("log2(Qstd:Veg)"); plt.ylabel(f"log2 peak area, {top}"); plt.tight_layout(); plt.show()
```

**Sanity check.** PC1 or PC2 should order samples by ratio, and a substantial set of features should pass q < 0.05 with a clear dose-response. If not, revisit the metadata mapping, the sample names and the QC filters before drawing conclusions. Features with positive `r` increase with the plasma fraction; negative `r` points to juice-derived features.

## 6. Annotation

Annotation matches measured values (m/z, retention time, MS/MS spectra) to reference compounds. Three levels are shown, from weakest to strongest evidence.

**6.1 Default MS1 annotation.** Done by `--anno True`; see `Feature_annotation.tsv` and the `neutral_formula` / `name_1st_guess` columns (khipu groups isotopologues and adducts into empirical compounds, then searches HMDB). Treat the result as candidates.

**6.2 MS1 + retention time against an authentic-standard library.** Download the example resources from the lab data repository (authentic library, MoNA positive-mode MS/MS file and one DDA file):

```python
ANNO = ROOT / "Anno_data"
if not ANNO.exists():
    urllib.request.urlretrieve(
        "https://github.com/shuzhao-li-lab/data/raw/main/data/Anno_data_202707.zip", ROOT / "Anno_data.zip")
    zipfile.ZipFile(ROOT / "Anno_data.zip").extractall(ROOT)

import json
from asari.tools.file_io import read_features_from_asari_table
from asari.tools import match_features as mf

_, feats = read_features_from_asari_table(open(RESULT_DIR / "preferred_Feature_table.tsv").read())
lib = json.load(open(ANNO / "v3_authlib2024_hilicpos.json"))
matches = mf.list_match_lcms_features(feats, lib, mz_ppm=5, rt_tolerance=20)   # seconds
fd, ld = {f["id"]: f for f in feats}, {l["id"]: l for l in lib}

ms1 = pd.DataFrame([
    dict(feature=fid, mz=fd[fid]["mz"], rtime=fd[fid]["rtime"], lib_name=ld[l]["name"],
         lib_id=ld[l]["identifier"], lib_ion=ld[l]["ion"], lib_rtime=ld[l]["rtime"],
         ppm_error=(fd[fid]["mz"] - ld[l]["mz"]) / ld[l]["mz"] * 1e6,
         rt_diff=fd[fid]["rtime"] - ld[l]["rtime"])
    for fid, ls in matches.items() for l in ls])
ms1.to_csv(ROOT / "ms1_authlib_annotations.tsv", sep="\t", index=False)
print(len(lib), "library entries;", ms1["feature"].nunique(), "features matched")
```

**6.3 MS/MS spectral matching.** Parse the DDA files from the BM21 archive (`dda`, from step 2), and search each MS/MS spectrum against MoNA by precursor m/z (5 ppm) with cosine similarity (fragment tolerance 0.01 Da). Requiring several matched peaks avoids high scores from near-empty spectra.

```python
import bisect
from asari.tools.ms2 import extract_all_spectra_form_file    # (sic) spelling in Asari
from asari.tools.cosine import cosine_similarity
from asari.tools.plot import mirror_plot
from asari.tools.msp_parser import MSP_dict, parse_msp_to_listdict, msp_standarize

db = msp_standarize(parse_msp_to_listdict(str(ANNO / "MSMS-Pos-MassBank.msp")), MSP_dict)
db = sorted((d for d in db if d.get("PRECURSORMZ") not in (None, "") and len(d["peaks"])),
            key=lambda d: float(d["PRECURSORMZ"]))
db_mz = [float(d["PRECURSORMZ"]) for d in db]

def search_ms2(path, ppm=5, tol=0.01, min_matched=3):
    _, ms2, _ = extract_all_spectra_form_file(str(path))
    rows = []
    for i, q in enumerate(ms2):
        if not len(q["peaks"]):
            continue
        d_mz = q["precursor_mz"] * ppm / 1e6
        lo, hi = bisect.bisect_left(db_mz, q["precursor_mz"] - d_mz), bisect.bisect_right(db_mz, q["precursor_mz"] + d_mz)
        best = None
        for ref in db[lo:hi]:
            r = cosine_similarity(q["peaks"], ref["peaks"], mz_tolerance=tol)
            score, n = r if isinstance(r, tuple) else (0.0, 0)
            if n >= min_matched and (best is None or score > best[0]):
                best = (score, n, ref)
        if best:
            rows.append(dict(file=Path(path).stem, scan=q["id"], precursor_mz=q["precursor_mz"],
                             rtime=q["rtime"], score=round(best[0], 3), n_matched=best[1],
                             name=best[2]["NAME"], q_peaks=q["peaks"], ref_peaks=best[2]["peaks"]))
    return pd.DataFrame(rows)

hits = pd.concat([search_ms2(p) for p in dda], ignore_index=True)
hits = hits[hits.score >= 0.7].sort_values("score", ascending=False)   # 0.7: a common cut-off, not validated here
hits.drop(columns=["q_peaks", "ref_peaks"]).to_csv(ROOT / "ms2_mona_hits.tsv", sep="\t", index=False)
print(len(hits), "spectra with a match")
print(hits.drop(columns=["q_peaks", "ref_peaks"]).head(10))

b = hits.iloc[0]                                  # always inspect the best matches visually
mirror_plot(b.q_peaks, b.ref_peaks, label1="Experimental", label2="MoNA", title=b["name"], outfile=None)
```

Combine the evidence (m/z, retention time against a standard, MS/MS, isotope pattern) before assigning a confidence level. An m/z match alone is not an identification.

## 7. Explore raw data (optional)

An **EIC** (extracted ion chromatogram) is the intensity of one m/z over retention time. This version uses only MS1 scans (DDA files also contain MS2 scans):

```python
import pymzml

def eic(path, mz, ppm=5):
    tol, rt, inten = mz * ppm / 1e6, [], []
    for s in pymzml.run.Reader(str(path)):
        if s.ms_level != 1:
            continue
        m, i = np.asarray(s.mz), np.asarray(s.i)
        rt.append(s.scan_time_in_minutes()); inten.append(i[np.abs(m - mz) <= tol].sum())
    return pd.DataFrame({"rt_min": rt, "intensity": inten})

mz_creatinine = 113.058911855 + 1.007276                    # [M+H]+, monoisotopic mass + proton
df = eic(example, mz_creatinine)
ax = df.plot(x="rt_min", y="intensity", figsize=(8, 3.5), legend=False)
ax.set(xlabel="Retention time (min)", ylabel="Intensity", title=f"EIC m/z {mz_creatinine:.4f}, {example.stem}")
plt.tight_layout(); plt.show()
```

**Mass tracks** are Asari's core data structure: one EIC per distinct m/z (within `mz_tolerance_ppm`) in a sample, with zeros where the ion is absent. Tracks are built for every sample, aligned into *composite* mass tracks, and only then is peak detection done, which keeps feature correspondence across samples traceable.

```python
from asari import chromatograms as ch

mt = ch.extract_massTracks_(str(example), mz_tolerance_ppm=5, min_intensity=100,
                            min_timepoints=5, min_peak_height=1000)
print(mt.keys(), len(mt["tracks"]), "tracks over", len(mt["rt_times"]), "scans")
mz_i, intensity = mt["tracks"][115]                         # (m/z, intensity array); rt_times in seconds
plt.plot(mt["rt_times"], intensity, ".-"); plt.xlabel("Retention time (s)")
plt.title(f"Mass track 115, m/z {mz_i:.4f}"); plt.show()
```

## 8. Troubleshooting

| Example | Solution |
|---|---|
| `TypeError: 'bool' object is not iterable` or `ValueError ... base 10: '-'` during `--anno True` | khipu version incompatible with Asari 1.18.5. Install `khipu-metabolomics==2.0.4`. |
| `Error loading Dashboard, likely missing libraries` | `pip install hvplot panel holoviews` |
| `cmap.pickle` / `epd.pickle` not found | Rerun `asari process` with `--anno True`. |
| `term not found (MS:1000026)`, `No index found and build_index_from_scratch is False` | Warnings from the mzML reader; runs completed normally with them. |
| Result folder not found | The folder is `<-o>_<-j>_<timestamp>`; step 4 selects the newest match. |
| Sample missing from metadata | Feature-table columns are mzML file names without `.mzML`; they match the metadata column `original_file_name`, not `sample`. |
| Empty or implausible feature table | Input must be **centroid** mzML (convert with ProteoWizard `msconvert` or ThermoRawFileParser). Check `--ppm` and `--min_peak_height` with `asari analyze`. |

## 9. Reproducibility checklist

- Record the environment: `asari --version` and `pip freeze > bm21/requirements.lock`.
- Keep `bm21/asari_input_files.txt`, the exact `asari process` command, and `project.json` (parameters and processing history) with the results.
- Verify input checksums (step 2) and cite the dataset version (v1).
- Archive the result folder, or at least both feature tables and the annotation files.

## References

- Li S, et al. Trackable and scalable LC-MS metabolomics data processing using asari. *Nat Commun* 14, 4113 (2023). [doi:10.1038/s41467-023-39889-1](https://doi.org/10.1038/s41467-023-39889-1)
- Mitchell JM, et al. Common data models to streamline metabolomics processing and annotation, and implementation in a Python pipeline. *PLOS Comput Biol* 20(6), e1011912 (2024). [doi:10.1371/journal.pcbi.1011912](https://doi.org/10.1371/journal.pcbi.1011912)
- Thapa M. Metabolomics benchmark dataset on serial mixtures of human plasma and vegetable juice (v1). Zenodo (2026). [doi:10.5281/zenodo.23535889](https://doi.org/10.5281/zenodo.23535889) (CC BY 4.0)
- Asari source and documentation: <https://github.com/shuzhao-li-lab/asari>; further tutorials: <https://github.com/shuzhao-li-lab/asari_pcpfm_tutorials/>; web server: <https://asari.app>
