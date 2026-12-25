![Voice matching • Signal processing](./cover.svg)

**MATLAB · FFT · Normalized cross-correlation**

Record a short phrase and compare its spectrum with three reference recordings. The GUI plots the test clip and the closest match so you can inspect the decision.

[MATLAB source](src.%20code) · [Workflow PDF](workflow_dsp.pdf)

## Run the demo

1. Save the [source](src.%20code) as **`EasyVoiceGUI.m`**, matching the function name. Use MATLAB with Signal Processing Toolbox and microphone access.
2. Record your own reference clips and place `open_1.wav`, `open_2.wav` and `open_3.wav` in the working folder. The repository includes no voice samples.
3. Run `EasyVoiceGUI` in MATLAB. Record the same phrase and compare the plots.

| Stage | Implementation |
|---|---|
| Capture | 1.5 seconds of mono audio at 8 kHz and 16 bits |
| Features | Overlapping frames and 512-point FFT magnitudes |
| Comparison | Normalized cross-correlation against each reference |
| Decision | Accept when the best score reaches 0.60 |

## Interpret the score

Repeat the phrase at two microphone distances and compare the scores. The threshold is a demo setting. A passing score alone cannot establish who spoke or rule out a replay.

**Sabbir Ahmed** · B.Sc. in Electrical and Electronic Engineering, United International University

---

[**Sabbir Ahmed**](https://github.com/SabbirLab)　/　[Portfolio](https://sabbirlab.github.io/portfolio/)　/　[Interactive lab](https://sabbirlab.github.io/portfolio/#lab)
