# ThePrae: The Persistent Reconstruction of Absorption Ensembles (Version 1.2.3 - SLRI-Tools)

**ThePrae** is a standalone Windows desktop application for automated, reproducible X-ray Absorption Spectroscopy (XAS) preprocessing and phase quantification targeting the XANES energy region. Developed at the Synchrotron Light Research Institute (SLRI), Thailand, it is designed to reduce manual parameter adjustment and streamline batch processing of synchrotron XANES datasets.

---

### Key Features

* **SLRI-Cal (Automated Preprocessing & Energy Calibration):**
  * **Metadata-Free Exponential Normalization:** Fits a three-parameter exponential decay model motivated by the first-order expansion of Victoreen photoelectric attenuation ($E^{-3}$) over narrow XANES windows, without requiring atomic number ($Z$) or absorption edge energy ($E_{\text{edge}}$) inputs.
  * **Two-Stage Sub-Step $E_0$ Calibration:** Combines coarse derivative localization with adaptive Gaussian convolution filtering to determine $E_0$ automatically without manual thresholds.
  * **Time-Mapped Drift Correction:** Supports four calibration topologies, including timestamp-interpolated external foil calibration to track continuous monochromator thermal drift across beamline sessions, alongside automated spectral alignment and ensemble merging.
* **SLRI-LCF (Species-Grouped Exact Exhaustive Linear Combination Fitting):**
  * Organizes reference standards into up to five chemical phase groups ($K \le 5$), enumerating all valid single- and multi-component combinations (at most one standard per group) and solving each candidate subset deterministically via **Sequential Least Squares Programming (SLSQP)**.
  * Evaluates a 120-combination two-group library in **~0.17 seconds** on a standard workstation (Intel Core i5-14500, 16 GB RAM) via vectorized NumPy operations, retaining and ranking the best solution for each component multiplicity.
* **Standalone Executable (Zero Configuration):**
  * Compiled via Nuitka into a native Windows executable with a Tkinter GUI, requiring no pre-installed Python runtime or external libraries.

---

### Getting Started & Testing

1. **Download the Software:** Navigate to the [Releases](https://github.com) page to download the latest Windows installer (`SLRI-XAS-Tools-setup-v1.2.3.exe`).
2. **Read the Documentation:** For installation instructions, workflows, and screenshots, please refer to the **[User Manual (PDF)](./ThePrae%20User%20Manual.pdf)** or visit the **[Documentation Hub](./docs/README.md)**.
3. **Replicate Benchmark Results:** Download the test dataset package (`ThePrae_runtime_tests.zip`) from the repository or latest Release page to reproduce the normalization, calibration, and LCF benchmark runs.

---

### Developer’s Note

This software is under active development. Feedback, bug reports, and suggestions from the synchrotron community are welcome—please open an issue in the **[Issues](https://github.com)** tab or contact the beamline scientists directly.

---

### License & Citation

* **License:** Freeware for academic and non-commercial research purposes (see [LICENSE](./LICENSE)).
* **Citation:** If *ThePrae* assists in your research, please cite our accompanying manuscript:
  > A. Niyom, P. Chirawatkul, K. Kamonsuangkasem, S. Wannapaiboon, S. Chio-Srichan, S. Soontaranon, C. Saiyasombat, and S. Rugmai, *"ThePrae: An Automated Physics-Informed Pipeline for High-Throughput XANES Normalization, Energy Calibration, and Linear Combination Fitting"*, **Computer Physics Communications** (Under Review).  
  > Repository: [https://github.com](https://github.com)

---

### Contact

For inquiries or technical support, please contact: **anan@slri.or.th**
