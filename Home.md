Planning

* No prerequisite for previous R use, but expect Python familiarity

We do require some basic programming experience (say, equivalent to some hypothetical "Programming 101"), but it doesn't have to be specifically in R/Python.
* 

# Notes
Key topics:
* IO, data storage formats (local disks, scratch, ...)
* Compariason of type of tools/libraries for different tasks
* Filesystems (what we have available)?
* matplotlib/ggplot
* Optimizing memory usage
* Parallelization - split, apply, combine, array jobs
Secondary topics:
* profiling
* slurm scripts/slurm history/array jobs
* memory/object models
* seff

# Outline

The general idea is that we do the same workshop/session/lecture/whatever twice, once with R and once with Python. That allows us to reuse lecture materials for both courses and share improvements.

## Day 1
- Introduction
  - What does the course cover?
  - Data Frames
    - What kind of data structure is it? Compare to the other usual suspects, lists, dicts, N-d arrays.
    - Useful for tabular data (CSV files, some similarities with RDBMS)

## Day 2
- Split-apply-combine
  - Motivation, why is this a common and useful workflow?
  - Running on a parallel batch system
    - Small problem: Everything in one process
    - Medium: Apply part in parallel using multiprocessing or other simple technique.
    - Large: Apply part in parallel using slurm array jobs, and using job dependencies to correctly order the split, apply, and combine phases.

## Day 3
- Visualization with matplotlib & ggplot
  - Seaborn could be interesting too (statistics-focused layer on top of matplotlib), but I have no personal experience of it.
  - For matplotlib could cover tricks like using latex for rendering math for axis labels etc.