<div align="center">

<img src="assets/inside%20the%20algorithm%20alternate%20title.png" alt="Inside the Algorithm" width="650">

### Exploring the mathematics, mechanics and reasoning behind algorithmic problem-solving.

**Graph Theory · Constraint Satisfaction · Algorithmic Optimization · Explainable Reasoning**

![Python](https://img.shields.io/badge/Python-303841?style=flat-square&logo=python&logoColor=EFE8DD)
![Jupyter](https://img.shields.io/badge/Jupyter-FF5722?style=flat-square&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-76ABAE?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-303841?style=flat-square&logo=pandas&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-F5B52E?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-76ABAE?style=flat-square)

[Overview](#overview) · [Puzzle Families](#puzzle-families) · [Methodology](#methodology) · [Research Findings](#research-findings) · [Interactive Application](#interactive-application) · [Getting Started](#getting-started)

</div>

---

## Overview

What happens between presenting an algorithm with a problem and receiving its solution?

**Inside the Algorithm** is a computational research and interactive visualization project investigating how algorithms represent, explore and solve mathematical puzzles. Rather than treating solvers as black boxes, the project examines the mathematical structures, search decisions, logical deductions, contradictions and optimizations that shape their execution.

Beginning with graph theory and foundational search algorithms, the project progressively develops solvers for four distinct puzzle families, investigates their computational performance, generates uniquely solvable puzzles and visualizes their reasoning through interactive animations.

The research explores a central question: **does reducing the amount of search an algorithm performs necessarily make it faster?**

The project culminates in a comparative research dashboard and an interactive Jupyter application that allows users to generate, construct, validate and solve puzzles while observing the algorithms' reasoning processes.

### Project at a Glance

| Component | Scope |
|---|---:|
| Puzzle families | 4 |
| Research phases | 4 |
| Modules | 12 |
| Static visualizations | 160 |
| Exported reasoning animations | 31 |
| Cross-puzzle benchmark instances | 9 |
| Benchmark case–configuration combinations | 59 |
| Measured cross-puzzle benchmark executions | 590 |
| Puzzle-generation benchmark observations | 48 |

---

## Research Dashboard

<div align="center">

<img src="outputs/figures/research_dashboard.png" alt="Inside the Algorithm comparative computational research dashboard" width="100%">

*Fig 160 · Statistical Research Summary*

</div>

The dashboard consolidates the project's comparative findings across search efficiency, runtime performance, puzzle-generation scalability, reasoning composition, trace compression and animation storage.

Its panels distinguish between cross-puzzle benchmark instances, generation experiments and representative reasoning traces, providing multiple perspectives on algorithmic performance rather than relying on a single efficiency metric.

---
## Research Dashboard

<div align="center">

<img src="outputs/figures/inside the algorithm app example.svg" alt="Inside the Algorithm Sample App Interface" width="100%">

*Sample App Interface - Territory*

</div>
---

## Puzzle Families

Four puzzle families were selected to investigate different mathematical representations, constraint structures and solving strategies.

| Puzzle | Objective | Mathematical Foundation | Principal Techniques |
|---|---|---|---|
| **Trail** | Construct a continuous path through the board while visiting numbered checkpoints in order. | Grid graphs and constrained path search | DFS, connectivity pruning, degree pruning, reachability, parity |
| **Territory** | Place markers while satisfying row, column, region and adjacency constraints. | Conflict graphs and constraint satisfaction | Forward checking, coverage checks, MRV, LCV |
| **Balance** | Complete a binary-symbol grid while satisfying balance, sequence and relational constraints. | Constraint propagation and combinatorial search | Count inference, triplet inference, relational inference, backtracking |
| **Mini Sudoku** | Complete a 6×6 grid while satisfying row, column and subgrid constraints. | Candidate domains and constraint graphs | Naked singles, hidden singles, MRV, LCV |

Each puzzle family includes:

- Baseline and progressively optimized solving algorithms.
- Puzzle and solution validation.
- Bounded solution counting and uniqueness verification.
- Randomized puzzle generation.
- Explainable reasoning traces.
- Computational performance experiments.
- Static and animated visualizations.

---

## Research Objectives

The project investigates six interconnected research questions:

1. How can graph theory and constraint satisfaction represent different mathematical puzzle structures?
2. How do pruning, inference and search heuristics affect computational search effort?
3. When does reducing search effort translate into improved execution time?
4. How can randomized puzzles be generated while preserving solution uniqueness?
5. How do algorithmic optimizations change the composition and length of reasoning traces?
6. How can genuine algorithmic execution be transformed into interpretable visual explanations?

---

## Methodology

The project follows a progressive experimental methodology, beginning with mathematical representation and concluding with comparative evaluation and interactive visualization.

### 1. Mathematical Representation

Each puzzle is represented using an appropriate combination of graphs, grid structures, candidate domains, variables and constraints.

These representations establish the conditions that determine whether a partial assignment is feasible and whether a completed solution is valid.

### 2. Baseline Search

Baseline solvers establish a reference point for correctness and computational effort.

Recursive depth-first search and backtracking explore possible assignments or paths, rejecting invalid states and reversing unsuccessful decisions.

### 3. Algorithmic Optimization

Successive implementations introduce problem-specific pruning, constraint propagation, logical inference and search-ordering heuristics.

The project investigates techniques including:

- Forward checking and arc consistency.
- Connectivity, degree, reachability and parity pruning.
- Minimum Remaining Values (MRV).
- Least Constraining Value (LCV).
- Count-based and relational inference.
- Naked and hidden singles.

Progressive implementations are retained throughout the notebook to demonstrate how individual techniques influence the search process.

### 4. Puzzle Generation and Uniqueness

Randomized generation strategies construct valid puzzle instances and refine their constraints or clues.

Bounded solution counting distinguishes unsolvable puzzles, uniquely solvable puzzles and puzzles with multiple solutions. Searching for a second solution allows uniqueness verification without requiring exhaustive enumeration of every possible solution, provided the search completes.

Seeded experiments support reproducibility.

### 5. Explainable Reasoning

Solvers record genuine execution events, including selections, assignments, deductions, eliminations, contradictions, backtracking and solution discovery.

Each recorded event captures the corresponding state, affected elements, applied rule, explanation and search depth.

Two reasoning modes are supported:

- **Full Reasoning:** Preserves the complete recorded execution trace.
- **Summarized Reasoning:** Retains selected reasoning milestones while omitting intermediate events.

Both modes originate from the same underlying execution rather than independently generated explanations.

### 6. Computational Evaluation

Baseline and optimized configurations are evaluated using repeated timing measurements, correctness checks and family-specific computational metrics.

The evaluation examines:

- Nodes explored.
- Candidates tested.
- Backtracks and dead ends.
- Logical deductions.
- Constraint-processing effort.
- Runtime and runtime variability.
- Puzzle-generation scalability.
- Reasoning trace length.
- Animation storage requirements.

The comparative framework distinguishes unavailable metrics from genuine zero-valued observations and accounts for differences in how individual solver families record computational work.

---

## Research Findings

### Search Efficiency versus Runtime

Algorithmic optimization substantially reduced search effort across all nine paired benchmark instances.

However, reducing the number of explored states did not consistently produce faster execution.

| Puzzle Family | Median Reduction in Nodes Explored |
|---|---:|
| Trail | 97.67% |
| Territory | 78.16% |
| Balance | 93.68% |
| Mini Sudoku | 94.74% |

Only two of the nine paired instances demonstrated faster execution under the fully optimized configuration in the final benchmark run.

The results highlight an important computational trade-off: an algorithm may explore considerably fewer states while performing additional work at each state through inference, propagation or heuristic evaluation.

Search efficiency and elapsed execution time must therefore be evaluated separately.

### Correctness and Uniqueness

The final cross-puzzle benchmark recorded correct outcomes across all 590 measured executions.

Puzzle generation incorporates solution-counting and validation mechanisms to ensure that generated instances satisfy their respective constraints and uniqueness requirements.

These results establish correctness across the tested instances rather than a universal guarantee across every possible puzzle.

### Explainability and Trace Efficiency

Algorithmic optimization also influenced the length and composition of recorded reasoning.

For the original Trail instance:

| Reasoning Mode | Baseline | Optimized |
|---|---:|---:|
| Full reasoning | 12,543 events | 381 events |
| Summarized reasoning | 4,311 events | 162 events |

Combining algorithmic optimization with milestone-based summarization produced a **98.71% reduction** from the baseline full reasoning trace to the optimized summarized reasoning trace.

However, summarization does not necessarily shorten every trace. A generated Mini Sudoku instance was solved through logical inference without exploratory search, producing 28 events in both reasoning modes because every recorded event was a retained milestone.

This demonstrates that explanation length depends on the nature of the algorithm's execution, not simply the number of search states.

### Puzzle-Generation Scalability

Generation experiments examine how board size, constraint structure, clue refinement and uniqueness verification influence computational workload.

Across 48 generation benchmark observations, the project investigates empirical scaling behaviour without assuming that the tested board sizes establish universal asymptotic performance.

### Research Limitations

The findings should be interpreted within the scope of the experimental design:

- The number of distinct benchmark instances is limited.
- Repeated timings improve measurement stability but do not increase puzzle-instance diversity.
- Runtime depends on hardware, software and execution conditions.
- Computational counters have family-specific operational definitions.
- Individual sources of inference and heuristic overhead were not independently profiled.
- Clue density and computational search effort do not necessarily represent human-perceived puzzle difficulty.

Detailed methodology, experimental results, visualizations and interpretations are available in the official notebook.

---

## Interactive Application

The final application integrates the project's puzzle generators, validators, solvers and explainable reasoning architecture into a unified Jupyter widget interface.

### Features

| Feature | Description |
|---|---|
| Puzzle selection | Explore Trail, Territory, Balance and Mini Sudoku. |
| Random generation | Generate randomized, uniquely solvable puzzle instances. |
| Manual construction | Construct custom puzzles through interactive board controls. |
| Validation | Identify invalid, unsolvable, non-unique or uniquely solvable puzzles, with inconclusive results distinguished where applicable. |
| Solver integration | Solve puzzles verified to have exactly one solution using the implemented algorithms. |
| Solution visualization | Compare the original puzzle with its computed solution. |
| Solver statistics | Inspect computational performance and search metrics. |
| Reasoning playback | Explore full or summarized algorithmic execution. |
| Playback controls | Play, pause, navigate frames, adjust speed and select Once or Loop playback. |

### Application Workflow

1. Select a puzzle family.
2. Choose random generation or manual construction.
3. Generate or construct a puzzle.
4. Validate its constraints and solution uniqueness.
5. Solve the validated puzzle.
6. Inspect the solution and computational statistics.
7. Select Full Reasoning or Summarized Reasoning.
8. Load and explore the reasoning animation.

The application visualizes recorded algorithmic decisions, allowing users to observe how solutions emerge through logical deductions, exploratory search and branch rejection.

> The interactive application requires a running local Jupyter kernel. GitHub's notebook viewer does not execute Python widget callbacks.

---

## Reasoning Animations

The project includes 31 standalone HTML reasoning animations covering foundational graph colouring and the four puzzle families.

These animations illustrate successful solutions, challenging search cases, generated puzzles and unsuccessful reasoning.

Selected examples:

| Animation | Full Reasoning | Summarized Reasoning |
|---|---|---|
| Graph Colouring | [HTML file](outputs/animations/colouring_baseline_full.html) | [HTML file](outputs/animations/colouring_baseline_summary.html) |
| Trail | [HTML file](outputs/animations/trail_optimized_full.html) | [HTML file](outputs/animations/trail_optimized_summary.html) |
| Territory | [HTML file](outputs/animations/territory_optimized_full.html) | [HTML file](outputs/animations/territory_optimized_summary.html) |
| Balance | [HTML file](outputs/animations/balance_optimized_full.html) | [HTML file](outputs/animations/balance_optimized_summary.html) |
| Mini Sudoku | [HTML file](outputs/animations/sudoku_optimized_full.html) | [HTML file](outputs/animations/sudoku_optimized_summary.html) |

Download or obtain the HTML files from the repository and open them in a local web browser for interactive playback. GitHub's file viewer does not directly execute these interactive HTML animations.

All 31 existing exports passed the notebook's consolidated frame-count and contiguous-index verification checks.

The baseline Trail full and summarized animations were intentionally not exported because of their extensive trace lengths and associated storage requirements. Their underlying reasoning traces remain available through the notebook's implementations.

The notebook reuses existing animation exports and generates missing required exports on demand.

---

## Project Structure

The official notebook is organized into four progressive research phases.

| Phase | Module | Focus |
|---|---|---|
| **1. Foundations** | 1.1 Graph Theory and Search | Mathematical representations and foundational algorithms |
| | 1.2 Constraint Satisfaction and Backtracking | Recursive search, propagation and heuristics |
| | 1.3 Explainable Search Traces | Event recording, reconstruction and playback |
| **2. Graph-Based Puzzle Solvers** | 2.1 Trail | Constrained path search and graph-based pruning |
| | 2.2 Territory | Conflict graphs and candidate optimization |
| | 2.3 Puzzle Generation and Uniqueness | Randomized generation and bounded solution counting |
| **3. Constraint-Based Puzzle Solvers** | 3.1 Balance | Logical inference and constraint propagation |
| | 3.2 Mini Sudoku | Candidate domains, inference and recursive search |
| | 3.3 Algorithmic Evaluation | Comparative benchmarking and research synthesis |
| **4. Interactive Visualization and Publication** | 4.1 Jupyter Widget Interface | Interactive puzzle construction and solving |
| | 4.2 Animated Reasoning Playback | Integrated explainable visualization |
| | 4.3 Final Validation and Publication | Verification and reproducibility |

### Repository Structure

```text
inside-the-algorithm/
├── assets/
│   ├── inside the algorithm logo.png
│   ├── inside the algorithm title.png
│   ├── inside the algorithm alternate logo.png
│   └── inside the algorithm alternate title.png
├── outputs/
│   ├── animations/
│   └── figures/
│       └── research_dashboard.png
├── inside the algorithm.ipynb
├── requirements.txt
└── README.md
```

### Official Notebook

[Explore Inside the Algorithm](inside%20the%20algorithm.ipynb)

The official notebook contains the complete mathematical foundations, progressive algorithm implementations, experiments, visualizations, research findings and interactive application.

A linked table of contents supports navigation between the individual puzzle families, research sections and application guide.

For the complete experience, download the notebook and open it in a local Jupyter environment. Large notebooks may not render completely in GitHub's built-in preview.

---

## Technology Stack

| Technology | Role |
|---|---|
| Python | Algorithm implementation and computational experimentation |
| NumPy | Grid representations and numerical operations |
| pandas | Experimental data management and statistical summaries |
| NetworkX | Graph construction and graph-based analysis |
| Matplotlib | Static visualizations, animations and research dashboard |
| ipywidgets | Interactive application and playback integration |
| Beautiful Soup | Animation HTML processing |
| Jupyter Notebook | Research, implementation and interactive execution |
| HTML and CSS | Standalone animation presentation and interface styling |

---

## Getting Started

### Prerequisites

- Python
- Visual Studio Code with Python and Jupyter extensions, or a compatible local Jupyter environment
- A modern web browser

The saved notebook metadata records Python 3.13.7. External dependencies are listed in `requirements.txt`.

### 1. Obtain the Repository

Download the repository using GitHub's **Code → Download ZIP** option, or clone it using Git.

Extract the downloaded archive if necessary and open the project root directory in Visual Studio Code.

### 2. Create a Virtual Environment

From the project root, run:

```bash
python -m venv .venv
```

Activate the environment.

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Open the Notebook

Open `inside the algorithm.ipynb` in Visual Studio Code or a compatible Jupyter environment.

Select the Python kernel associated with the installed dependencies.

Ensure that the notebook's working directory is the project root so that relative asset and output paths resolve correctly.

### 5. Execute the Project

Run the notebook from beginning to end.

The notebook initializes the mathematical foundations, implements the puzzle solvers, executes the research experiments and constructs the interactive application.

Keep the existing animation regeneration flags disabled unless intentionally refreshing the exported animations.

Existing animation files will be reused, while missing required exports will be generated locally.

The complete execution may take time due to the number of computational experiments, visualizations and verification checks.

Runtime measurements may differ from the published results depending on the execution environment.

### Exploring Without Execution

The saved notebook outputs, research dashboard and standalone HTML animations can also be inspected locally without executing the entire project.

Live puzzle generation, manual input, solver execution and interactive widget callbacks require an active Python kernel.

---

## Conclusion

Inside the Algorithm demonstrates how mathematical representations, recursive search, logical inference and explainable visualization can be combined to investigate computational problem-solving.

Across four distinct puzzle families, the project establishes that algorithmic efficiency is multidimensional. Reducing search effort, minimizing runtime and producing concise explanations are related objectives, but improvements in one do not necessarily guarantee improvements in the others.

By preserving the reasoning behind each solution, the project makes algorithmic execution observable, interpretable and experimentally measurable.

The result is both a comparative computational research study and an interactive exploration of the processes that occur inside an algorithm.

---

<div align="center">

<img src="assets/inside%20the%20algorithm%20logo.png" alt="Inside the Algorithm logo" width="100">

**Inside the Algorithm**

*Beyond the solution, into the reasoning.*

</div>
