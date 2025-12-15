# Repository for Numerical Data and Figure Generation for the article: "Detecting quantum many-body states with imperfect measuring devices".

This repository serves as a **computational database** supporting the results presented in the associated article. It contains all the necessary files to **reproduce the figures**, as well as to perform additional numerical simulations.

## Contents

- **Two Mathematica notebooks:`GeometriInterlude_plots.nb` and `MonteCarlo_plots.nb`.**  
  These notebooks implement all functions required to generate the figures shown in the article. They also include routines for Monte Carlo simulations and for generating random quantum states.

- **Precomputed random quantum states: `Rnd2qubit.mx`, `Rnd3qubit.mx`, `Rnd4qubit.mx`, and `Rnd5qubit.mx`.**  
  Four data files containing random quantum states for systems of:
  - 2 qubits  
  - 3 qubits  
  - 4 qubits  
  - 5 qubits  

  These files can be loaded directly by the notebooks to speed up figure generation and numerical analysis.

## Usage

1. Clone or download the repository.
2. Open the `.nb` files in *Mathematica*.
3. Ensure the working directory allows access to the provided data files.
4. Run the relevant cells to reproduce the figures or perform additional simulations.

## Purpose

This repository is intended to ensure **reproducibility** of the numerical results and to facilitate further extensions of the simulations presented in the article.

## Contact

For further information, questions, or clarifications regarding the code and data in this repository, please feel free to contact the authors of the associated article.
