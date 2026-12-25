# Antenna placement with a genetic algorithm

Where should antennas stand so that few of them cover a whole city? This experiment lets a genetic algorithm look for an answer on a grid of 300 × 202 cells, about the size of Madrid. Each antenna covers its own cell and the four next to it.

![Coverage and number of antennas over 14 generations, and the resulting grid](run.png)

In this run, coverage rises to about 55,000 of 60,600 cells in 14 generations, but with about 23,600 antennas. The run was stopped by hand at that point.

## What came out

Neither notebook finds a good placement, and the reason is the score in both cases:

| Notebook | Score | What happened |
|---|---|---|
| `gen1.ipynb` | Coverage per antenna, minus a penalty for each antenna above 200 | The random changes add about 3,000 antennas at once, so every candidate scores 0. Nothing is selected, and coverage grows only by chance |
| `gen2.ipynb` | Coverage per antenna; the best candidates are kept | A single antenna already has the best possible score, so the search stops there |

A next version would need far smaller random changes and a score that rewards total coverage.

## How it works

Each candidate is a grid with antennas. In every generation, candidates are picked by tournament, crossed and changed at random.

## Running it

Needs Python with NumPy, Matplotlib and Jupyter. Open a notebook and run its only cell.
