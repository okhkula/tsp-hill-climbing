# 🗺️ Traveling Salesman Problem using Hill Climbing

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![TSPLIB95](https://img.shields.io/badge/TSPLIB95-benchmarks-blue)

An implementation of the **hill climbing** algorithm for the Traveling Salesman Problem, tested on six benchmark instances from **TSPLIB95**.

Project for **BAI211 AI Fundamentals** (Ajman University).

## 🧭 How it works

1. Start from a random tour of all cities.
2. Create a neighbour by reversing a random segment of the tour (a 2-opt style move).
3. Keep the neighbour only if it is shorter.
4. Repeat for 10,000 iterations.

## 📊 Results

| Instance | Cities | Tour cost found | Best known |
|----------|--------|-----------------|------------|
| ulysses22 | 22 | **7,013** | 7,013 |
| att48 | 48 | 10,981 | 10,628 |
| berlin52 | 52 | 7,989 | 7,542 |
| ch130 | 130 | 8,152 | 6,110 |
| a280 | 280 | 6,777 | 2,579 |
| ali535 | 535 | 484,516 | 202,339 |

Hill climbing reaches the best known tour on the smallest instance and stays within about 6% on the 48- and 52-city instances. On larger instances it gets stuck in local optima, and the gap grows quickly — a good illustration of the limits of greedy local search.

*Costs are from the saved notebook runs; hill climbing is random, so a re-run will give slightly different numbers. "Best known" values are the published TSPLIB optima.*

## 📁 Contents

- [`notebooks/`](notebooks): one notebook per TSPLIB instance (`hill_climbing_<instance>.ipynb`)
- [`tsp-hill-climbing-report.docx`](tsp-hill-climbing-report.docx): the written report

## ▶️ Running it

```bash
pip install -r requirements.txt
```

Download the matching `.tsp` file from [TSPLIB95](http://comopt.ifi.uni-heidelberg.de/software/TSPLIB95/), place it next to the notebook (or in your Google Drive when using Colab), and run all cells.

## 📄 License

See [LICENSE](LICENSE).
