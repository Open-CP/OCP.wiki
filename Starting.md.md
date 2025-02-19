# Quick Start Guide

This guide provides a detailed, step-by-step tutorial on using OCP to implement various functionalities, including Python and C code implementations, as well as MILP and SAT models. All these features are integrated within `tool.py`.

---
## Generating and Testing Operators

### Equal Operator
Below is an example demonstrating how to generate and test the `Equal` operator, implemented in the `TEST_Equal()` function.
written in `TEST_Equal()` function.

  ```python
import operators as op
import variables as var
import attacks 

# Define input and output variables
my_input, my_output = [var.Variable(2, ID="in"+str(i)) for i in range(1)], [var.Variable(2, ID="out"+str(i)) for i in range(1)]
print("Input:")
my_input[0].display()
print("Output:")
my_output[0].display()

# Instantiate Equal operator
equal = op.Equal(my_input, my_output, ID='Equal')

# Generate Python code
python_code = equal.generate_model(model_type='python', unroll=True)
print("Python code: \n", "\n".join(python_code))

# Generate C code
c_code = equal.generate_model(model_type='c', unroll=True)
print("C code: \n", "\n".join(c_code))

# Generate and solve corresponding MILP models under different model versions
for model_v in ["diff_0", "truncated_diff"]:
    milp_constraints = equal.generate_model(model_type='milp', model_version = model_v, unroll=True)
    print(f"MILP constraints with model_version={model_v}: \n", "\n".join(milp_constraints))
    attacks.attacks_milp_model(constraints=milp_constraints, solving_goal="all_solutions", filename=f'milp_{equal.ID}_{model_v}.lp')

# Generate and solve corresponding SAT models under different model versions
for model_v in ["diff_0", "truncated_diff"]:
    sat_constraints = equal.generate_model(model_type='sat', model_version=model_v, unroll=True)        
    print(f"SAT constraints with model_version={model_v}: \n", "\n".join(sat_constraints))
    attacks.attacks_sat_model(constraints=sat_constraints, solving_goal="all_solutions", filename=f'sat_{equal.ID}_{model_v}.cnf')
```
