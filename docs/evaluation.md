# Evaluating Audio deepfake detection

[Setup](README.md) · [Implementation](../notebooks/audio_deepfake_detection.ipynb)

## Interpretation

Scaling precedes splitting and the test portion is reused for validation. A score alone cannot establish authenticity. Check generalization across speakers and synthesis methods.

## Verification checklist

- Group recordings by speaker
- Fit scaler on training clips
- Check label mapping
- Measure false positives by source

## Run record

Keep a separate record for each experiment. Use the same split and preprocessing for any baseline comparison.

| Evidence | What to save |
| --- | --- |
| Source | Git revision, data revision and row or file counts |
| Environment | Python version, accelerator and output of `python -m pip freeze` |
| Protocol | Seed, split membership, transformations, settings and selection rule |
| Result | Metric definition, sample count, aggregate and failure cases |
| Reuse | Model and preprocessing artifacts from the same run |

Stored notebook output is historical. A new run must establish its own results.
