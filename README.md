# NSGA-II-OTA: Hybrid Algorithm for Bi-objective JIT Single-Machine Scheduling

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

This repository contains the official implementation of the paper:

> **"A Hybrid NSGA-II with Exact Timing Algorithm for Bi-objective Just-in-Time Single-Machine Scheduling"**  
> *Submitted to Computers & Industrial Engineering (CAIE)*

The code implements the proposed **NSGA-II-OTA** algorithm and the benchmark **MOIVND** algorithm for the bi-objective just-in-time single-machine scheduling problem with sequence-dependent setup times and distinct due windows.

---

## Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
  - [Run MOIVND (Benchmark)](#run-moivnd-benchmark)
  - [Run NSGA-II-OTA (Proposed)](#run-nsga-ii-ota-proposed)
  - [Run Batch Experiments](#run-batch-experiments)
- [Results Visualization](#results-visualization)
- [Citation](#citation)
- [License](#license)

---

## Features

- **Exact TWET evaluation** via Optimal Timing Algorithm (OTA) for any job sequence
- **NSGA-II** global search with elite refinement using OTA
- **MOIVND** benchmark algorithm implementation (based on Babu & Girish, 2025)
- **Pareto front generation** with line segments and points
- **Multi-seed batch experiments** for statistical validation
- **Automated visualization** of Pareto fronts

---

## Project Structure
```
NSGA-II-OTA-JIT-Scheduling/
├── moivnd.py # MOIVND benchmark algorithm (Algorithm 5 & 6)
├── nsga2_ota.py # Proposed NSGA-II-OTA hybrid algorithm
├── run_experiments.py # Batch experiment runner
├── pareto_seed_*.pkl # Saved Pareto front data (generated)
├── requirements.txt # Python dependencies
└── README.md # This file
```

---

## Requirements

- Python 3.8 or higher
- NumPy
- Matplotlib (optional, for visualization)

---

## 📦 Installation

```bash
git clone https://github.com/yorkinchai-dev/NSGA-II-OTA.git
cd NSGA-II-OTA
pip install -r requirements.txt
```

Or manually install dependencies:

```bash
pip install numpy matplotlib
```

## Usage

Run MOIVND (Benchmark)
```bash
python moivnd.py
```
This runs the benchmark algorithm on a 20-job instance with a 200-second time limit.

Run NSGA-II-OTA (Proposed)
```bash
python nsga2_ota.py
```
This runs the proposed hybrid algorithm with default parameters (pop_size=100, generations=150).

Run Batch Experiments
```bash
python run_experiments.py
```
This runs both algorithms on multiple seeds and saves Pareto front data to .pkl files for analysis.

## Results Visualization
Both moivnd.py and nsga2_ota.py will automatically display the Pareto front plot if matplotlib is installed. 

## License
This project is licensed under the MIT License.

You are free to:

+ Use, copy, modify, and distribute this code for any purpose (commercial or non-commercial)

+ Include it in your own projects

Under the following conditions:

⚠️ You must include the original copyright notice and this permission notice in all copies or substantial portions of the software.

⚠️ You must cite our paper when using this code in academic work or publications.

**Disclaimer**: THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Contact
For questions, issues, or suggestions, please open a GitHub issue or contact the corresponding author: yorkinchai@139.com

If you find this work useful, please consider giving this repository a ⭐!
