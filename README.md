# Gauss-Jordan Linear System Solver

A MATLAB implementation that solves systems of $n$ linear equations ($AX = B$) using **Gauss–Jordan elimination with partial pivoting**, displays step-by-step row reductions, and verifies solution accuracy via the residual vector $AX - B$.

## Repository Contents
- **Code for GJEM:** MATLAB script solving $AX = B$ with hardcoded (`mode = 1`) and interactive (`mode = 2`) input modes, partial pivoting, singularity/dimension checks, and residual verification ($\|AX - B\|_\infty < 10^{-10}$).
- **Question of GJEM:** Problem statement / linear system questions for Gauss–Jordan elimination.
- **Output of the GJEM:** Command-window execution output showing step-by-step matrices, solution vector $X$, and verification results.

## Usage
1. Open the solver script in MATLAB and choose `mode = 1` (predefined system) or `mode = 2` (interactive input).
2. Run the script to view step-by-step row operations, the reduced row echelon form $[I \mid X]$, solution values, and residual verification.

