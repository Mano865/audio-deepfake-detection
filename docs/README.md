# Running Audio deepfake detection

[Project overview](../README.md) · [Source notebook](../notebooks/audio_deepfake_detection.ipynb) · [Evaluation guide](evaluation.md)

## Environment

Start in the repository root with a fresh Python environment. Python 3.11 is a suggested starting point. The [dependency list](../requirements.txt) comes from the imports and is not a tested lockfile.

```sh
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# On macOS or Linux use: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
python -m jupyter lab notebooks/audio_deepfake_detection.ipynb
```

Choose the kernel for that environment. Run `import os, sys; print(sys.executable, os.getcwd())` to check the interpreter and working directory. Relative paths below assume the kernel starts in `notebooks/`. Skip inline installers for packages already installed.

## Input contract

Place authorized WAV or MP3 examples in `training/real/` and `training/fake/` under the notebook directory. Both classes must contain readable clips.

## Notebook map

Cell positions count from 1 and include Markdown. Use the symbol names to navigate after inserting cells.

| Cell | Functions and classes |
| ---: | --- |
| 12 | `extract_audio_features`, `process_sequence_directory`, `load_and_prepare_sequences` |
| 19 | `attention_block` |
| 26 | `extract_audio_features`, `predict_audio` |

## Execution

Librosa stacks 20 MFCCs with chroma, spectral statistics, zero-crossing rate, RMS and Tonnetz. Three convolution widths capture different time spans. Attention weights the merged frames before two bidirectional LSTMs summarize the sequence.

Generate the feature and label arrays before loading them. Keep `scaler.pkl` and `mano.keras` together. Use `predict_audio` on a local example. The Gradio launch is optional.

```mermaid
flowchart TD
    N0["Group recordings by speaker"]
    N0 --> N1["Fit scaler on training clips"]
    N1 --> N2["Check label mapping"]
    N2 --> N3["Measure false positives by source"]
    classDef result fill:#123648,color:#e6f7ff,stroke:#39d0c3
    class N3 result
```

## Troubleshooting

If the kernel cannot import a dependency, compare its interpreter with `python -m pip --version` in the activated shell. If memory is limited, try a small representative subset first and record any changes to the run configuration. Restart the kernel before a full comparison.

## Project history

[Earlier project notes](https://github.com/Mano865/audio-deepfake-detection/tree/e6aa2304aed915da79ec96356b4363860e55ca73) preserve the initial write-up and historical output. Use the current notebook for file paths and methodology.
