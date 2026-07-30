# Installation

This guide provides detailed instructions for installing the Open Cryptanalysis Platform (OCP), ensuring that you can get up and running with all necessary dependencies and libraries.

**Note:** Only the Python library NumPy is mandatory, the other libraries (such as SAT/MILP solvers) are optional and can be installed only when needed for specific tasks. 

## Prerequisites

Before installing OCP, ensure that you have the following dependencies installed:

- **Python 3.8** 
- **pip** (Python package manager, used to install Python libraries)
- **Git** (to clone the repository)


## Step 1: Clone the Repository

Clone the OCP repository to get the latest version:
```bash
git clone https://github.com/Open-CP/OCP.git
cd OCP
```


## Step 2: Install NumPy Python Library

The NumPy Python library is crucial for scientific computing, providing support for large, multidimensional arrays and matrices. It is probably already pre-installed in your Python environment, but if needed, you can run the commands below to install it.

**Installation Command:** 
```bash
# Recommended version: numpy=1.21.0
pip install numpy # install numpy using pip

conda install -c conda-forge numpy # install numpy using conda
```

**Test to Verify Installation:** After installing NumPy, open your Python interpreter and run the following Python code to test:

```
import numpy as np
print(np.array([1, 2, 3, 4]))
```

For more details, see [NumPy website](https://numpy.org/).


## Step 3: Install Other Python Tools [OPTIONAL]

### 1. **PyEDA** [OPTIONAL]

PyEDA is a library dedicated to electronic design automation (EDA) built for Python. It is used in OCP to model Boolean functions and S-boxes for automated cryptanalysis through logic minimization espresso. In OCP, the folder files/sbox_modeling/ already contains pre-generated MILP and SAT constraint files for several commonly used S-boxes using PyEDA. If you plan to use only the existing S-box constraints, PyEDA does not need to be installed. However, if you intend to generate new constraints for other S-boxes or Boolean functions, PyEDA is required.


**Installation Command:**
```bash
# Recommended version: pyeda=0.28.0
pip3 install pyeda # install pyeda using pip

conda install -c conda-forge pyeda # install pyeda using conda
```
**Test to Verify Installation:** After installing pyeda, open your Python interpreter and run the following Python code to test:
```bash
from pyeda.inter import *
expr1 = expr('a & b')
print(expr1.simplify()) # And(a, b)
```

For more details, see [PyEDA documentation](https://pyeda.readthedocs.io/).

### 2. **pycddlib** [OPTIONAL]

pycddlib is a Python interface to the **CDD** library for polyhedral computations. In OCP, it is used to convert Boolean truth tables into convex hull representations and generate the constraints of MILP. In OCP, the folder files/sbox_modeling/ already contains pre-generated MILP  constraint files for several commonly used S-boxes using pycddlib. If you only plan to use these existing S-box constraints, pycddlib does not need to be installed. However, if you intend to generate new constraints for other S-boxes or Boolean functions, pycddlib is required. Note that both approaches of PyEDA and pycddlib can be used to model S-boxes, and users can choose either one.


**Installation Command:**
```bash
# Recommended version: pycddlib=2.1.8.post1
pip install pycddlib # install pycddlib using pip
```

For more details, see [pycddlib documentation](https://pypi.org/project/pycddlib/).

### 3. **Matplotlib** [OPTIONAL]  

Matplotlib is a comprehensive library for creating static, animated, and interactive visualizations in Python, used to generate figures in OCP.

**Installation Command:**
```bash
# Recommended version: 3.7.1
pip install matplotlib # install matplotlib using pip

conda install -c conda-forge matplotlib # install matplotlib using conda
```

**Test to Verify Installation:** After installing Matplotlib, open your Python interpreter and run the following Python code to test:

```bash
import matplotlib.pyplot as plt

plt.plot([1, 2, 3, 4], [1, 4, 9, 16])  # Plot some data on the axes.
plt.ylabel('Example Numbers')
plt.xlabel('Index')
plt.title('Simple Line Plot')
plt.show()  # Display the figure.
```

### 4. **psutil**  [OPTIONAL]  

psutil is a cross-platform library for process and system monitoring. OCP uses it to record runtime information (CPU usage, number of threads, peak memory, and platform details) while building or solving models. It is only needed if you want these runtime statistics; OCP runs without it otherwise.

*Recommended version: psutil=7.2.2*

**Installation Command:**

```bash
conda install -c conda-forge psutil
# if this fails, use pip:
pip install psutil
```

For more details, see the [psutil documentation](https://psutil.readthedocs.io/).


## Step 4. Install MILP Solvers [OPTIONAL]

In OCP, for solving MILP models, three optional MILP solvers are supported: Gurobi, SCIP and OR-Tools. Users can choose any one of them when solving MILP-based models.

### 1. **Gurobi** [OPTIONAL]

**Installation Command:**
```bash
# Recommended version: gurobi=11.0.3
conda install -c gurobi gurobi # install gurobi using conda for python only
grbgetkey xxx (your license) # activate Gurobi license
```

**Test to Verify Installation:** After installing Gurobi, open your Python interpreter and run the following Python code to test:
```bash
from gurobipy import Model
m = Model()
x = m.addVar(name="x")
m.update()
print("Variable x created.")
```

For Gurobi license and more details, see [Gurobi installation page](https://www.gurobi.com/documentation/).

### 2. **SCIP** [OPTIONAL]

**Installation Commands:**
```bash
# Recommended version: scip=8.0.3, pyscipopt=4.3.0
conda install -c conda-forge scip=8.0.3 pyscipopt # install scip and Python interface using conda
```

**Test to Verify Installation:**
After installing SCIP, open your Python interpreter and run the following Python code to test:
```bash
from pyscipopt import Model
model = Model()
x = model.addVar("x")
model.setObjective(x, "maximize")
model.optimize()
print("Model status:", model.getStatus())
```

For more details, see [SCIP installation page](https://scipopt.org/).


### 3. **OR-Tools** [OPTIONAL]

OR-Tools is an open-source optimization toolkit developed by Google.

**Installation Commands:**
```bash
# Recommended vector: 9.12.4544
pip install ortools # install ortools using pip
```

**Test to Verify Installation:**
After installing OR-Tools, open your Python interpreter and run the following Python code to test:
```bash
from ortools.linear_solver import pywraplp
solver = pywraplp.Solver.CreateSolver("SCIP")
x = solver.NumVar(0, 10, "x")
y = solver.NumVar(0, 10, "y")
solver.Add(x + y <= 12)
solver.Maximize(3 * x + 4 * y)
status = solver.Solve()
print("Model status:", status)
print("x =", x.solution_value())
print("y =", y.solution_value())
```

For more details, see [OR-Tools installation page](https://github.com/google/or-tools). Note that OR-Tools can be also used to solve SAT models.


## Step 5. Install SAT Solvers [OPTIONAL]

In OCP, for solving SAT models, two optional SAT solvers are supported: Python-SAT and OR-Tools. Users can choose any one of them when solving MILP-based models.

### 1. **Python-SAT** [OPTIONAL]

Python-SAT provides a unified interface to a number of state-of-art Boolean Satisfiability (SAT) solvers, including Cadical103, Cadical153, Cadical195, CryptoMinisat, Gluecard3, Gluecard4, Glucose3, Glucose4, Lingeling, MapleChrono, MapleCM, Maplesat, Mergesat3, Minicard, Minisat22, and MinisatGH.

**Installation Command:**
```bash
# Recommended version:  python-sat=1.8.dev16, pycryptosat==5.11.21
pip install python-sat # install python-sat using pip
pip install pycryptosat==5.11.21 # install pycryptosat for using CryptoMiniSat solver
```

**Test to Verify Installation:** After installing Python-SAT, open your Python interpreter and run the following Python code to test:

```bash
from pysat.solvers import Solver
from pysat.formula import CNF
cnf = CNF()
cnf.append([1, -2])
solver = Solver()
solver.append_formula(cnf.clauses)
result = solver.solve()
print("SAT Solver result:", result)
```

For more details, see [Python-SAT GitHub page](https://github.com/pysathq/pysat).


### 2. **OR-Tools** [OPTIONAL]

See in MILP solver section. 

### Notes

- Ensure your Python environment is set up and activated before running these commands.
- Using a virtual environment (recommended) helps in isolating and managing dependencies effectively.





