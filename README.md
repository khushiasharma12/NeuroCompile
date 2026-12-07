# NeuroCompile (v1.0)

*In silico* modeling pipeline linking human cortical organoid single-cell gene expression (`NCBI GEO: GSE132672`) to spiking neural microcircuits (`Brian2`) for genotype-stratified drug and neuromodulation testing.

### Background
Non-invasive gamma stimulation protocols (typically fixed at 40 Hz) apply identical parameters across patients regardless of underlying ion-channel genetics. I built **NeuroCompile** to test how opposing genetic deficits, specifically inhibitory $\text{Na}_\text{V}1.1$ loss in Dravet Syndrome (`SCN1A`) versus excitatory NMDA receptor loss in Alzheimer's Disease (`GRIN1`), alter cortical network resonance and response to combined pharmacological and electrical stimulation.

### Key Results (v1.0)
- **Channel Conductance Scaling:** Applying a Hill-function trafficking relation ($n = 1.2$) to normalized human cortical organoid single-cell expression (`GSE132672`) yields normalized conductances of `0.395` for `SCN1A` in Dravet Syndrome (60.5% loss) and `0.388` for `GRIN1` in Alzheimer's Disease (61.2% loss).
- **45 Hz Low-Gamma Co-Therapy ($n = 5$ Seeds):** Across 5 independently wired 310-neuron (`250 E : 60 I`) Leaky Integrate-and-Fire networks with short-term synaptic depression, neither 45 Hz stimulation alone (~58-60%) nor drug modulation alone (~69-71%) restores baseline sensory packet decoding (89.0%). Combining target-matched channel modulation with **45 Hz Low-Gamma entrainment** restores decoding accuracy to **84.7% ± 3.8%** in Dravet ($p = 0.0002$, Bonferroni $p_{\text{adj}} = 0.0024$) and **86.1% ± 3.4%** in Alzheimer's ($p < 0.0001$, Bonferroni $p_{\text{adj}} < 0.001$).
- **Therapeutic Dose Windows:** Dose sweeps at 45 Hz show Dravet circuits peaking at a moderate inhibitory boost (`+0.45` $\rightarrow$ `90.0%`) before declining from over-sedation, whereas Alzheimer's circuits require stronger excitatory potentiation (`+0.65-0.70` $\rightarrow$ `86.4%`).
- **Energy Comparison:** Simulated cortical spike-packet processing runs at ~20 $\mu\text{W}$ compared to 300 W for silicon GPU inference ($>10^7\times$ lower power).

### Files
- `NeuroCompile.ipynb`: Full 6-module Google Colab / Jupyter notebook (transcriptome scaling, spiking raster simulation, multi-seed frequency sweep, clinical synergy and energy plots, interactive genotype recommender, and dose-response curves).
- `requirements.txt`: Python dependencies (`brian2`, `numpy`, `scipy`, `pandas`, `matplotlib`, `scikit-learn`, `ipywidgets`).
- `*.png`: Validation plots exported from Modules 1-6.

### Running the Notebook
Open `NeuroCompile.ipynb` in [Google Colab](https://google.com), install packages (`pip install -r requirements.txt`), and run all cells (`Runtime -> Run all`). Module 5 provides interactive sliders to test custom single- or dual-pathway profiles (`SCN1A`, `GRIN1`).

### Current Limitations & Next Steps
Version 1.0 uses literature-calibrated expression benchmarks (`GSE132672`) and point-compartment LIF neurons. Work on **v2.0** is underway to ingest raw multi-donor single-cell `.h5ad` matrices via `Scanpy` and implement explicit Hodgkin-Huxley `g_Na` and `g_NMDA` channel kinetics prior to *in vitro* Microelectrode Array (MEA) validation.
