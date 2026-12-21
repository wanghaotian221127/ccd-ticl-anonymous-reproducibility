CCD-TICL Anonymous Reproducibility Package
This repository contains the implementation and supporting materials for the CCD-TICL reproducibility workflow. It provides source code, fixed configuration files, data-audit and cohort-preparation utilities, model and baseline implementations, evaluation scripts, tests, documentation, and reference-only files for package verification.

The repository does not redistribute the source datasets or externally maintained model assets.
Repository Contents
.
|-- checkpoints/              Instructions for optional external model assets
|-- config/                   Default settings, baseline grids, and city mapping
|-- data/                     Raw/processed data directories and data instructions
|-- docs/                     Command reference and analytical protocol
|-- reference_logs/           Reference-only package records
|-- reference_results/        Reference-only tables for consistency checks
|-- scripts/                  Stage-specific command-line scripts
|-- src/ccdticl/              Main Python package
|-- tests/                    Deterministic unit and integrity tests
|-- run.py                    Unified workflow entry point
|-- requirements.txt          Pinned Python dependencies
|-- environment.yml           Conda environment definition
|-- pyproject.toml            Package metadata and build configuration
|-- Makefile                  Shortcuts for common commands
|-- DATA_LICENSE.md           Source-data licence and attribution information
|-- LICENSE                   Software licence
|-- MANIFEST.sha256           Package file-integrity manifest
`-- .gitignore                Repository exclusion rules
Main Python Package
The implementation is located in src/ccdticl/.
File	Included functionality
config.py	YAML configuration loading and project-path resolution
data.py	Input-file auditing, source-table loading, cohort construction, and processed-data export
splits.py	Deterministic city-grouped outer and inner fold construction and group-integrity checks
ranks.py	Training-local annual empirical rank transformation
retrieval.py	Context retrieval with city-exclusion controls
model.py	CCD-TICL configuration, feature tokenisation, transformer components, expert routing, prediction heads, and model builder
losses.py	Coupling calculation and the composite CCD-TICL training objective
engine.py	Dataset assembly, device selection, model fitting, early stopping, and prediction
baselines.py	Classical baselines, TabICLv2 wrapper, and external-asset inspection
neural_baselines.py	Neural baseline implementations and training wrappers
metrics.py	Regression, concordance, coupling, and joint-error utilities
calibration.py	Scaled conformal calibration, interval construction, and calibration summaries
statistics.py	City-clustered bootstrap, paired testing, effect-size calculation, and Holm adjustment
experiments.py	End-to-end orchestration for each analytical stage
plotting.py	Figure construction from available run outputs
utils.py	Seed control, checksum calculation, run-directory creation, logging, and JSON export
Configuration Files
The config/ directory contains:
- default.yaml: project seeds, data locations, split rules, model settings, training settings, calibration settings, robustness settings, and statistical settings.
- baseline_grid.yaml: fixed search spaces and settings for comparison models.
- city_harmonization.csv: city-name harmonisation rules used during data preparation.
Data Directory
The data/ directory is organised as follows:
data/
|-- raw/                      User-supplied public source files
|-- processed/                Cohorts created by the preparation stage
`-- README.md                 Required filenames, checksums, and public records
Place the following public source files in data/raw/ without renaming them:
data3.dta
external_gf.xlsx
external_gt.xlsx
Dataset records, licence information, and attribution requirements are documented in data/README.md and DATA_LICENSE.md.
External Model Assets
The checkpoints/ directory contains placement instructions for optional externally maintained assets:
- the TabICLv2 regression checkpoint; and
- the official MultiTab source tree.
These assets are not bundled with the repository. Their expected locations and official sources are documented in checkpoints/README.md. The CCD-TICL implementation itself does not require a pretrained checkpoint.
Workflow Entry Points
run.py is the unified command-line entry point. It exposes the following stages:
Stage	Purpose
audit	Validate source-file availability, structure, and checksums
prepare	Construct and save processed cohorts
cv	Run city-grouped cross-validation
temporal	Run expanding-window temporal evaluation
external	Run external-cohort evaluation
ablation	Run component-removal analyses
calibration	Produce calibration and conformal-interval summaries from a prediction file
robustness	Run the configured robustness analyses
statistics	Run paired statistical analyses from a prediction file
importance	Run permutation-based feature-importance analysis
figures	Build figures from an available run directory
assets	Report the availability of optional external model assets
all	Execute the complete configured workflow
Equivalent stage-specific wrappers are available in scripts/. The Makefile provides shortcuts for the same workflow stages.
Installation
Python 3.11 is specified by the package configuration.

Using venv:
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -e .
Using Conda:
conda env create -f environment.yml
conda activate ccdticl
python -m pip install -e .
Package Verification
The repository includes package-integrity, reference-consistency, and unit-test checks:
python scripts/verify_package.py
python scripts/check_reference_consistency.py
pytest -q
The tests cover city-grouped splits, empirical rank mapping, coupling calculations, and model input/output shapes.
Running the Workflow
Audit and prepare the required data:
python run.py audit
python run.py prepare
Run an individual stage:
python run.py cv
python run.py temporal
python run.py external
python run.py ablation
python run.py robustness
python run.py importance
python run.py figures
Stages that operate on an existing prediction file accept an explicit path:
python run.py calibration --prediction-file PATH
python run.py statistics --prediction-file PATH
External evaluation can use an existing calibration file:
python run.py external --calibration-file PATH
To inspect optional external assets:
python run.py assets
To run the complete configured workflow:
python run.py all --config config/default.yaml
Generated files are written to stage-specific directories under artifacts/. Source datasets, external checkpoints, and external source trees are not written to that directory.
Reference-Only Files
The repository includes reference_results/ and reference_logs/ for package-structure and consistency checks. These files are separate from newly generated run outputs, are not used as training data or model predictions, and should not be treated as execution records for a new run.
Documentation
- docs/COMMANDS.md provides the stage-by-stage command reference.
- docs/PROTOCOL.md describes cohort handling, split order, independence controls, target construction, and interpretation boundaries.
- data/README.md describes the required public source files.
- checkpoints/README.md describes optional external model assets.
- DATA_LICENSE.md records source-data licences and attribution requirements.
Licence
The code is released under the MIT License. Source datasets and external model assets remain subject to the terms specified by their respective providers.
