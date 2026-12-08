# Classical Guitar Saddle & Pitch Envelope Analyzer

A self-contained, offline-capable single-file HTML/JavaScript acoustic analyzer designed to evaluate classical and flamenco guitar bone saddle geometry, intonation compensation steps, and acoustic energy transfer.

**Live App:** https://gh546ghuy54.github.io/guitar-saddle-analyzer/

## Features

- **Pluck & Pitch Envelope Metrics:** Analyzes live microphone input or recorded WAV files for fundamental cents drift, 12th-fret octave accuracy, 2nd and 3rd harmonic cents deviation, sustain, decay rate, brightness, peak-normalized energy duration ($\tau_E$), and harmonic-to-fundamental energy ratio ($H_E$).
- **Real-Time FFT Spectrum View:** Live frequency spectrum display with configurable smoothing, peak hold, and decay controls.
- **13-Tab $\Psi$ Wavefunction Workbook:** Organizes replicate plucks across 12 named string/fret tabs (`E6_Open`, `E6_12th`, `A5_Open`, `A5_12th`, `D4_Open`, `D4_12th`, `G3_Open`, `G3_12th`, `B2_Open`, `B2_12th`, `E1_Open`, `E1_12th`) plus a `Summary_Psi` overview tab, complete with JSON backup/restore and zero-dependency 13-tab Excel (`.xls` SpreadsheetML) export with live formulas.
- **Unbounded Energy-Domain Wavefunction Engine:** Models overall saddle ideality ($E_{\text{saddle}}$) and relative transfer efficiency ($L$) against a baseline saddle on an expandable domain $x \in [-L, L]$, supporting multi-study A/B overlays across four coordinate visualizations:
  - **1D Cartesian Wave:** $\Psi(x)$ wave packet and $|\Psi(x)|^2$ energy density
  - **Polar Rosette:** $r(\theta)$ circular standing-wave symmetry plot
  - **Phase-Space Orbit:** Dynamical trajectory plotting $\Psi(x)$ against $\frac{1}{k}\frac{d\Psi}{dx}$
  - **Superposition Wave:** Perturbed multi-string model $\Psi_0(x) + \frac{\alpha}{\sqrt{N}}\sum c_i\psi_i(x)$ with Defect Perturbation and Acoustic Coupling modes

## Usage

- **Online (Desktop & Mobile Microphone):** Open the [GitHub Pages link](https://gh546ghuy54.github.io/guitar-saddle-analyzer/) in a modern browser over HTTPS for direct microphone access or WAV file analysis.
- **Offline:** Download `index.html` and open it locally in any modern web browser with no external dependencies or installation required.
