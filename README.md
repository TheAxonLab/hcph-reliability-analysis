# Code of the Human Connectome PHantom (HCPh) study

All the code of the HCPh study: from what ran next to the scanner to the analyses of the Registered Report. This is the address announced in the
Stage 1 report.

| Folder | What it does |
|---|---|
| `synchronization/`, `signals/`, `sessions/` | acquisition: triggers, signals of the task programs, order of the sessions |
| `heudiconv/`, `datalad/`, `defacing/` | from DICOM to a BIDS dataset, and its upkeep |
| `physioconv/`, `eyetracking/`, `events/` | physiology, eye tracking and task events, into BIDS |
| `dataset/` | corrections of the metadata of the dataset |
| `qc/` | quality control: completeness of the reports, ratings |
| `fmriprep/` | scripts that ran *fMRIPrep* session by session |
| `fmri/`, `data_loader/`, `confounds/` | functional connectivity: extraction, reports, loading of the matrices, covariates |
| `dmri/`, `analysis/` | simulation of structural connectivity, Bayesian models |
| `analysis/notebooks/` | analysis notebooks, without their outputs |

## How it is used

This repository is mounted at `code/` in [hcph-study](https://github.com/HCPh-Study/hcph-study), next to the data and the results. Run the scripts from
the root of that dataset, for example `python code/fmri/funconn.py`. A few of them take the root as an argument, and look for `code/` in it.

The procedures are described in the [SOPs](https://www.axonlab.org/hcph-sops/). Their pages show the code of this repository at a fixed version, set in
`study-settings.yml` of [hcph-sops](https://github.com/TheAxonLab/hcph-sops).

Python packages: `python -m pip install -r requirements.txt`.

## Versions

- `sops-0.6.0`: the code as it was in the SOPs, before any change.
- `0.1.0`: the first version here.
- Before the registered analyses start, their code is fixed with an annotated tag.

## Where the history comes from

The code was written inside [hcph-sops](https://github.com/TheAxonLab/hcph-sops), in `code/` and `docs/analysis/`, and moved here with its history in
December 2026. Authors and dates are the original ones. Commit ids are new, and "hcph-sops no. 123" in a message is issue or pull request 123 of that repository.
Outputs stored in notebooks were removed from every version. The rendered notebooks are still
[online](https://www.axonlab.org/hcph-sops/analysis/icc/).

## Licence

[Apache 2.0](LICENSE). Nine short scripts came without a licence header, under the CC BY 4.0 of the SOPs. They stay under it until their authors agree to the change:
`analysis/smriprep-copy-xfms.sh`, `data_loader/__init__.py`, `data_loader/tests/test_load_save.py`, `datalad/add_session.sh`, `datalad/cfg_bids.py`,
`defacing/run_pydeface.sh`, `eyetracking/ppjson.py`, `fmri/launch_funconn.sh` and `fmri/launch_funconn_group.sh`.
Files with a notice of their own keep it.
