# Quick Start for Users

This guide provides a detailed, step-by-step tutorial on using OCP to implement various functionalities, including Python and C code implementations, as well as MILP and SAT models. All these features are integrated within `OCP.py`.

---
## Implementation of Primitives
Take Speck block cipher as an example, we demonstrate the implementation of cryptographic primitives within OCP. This includes variable initialization, cipher instantiation, Python and C code generation, and a visual figure of the primitive.

1. Import the necessary modules and instantiate the speck block cipher.
```python
import os
import primitives.speck as speck
import variables.variables as var
import implementations.implementations as imp 
import visualisations.visualisations as vis 

r = None
p_bitsize, k_bitsize, word_size, m = 32, 64, 16, 4
my_plaintext, my_key, my_ciphertext = [var.Variable(word_size,ID="in"+str(i)) for i in range(2)], [var.Variable(word_size,ID="k"+str(i)) for i in range(m)], [var.Variable(word_size,ID="out"+str(i)) for i in range(2)]
cipher = speck.Speck_block_cipher(f"SPECK{p_bitsize}_{k_bitsize}", (p_bitsize, k_bitsize), my_plaintext, my_key, my_ciphertext, nbr_rounds=r)
```

2. Generate and save Python and C code to implement the primitive encryption in both standard and unrolled versions.
```python
# Ensure the directory for storing files exists
os.makedirs("files", exist_ok=True)    

# Generate Python and C code files
imp.generate_implementation(cipher,"files/" + cipher.name + ".py", "python")
imp.generate_implementation(cipher,"files/" + cipher.name + "_unrolled.py", "python", True)
imp.generate_implementation(cipher,"files/" + cipher.name + ".c", "c")
imp.generate_implementation(cipher,"files/" + cipher.name + "_unrolled.c", "c", True)
```

3. Generate a visual representation(PDF diagram) of the primitive structure.
```
vis.generate_figure(cipher,"files/" + cipher.name + ".pdf")
```

4. Import the generated Python code and execute the cipher with test inputs to verify correctness.
```python
import files.SPECK32_64 as SPECK
import files.SPECK32_64_unrolled as SPECK_unrolled

# set plaintext and key
plaintext = [0x6574, 0x694c]
key = [0x1918, 0x1110, 0x0908, 0x0100]
ciphertext = [0x0, 0x0]

# test of the standard python implementation
SPECK.SPECK32_64(plaintext, key, ciphertext)
print('ciphertext', str([hex(i) for i in ciphertext])) # ciphertext ['0xa868', '0x42f2']

# test of the unrolled python implementation
SPECK_unrolled.SPECK32_64(plaintext, key, ciphertext)
print('ciphertext', str([hex(i) for i in ciphertext])) # ciphertext ['0xa868', '0x42f2']
```
After running the standard and unrolled implementations, the output should display identical ciphertext for the same test vectors.

---
## Automated Cryptanalysis against Differential Attacks
Take Speck block cipher as an example, we demonstrate the search for the best differential trail of r-round SPECK by using MILP- and SAT-based methods.

```python
import attacks.attacks as attacks 

r = 5
p_bitsize, word_size = 32, 16
my_input, my_output = [var.Variable(word_size,ID="in"+str(i)) for i in range(2)], [var.Variable(word_size,ID="out"+str(i)) for i in range(2)]
cipher = speck.Speck_permutation(f"SPECK{p_bitsize}_PERM", p_bitsize, my_input, my_output, nbr_rounds=r)
    

# TEST 1: Search for the best differential trail of r-round SPECK by solving MILP models
sol_list, obj_list = attacks.diff_attacks(cipher, model_type="milp")
print(f"the optimal solution:\n{sol_list[0]}\n the objective value: {obj_list[0]}")

# TEST 2: Search for the best differential trail of r-round SPECK by solving SAT models
sol_list, obj_list, variable_map = attacks.diff_attacks(cipher, model_type="sat")
print(f"the optimal solution:\n{sol_list[0]}\n variablemap in sat:\n{variable_map}\nthe objective value: {obj_list[0]}")
```