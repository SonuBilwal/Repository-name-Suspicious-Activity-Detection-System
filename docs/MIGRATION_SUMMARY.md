# Migration Summary

## Date

2026-05-29

## Objective

Restructure the final-year project into a single canonical repository while preserving the existing Streamlit workflow and avoiding ML logic changes.

## New Canonical Repository

```text
D:\Final Year Project\Suspicious-Activity-Detection
```

## Major Changes

- Created a single clean repository root: `Suspicious-Activity-Detection`.
- Moved the Streamlit entry point to `app/streamlit_app.py`.
- Moved the prediction helper to `src/suspicious_activity/prediction.py`.
- Moved runtime model files to `models/`.
- Moved notebooks to `notebooks/`.
- Moved diagrams, report, papers, presentations, and model plots to `docs/`.
- Moved uploaded videos, prediction logs, generated outputs, and legacy generated videos to `artifacts/`.
- Moved dataset folders and dataset ZIPs to `data/raw/`.
- Moved legacy prediction sample videos to `data/sample_videos/`.
- Removed duplicate top-level project copies after their useful contents were migrated.
- Added repository support files: `README.md`, `requirements.txt`, `.gitignore`, `.env.example`, and folder-level README files.

## Functionality Preservation

The application remains a Streamlit application and is launched with:

```powershell
streamlit run app/streamlit_app.py
```

The model path was updated from:

```text
model/Suspicious_Activity_Detection_LRCN.h5
```

to:

```text
models/Suspicious_Activity_Detection_LRCN.h5
```

The prediction output path was updated from:

```text
output_videos/
```

to:

```text
artifacts/outputs/
```

The prediction log path was updated from:

```text
prediction_logs.csv
```

to:

```text
artifacts/logs/prediction_logs.csv
```

The prediction import was updated from:

```python
from utils.prediction import predict_on_video
```

to:

```python
from src.suspicious_activity.prediction import predict_on_video
```

No model architecture, preprocessing logic, class list, inference behavior, or alert behavior was intentionally changed.

## Final Top-Level Structure

```text
Suspicious-Activity-Detection/
  app/
  artifacts/
  data/
  docs/
  models/
  notebooks/
  src/
  .env.example
  .gitignore
  LICENSE
  README.md
  requirements.txt
```

## Key File Locations

```text
app/streamlit_app.py
src/suspicious_activity/prediction.py
models/Suspicious_Activity_Detection_LRCN.h5
models/Suspicious_Activity_Detection_LRCN_original.h5
notebooks/training_lrcn.ipynb
notebooks/prediction_experiments.ipynb
docs/report/Report.pdf
docs/report/README.md
docs/MIGRATION_SUMMARY.md
data/raw/Dataset/
artifacts/outputs/
artifacts/uploads/
artifacts/logs/
```

## Duplicate Handling

Removed duplicate source/app copies:

```text
D:\Final Year Project\SuspiciousActivityApp
D:\Final Year Project\PROJECT Kailash\SuspiciousActivityApp
D:\Final Year Project\Suspicious-Human-Activity-Detection-LRCN-main
D:\Final Year Project\PROJECT Kailash\Human-Activity-Detection-LRCN-main
D:\Final Year Project\PROJECT Kailash
```

Duplicate optimized model handling:

```text
PROJECT Kailash\Model\Suspicious_Activity_Detection_LRCN_Optimized.h5
```

was removed because it was an exact duplicate of:

```text
models/Suspicious_Activity_Detection_LRCN.h5
```

Duplicate notebooks from the old reference copy were removed after canonical copies were placed in `notebooks/`.

## Runtime Artifacts

Runtime state is now under:

```text
artifacts/logs/
artifacts/outputs/
artifacts/uploads/
artifacts/legacy_outputs/
```

These paths are ignored by `.gitignore` where appropriate and should not normally be committed.

## Verification Performed

Python syntax compilation passed for:

```text
app/streamlit_app.py
src/suspicious_activity/prediction.py
```

Full Streamlit runtime execution was not performed because the current environment is missing required packages such as Streamlit, OpenCV, TensorFlow/Keras, and pandas.

## Remaining Notes

- Email credentials are still hardcoded in the Streamlit app because this migration intentionally avoided behavior changes.
- The repository still contains large datasets, videos, and `.h5` model files. For GitHub, use Git LFS, DVC, or move heavy assets outside Git.
- The current local Python version discovered during audit was `3.14.5rc1`, which is not recommended for TensorFlow. Use Python 3.10 or 3.11 for the actual project environment.
