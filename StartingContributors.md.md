# Quick Start for Contributors

This guide provides instructions for contributing to OCP.

---
## Contribution to Operators
1. **Adding New Operators**
  - Define a new operator class in `operators/operators.py`.
  - Implement the operator's functionality and modeling methods in alignment with existing operators.

2. **Extending Existing Operators**
  - Add new Python and C implementations to optimize performance in `generate_implementation()`.
  - Add new modeling techniques (e.g., "MILP", "SAT") by specifying `model_type` in `generate_model()`
  - Add new modeling versions (e.g., "diff", "truncated_diff", "linear") for various cryptanalysis techniques by specifying `model_version` in `generate_model()`.

---
## Contribution to Primitives
1. **Adding New Primitives**
  - Create a `new_primitive.py` file in `primitives/`.  
  - Define a new operator class in `new_primitive.py` and implement its structure in alignment with existing primitives.

2. **Extending Existing Primitives**
  - Add new representation modes by specifying `represent_mode` in the corresponding primitive class to enhance flexibility.

---
## Contribution to Cryptanalysis Techniques
  - Adding New Cryptanalysis Techniques

---
## Contribution to Automated Analysis Methods
  - Adding Automated Analysis Methods
  - Dynamic Solver Selection for Models
