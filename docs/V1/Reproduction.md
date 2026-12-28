# DriveScene V1 — Reproduction Guide

[Back to research documentation](README.md)

Clone the repository and install the dependencies:

```bash
git clone https://github.com/MichaelArrant/DriveScene_V1.git
cd DriveScene_V1
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Obtain the original BDD100K datasets separately from the [official dataset website](https://bdd-data.berkeley.edu/). The repository includes dataset selection manifests, experimental scripts and evaluation results, but not the full datasets or every original model checkpoint.

Consult the [technical report](DriveScene_V1_FinalReport.pdf) and [development log](V1_project_log.md) for the original experimental methodology and setup. The commands above install dependencies; they do not by themselves reproduce all historical experiments.
