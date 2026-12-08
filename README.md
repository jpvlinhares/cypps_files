# Cyclic peptide membrane permeability — models, data and predictor

Predicted log10 apparent permeability for two endpoints, PAMPA and Caco-2, from a SMILES
string. This repository holds the released deposit: the exact train and test splits, the
trained models, the environment specification, and a notebook that runs the predictor.
The curated source tables are not redistributed; see Curation below.

## Run the predictor, no installation

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jpvlinhares/cypps_files/blob/main/Predict_Peptide_Permeability.ipynb)

Paste SMILES, one per line, and run the cells. The notebook also runs offline from a local
clone or an unzipped archive — it looks for the data files beside itself before using the
network.

## Contents

| path | contents |
|---|---|
| `Predict_Peptide_Permeability.ipynb` | the predictor |
| `02_splits/OD_butina_cutoff0.3/` | the exact train and test splits, as features and as structures |
| `04_models_and_environment/` | the trained models, scalers, feature orders, and the conda environment |

Split sizes: PAMPA 4,813 train / 1,204 test with 17 features; Caco-2 992 train / 248 test
with 14 features.

### Curation, and what is not redistributed here

The curated source tables are **not** included, because they reproduce CycPeptMPDB's own
fields. They can be rebuilt from CycPeptMPDB version 1.2 by applying the rules given in the
paper. For reference, the counts at each stage were:

| stage | PAMPA | Caco-2 |
|---|---|---|
| curated | 6,858 | 1,240 |
| after excluding the 2013_CHUGAI source | 6,017 | not applicable |
| split into train / test | 4,813 / 1,204 | 992 / 248 |

What is included is the minimum needed to refit and check the models: the structures, the
measured permeability, and the selected descriptors.

## How the predictor works

It does **not** load the `.sav` files. It refits
`ExtraTreesRegressor(n_estimators=300, random_state=1)` on standardised features from the
training CSVs each run, which reproduces the archived models exactly. That avoids tying users
to one scikit-learn build and avoids loading a pickle. The archived models are in
`04_models_and_environment/` for the record.

Before showing any prediction the notebook verifies the SHA-256 of both training files and
runs a self-test against a fixed reference structure.

## Before you trust a prediction

- **Check the self-test.** Step 9 must print `SELF-TEST PASSED`.
- **Check the domain.** Every prediction carries the Tanimoto similarity to the nearest
  training compound. Below 0.7 the molecule is unlike anything in training and the number is
  an extrapolation.
- **Stereochemistry is invisible to these models.** The descriptor set is not
  chirality-aware, so stereoisomers receive identical predictions. Do not use this to rank
  stereoisomers.
- Held-out error is 0.77 log units RMSE for PAMPA and 0.57 for Caco-2.

## Environment

`04_models_and_environment/env/environment.yml` pins the versions. scikit-learn 1.2.1 is the
version of record; 1.9.1 was verified to give identical predictions on both held-out sets.
The notebook's self-test is the reliable check, whatever versions are installed.

## Source data

Permeability measurements are derived from CycPeptMPDB version 1.2.
See Citation below for the required reference.

## Citation

A manuscript describing this work is in preparation. Until it appears, please cite this
repository together with the source database.

**This repository**
Archived at Zenodo: https://doi.org/10.5281/zenodo.CONCEPT_ID

**Source database**
Li, J.; Yanagisawa, K.; Sugita, M.; Fujie, T.; Ohue, M.; Akiyama, Y. CycPeptMPDB: A
Comprehensive Database of Membrane Permeability of Cyclic Peptides. *Journal of Chemical
Information and Modeling*, 63(7), 2240-2250, 2023. doi: 10.1021/acs.jcim.2c01573

This section will be updated with the paper's citation once it is published.

## Licence

Code in this repository, including the notebook, is released under the MIT Licence
(see [LICENSE](LICENSE)).

The data files and trained models are derived from CycPeptMPDB version 1.2 (Li et al., 2023)
and remain subject to that database's terms. No rights beyond those are granted. Attribution
to CycPeptMPDB is required.
