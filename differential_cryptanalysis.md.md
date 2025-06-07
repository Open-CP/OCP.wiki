# Differential_Cryptanalysis Module

This module provides an automated MILP/SAT modeling framework for performing differential cryptanalysis, integrating a wide range of functionalities and modeling techniques to evaluate various ciphers under multiple attack scenarios.

#### Supported Functionalities

- Calculating the minimum number of (related-key) differentially active S-boxes.  
- Searching for the best (related-key) differential trails.  
- Searching for the best truncated (related-key) differential trails.  
- Searching for differential distinguishers for constructing attacks, such as collision and forgery attacks.


#### Automated Modeling Methods

- Traditional MILP and SAT-based modeling techniques.  
- Integration of Matsui's branch-and-bound method into both MILP- and SAT-based methods.  
<!-- - Nonlinear modeling for modular addition operations (planned/experimental). -->

---

## `diff_attacks(cipher, model_type, goal="search_best_diff_trail", add_constraints=None, **kwargs)`

### Summary

`diff_attacks` performs automated MILP/SAT-based differential cryptanalysis on block ciphers, supporting flexible model configuration and constraint injection.


### Parameters

* **cipher (`Cipher`)** The cipher object to analyze.

* **model\_type (`str`)** The automated model framework. 
  * 'milp': Mixed Integer Linear Programming
  * 'sat': Boolean Satisfiability

* **goal (`str`)** The specific cryptanalysis goal.
  * `'calculate_min_diff_active_sbox'`: Calculate the minimum number of differentially active S-boxes
  * `'search_best_diff_trail'`: Search for the best (lowest-weight/highest-probability) differential trail (default)
  * `'search_best_truncated_diff_trail'`: Search for the best truncated differential trail

* **add_constraints (`list`)** Additional constraints to be added to the model.
        
* **\*\*kwargs**   Optional advanced arguments for customizing modeling and solving. Common options:
  * `solver` (`str`): Solver name (e.g., "gurobi", "scip"). Defaults will be chosen if not specified.



### Function Workflow
The core logic of this function is illustrated in the following flowchart:
```mermaid
flowchart TD
    A[diff_attacks] --> B[Configure model version]
    A --> C[Add constraints]
    B --> D[Build the attacks model and solve the optimalsolution]
    C --> D
    D --> E[Return solution, obj]
```

### Returns
* **solution**  The variable assignment for the optimal solution.

* **obj**  The objective value of the optimal solution, such as the minimum number of active S-boxes or the minimum weight.

---

### Example Usage

```python
from differential_attacks import diff_attacks
from cipher_library import MyCipher

cipher = MyCipher(rounds=5)
solution, obj = diff_attacks(
    cipher,
    model_type='milp',
    goal='search_best_diff_trail',
    solver='gurobi',
    add_constraints=[...],  # optional
)
print("Best differential trail:", solution)
print("Objective value:", obj)
```


# Functionalities
The implemented functionalities are summarized in the table below:

| Cipher   | NumAS | BestDT | BestTDT | Dist. |
|----------|----------------|----------------|----------------|----------------|
| SPECK    | – | MILP-basic <br> MILP-matsui <br> SAT-basic <br> SAT-matsui| – | - |
| SIMON    | – | MILP-basic <br> MILP-matsui <br> SAT-basic <br> SAT-matsui| – | - |
| PRESENT  | MILP-basic <br> MILP-matsui <br> SAT-basic <br> SAT-matsui| MILP-basic <br> MILP-matsui <br> SAT-basic <br> SAT-matsui | – | - |
| GIFT     | MILP-basic <br> MILP-matsui <br> SAT-basic <br> SAT-matsui| MILP-basic <br> MILP-matsui | – | - |
| AES      | – | – | MILP-basic | – |
| SKINNY   |              |             |                |               |
| ASCON    | MILP-basic <br> MILP-matsui | MILP-basic <br> MILP-matsui | – | - |
| ROCCA_AD | – | – | – | MILP (forgery attacks) |
| SIPHASH  |              |             |                |               |

**Legend**  
- `NumAS`: Search for the minimum number of (related-key) differentially active S-boxes  
- `BestDT`: Search for the best (related-key) differential trails  
- `BestTDT`: Search for the best truncated (related-key) differential trails  
- `Dist.`: Search for distinguishers for constructing attacks
