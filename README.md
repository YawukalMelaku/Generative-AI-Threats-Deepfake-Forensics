# ICDFA AICS-204 — Generative AI Threats & Deepfake Forensics

This repository contains the completed ICDFA AICS-204 laboratory assessment portfolio (**Case ID: `AICS204-CASE01`**) covering synthetic media triage, cryptographic integrity and provenance checks, benign control comparisons, threshold validation, and forensic documentation.

## Safe Lab Scope & Methodological Boundaries

All bundled media under `casefiles/` were synthetic training examples created specifically for controlled forensic practice. They did not depict real people, cloned voices, or production deepfake classifiers. Measured differences against reference files reflected technical divergence under controlled test conditions rather than independent proof of generative AI or deepfake synthesis, and benign adjustments (such as contrast shifts or recompression) were evaluated alongside query media to account for false-positive behavior. No credentials, private keys, personal data, or unconsented media were included in this repository.

## Execution Environment & Setup Summary

Laboratory exercises (Labs 0–4) were executed and verified in **Ubuntu 26.04 LTS (`Resolute Raccoon`) on WSL2** (`DESKTOP-J8G1HID`, kernel `6.18.33.2-microsoft-standard-WSL2`, IP `172.18.72.135`) using an isolated Python virtual environment (`.venv`) and command-line utilities (`python3`, `ffmpeg`, `ffprobe`, `exiftool`, `ssh`, and `curl`).

Key-based authentication was configured using an Ed25519 keypair (`~/.ssh/id_ed25519_aics204`, fingerprint `SHA256:KEbYMVNjStrldOIc3W4ErOkXiZ2o9VBR8hWV4vXoSts`) over loopback (`127.0.0.1`), and local port forwarding (`19080:127.0.0.1:18080`) was tested against the loopback status endpoint and cleaned up after verification without exposing services to external networks.


## Forensic Report

The full forensic assessment report for Case ID **`AICS204-CASE01`** is located in the repository root directory as **`Forensic_Report`** (`/home/yawukal/aics204_work/AICS204/casefiles/Forensic_Report`).

* **Location in repository:** `./Forensic_Report` (root directory of the repository)
* **How to view from the terminal:**
  ```bash
  less Forensic_Report
  # or inspect its size and line/word counts:
  ls -lh Forensic_Report && wc -lw Forensic_Report

## Completed Lab Workflow & Verified Outputs

The following scripts, tests, and worksheets were executed and verified under `/home/yawukal/aics204_work/AICS204/casefiles`:

```bash
python labtools/hash_inventory.py
python labtools/provenance_check.py
python labtools/image_triage.py
python labtools/audio_triage.py
python labtools/video_triage.py
python labtools/validation_metrics.py
python -m unittest discover -s tests -v
