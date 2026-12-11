# PhD Thesis — Machine Learning for ASV Authentication

Archived machine learning notebooks, model configurations, evaluation reports, and metadata supporting doctoral research on **Amplicon Sequence Variant (ASV) authentication** in DNA barcoding and metabarcoding of insects.

**Author:** Sarawut Ounjai, PhD (Imperial College London & Natural History Museum, London)  
**ORCID:** [0000-0002-9961-8825](https://orcid.org/0000-0002-9961-8825)

> **Archival Notice:** This repository is archived as a historical record of PhD thesis experiments. For the peer-reviewed production workflows and risk-calibrated COI classifiers, please visit:
> - **[CodonConformal-COI](https://github.com/OunjaiS/CodonConformal-COI)**
> - **[ASV-Selection-Taxonomic-Assignment](https://github.com/OunjaiS/ASV-Selection-Taxonomic-Assignment)** (*Molecular Ecology Resources*, 2026)

---

## Repository Contents

- **`Barcoding_Machine_Learning_ASV_Authentication.ipynb`** — Supervised ML pipeline for authenticating true biological COI barcodes vs. NUMTs/artifacts in single-specimen NGS barcoding.
- **`Barcoding_Machine_Learning_Result/`** — Saved scaler (`scaler.joblib`), `model_config.json`, classification metrics, and evaluation reports.
- **`Metabarcoding_Machine_Learning_ASV_Authentication.ipynb`** — ML verification workflow extended to community/pooled metabarcoding ASV datasets.
- **`Metabarcoding_Machine_Learning_Result/`** — Evaluation summaries, validation workbooks, and diagnostic PDF/text reports.
- **`Metadata_Barcoding_Machine_Learning.csv`** & **`Metadata_Metabarcoding_Machine_Learning.xlsx`** — Feature and specimen metadata tables used in model training and validation.

---

## License

Released under the [MIT License](LICENSE).
