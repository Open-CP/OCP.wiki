# Installation

This guide provides step-by-step instructions for installing the **Open Cryptanalysis Platform (OCP).**

## Prerequisites

Before installing OCP, ensure that you have the following dependencies installed:

- **Python 3.8+**
- **pip** (Python package manager)
- **Git** (to clone the repository)


## Step 1: Clone the Repository

To obtain the latest version of OCP, run:
```bash
git clone https://github.com/Open-CP/OCP.git
cd OCP
```


## Step 2: Install Required Libraries  

OCP depends on several Python libraries. Ensure you have the following dependencies installed:  

- **numpy** – (Numerical computations and matrix operations)  
- **pyeda** – (Boolean algebra and logic synthesis, used to model S-box with `espresso_tts`)  
- **gurobipy** – (Gurobi solver to solve MILP models)  
- **pysat** – (CryptoMiniSat solver to solve SAT models)  

To install the necessary Python libraries, run:  

```bash
pip install numpy
pip install pyeda
pip install gurobipy
pip install pysat
```

## Usage
Once the package is installed, you can use it in Python with:
```bash

```





