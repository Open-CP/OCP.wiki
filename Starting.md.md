# Quick Start Guide

This guide provides a detailed, step-by-step tutorial on using OCP to implement various functionalities, including Python and C code implementations, as well as MILP and SAT models. All these features are integrated within `tool.py`.

---
## Test of Operators

### Equal Operator
Below is an example demonstrating how to generate and test the `Equal` operator, implemented in the `TEST_Equal()` function.

To instantiate `Equal` operator, run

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

equal = op.Equal(my_input, my_output, ID='Equal')
```

To generate Python code, run
```python
python_code = equal.generate_model(model_type='python', unroll=True)
print("Python code: \n", "\n".join(python_code))
```

To generate C code, run
```python
c_code = equal.generate_model(model_type='c', unroll=True)
print("C code: \n", "\n".join(c_code))
```

To generate and solve corresponding MILP models for differential cryptanalysis, run
```python
# Generate and solve MILP models under different model versions
for model_v in ["diff_0", "truncated_diff"]:
    milp_constraints = equal.generate_model(model_type='milp', model_version = model_v, unroll=True)
    print(f"MILP constraints with model_version={model_v}: \n", "\n".join(milp_constraints))
    attacks.attacks_milp_model(constraints=milp_constraints, solving_goal="all_solutions", filename=f'milp_{equal.ID}_{model_v}.lp')
```

To generate and solve corresponding SAT models for differential cryptanalysis, run
```python
# Generate and solve SAT models under different model versions
for model_v in ["diff_0", "truncated_diff"]:
    sat_constraints = equal.generate_model(model_type='sat', model_version=model_v, unroll=True)        
    print(f"SAT constraints with model_version={model_v}: \n", "\n".join(sat_constraints))
    attacks.attacks_sat_model(constraints=sat_constraints, solving_goal="all_solutions", filename=f'sat_{equal.ID}_{model_v}.cnf')
```

Implementations and tests for other operators are similar to those for the `Equal` operator and can also be found in corresponding methods within `tool.py`. 

---
## Test of Primitives
We demonstrate how to test cryptographic primitives, specifically using the Speck block cipher as an example. This includes variable initialization, cipher instantiation, Python and C code generation, and running tests to verify the cipher's functionality.

Import the necessary modules and instantiate the speck block cipher:
```python
import primitives as prim
import variables as var
import os

p_bitsize, k_bitsize, word_size, m = 32, 64, 16, 4
my_plaintext, my_key, my_ciphertext = [var.Variable(word_size,ID="in"+str(i)) for i in range(2)], [var.Variable(word_size,ID="k"+str(i)) for i in range(m)], [var.Variable(word_size,ID="out"+str(i)) for i in range(2)]
cipher = prim.Speck_block_cipher(f"SPECK{p_bitsize}_{k_bitsize}", version, my_plaintext, my_key, my_ciphertext, nbr_rounds=r)
```

Generate and save Python and C code for both the standard and unrolled versions of the cipher. Additionally, generate a visual representation of the cipher's structure:
```python
# Ensure the directory for storing files exists
os.makedirs("files", exist_ok=True)    

# Generate Python and C code files
cipher.generate_code("files/" + cipher.name + ".py", "python")
cipher.generate_code("files/" + cipher.name + "_unrolled.py", "python", True)
cipher.generate_code("files/" + cipher.name + ".c", "c")
cipher.generate_code("files/" + cipher.name + "_unrolled.c", "c", True)

# Generate a PDF diagram of the cipher
cipher.generate_figure("files/" + cipher.name + ".pdf")
```

Import the generated Python code and execute the cipher with test inputs to verify correct functionality. After running both versions of the cipher, the output should display the same ciphertext for both the standard and unrolled implementations. Users can set the plaintext and key in the C code to the same test vectors, to further validate the correctness of the C code implementations. 
```python
import files.SPECK32_64 as SPECK
import files.SPECK32_64_unrolled as SPECK_unrolled
plaintext = [0x6574, 0x694c]
key = [0x1918, 0x1110, 0x0908, 0x0100]
ciphertext = [0x0, 0x0]
SPECK.SPECK32_64(plaintext, key, ciphertext)
print('ciphertext', str([hex(i) for i in ciphertext]))

SPECK_unrolled.SPECK32_64(plaintext, key, ciphertext)
print('ciphertext', str([hex(i) for i in ciphertext]))
# ciphertext ['0xa868', '0x42f2']
```

---
## Test of Differential Cryptanalysis

The following example demonstrates how to search for the best differential trail of r-round SPECK by using MILP- and SAT-based methods.

```python
import attacks

r = 3
cipher = TEST_SPECK_PERMUTATION(r, version = 32) 
result = attacks.diff_attacks(r, cipher, model_type="milp") 
print("result by solving the milp model: ", result)
result = attacks.diff_attacks(r, cipher, model_type="sat") 
print("result by solving the sat model: ", result)
```