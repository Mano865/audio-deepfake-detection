# Audio deepfake detection

Compare authentic and synthetic speech with acoustic features, parallel convolutions, temporal attention and bidirectional LSTMs.

[Open the notebook](notebooks/audio_deepfake_detection.ipynb) · [Setup and workflow](docs/README.md) · [Evaluation](docs/evaluation.md) · [License](LICENSE)

## How it works

Librosa stacks 20 MFCCs with chroma, spectral statistics, zero-crossing rate, RMS and Tonnetz. Three convolution widths capture different time spans. Attention weights the merged frames before two bidirectional LSTMs summarize the sequence.

```mermaid
flowchart TD
    N0["Five-second audio at 22050 Hz"]
    N0 --> N1["MFCC and spectral features"]
    N1 --> N2["Conv1D kernels 3, 5 and 7"]
    N2 --> N3["Temporal attention"]
    N3 --> N4["Bidirectional LSTMs"]
    N4 --> N5["Sigmoid output"]
    classDef result fill:#123648,color:#e6f7ff,stroke:#39d0c3
    class N5 result
```

## Start here

Place authorized WAV or MP3 examples in `training/real/` and `training/fake/` under the notebook directory. Both classes must contain readable clips.

From the repository root, follow the [environment instructions](docs/README.md) before running the notebook. Generate the feature and label arrays before loading them. Keep `scaler.pkl` and `mano.keras` together. Use `predict_audio` on a local example. The Gradio launch is optional.

## Reading the results

Scaling precedes splitting and the test portion is reused for validation. A score alone cannot establish authenticity. Check generalization across speakers and synthesis methods.
