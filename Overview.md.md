# Overview of OCP
---
## Symmetric primitives in OCP

In OCP, symmetric primitives are systematically described by their states, rounds, layers, and positions, and depicted as interconnected components like S-boxes, XOR, and AND, and are structured as directed acyclic graphs, with nodes representing the components and edges representing input/output connections.

In OCP, primitives are implemented across three Python files, each corresponding to a specific class that plays a role in the cryptographic system:

| File | Class | Description |
|------|------------|------------|
| `variables.py` | Variable |Implements the Variable class, which forms essential components of primitives.. |
| `operators.py` | Operator, Equal, Sbox, Matrix, etc. | Defines operators commonly used in cryptographic primitives. Users can extend this module by adding new operators. |
| `primitives.py` | State, Primitive, Permutation, Skinny_permutation, Block_cipher, Skinny_block_cipher, etc.|Manages the implementation of various symmetric-key primitives. Users can extend this module by adding new primitives. |

Below is a diagram illustrating how these components are interconnected within OCP:
```mermaid
graph LR
    variables --> primitives
    operators --> primitives
    primitives --> attacks
    solving --> attacks
    style operators fill:#cfc,stroke:#333,stroke-width:2px
    style primitives fill:#fcc,stroke:#333,stroke-width:2px
    style variables fill:#cff,stroke:#333,stroke-width:2px
    style attacks fill:#caf,stroke:#333,stroke-width:2px
    style solving fill:#faf,stroke:#333,stroke-width:2px
```

### **1. Supported Cryptographic Operators**  
OCP supports multiple cryptographic operators. For each operator, the corresponding **Python code, C code, MILP model, SAT model, and CP model** are implemented. The tool also supports various model versions for each operation, which are detailed described in the respective sections. The table below summarizes the currently implemented operators:  

| Operations    |Code       | MILP Model | SAT Model  | CP Model   |
|---------------|-----------|-----------|-----------|-----------|
| **Equal**     | ✅ Python  ✅ C   |✅ diff ✅ truncated_diff | ✅ diff ✅ truncated_diff | Planned |
| **Rot**       | ✅ Python  ✅ C   |✅ diff | ✅ diff | Planned |
| **Shift**     | ✅ Python  ✅ C   |✅ diff | ✅ diff | Planned |
| **ModAdd**    | ✅ Python  ✅ C   |✅ diff | ✅ diff | Planned |
| **bitwiseAND** | ✅ Python ✅ C   |✅ diff | ✅ diff | Planned |
| **bitwiseOR**  | ✅ Python ✅ C   |✅ diff | ✅ diff | Planned |
| **bitwiseXOR** | ✅ Python ✅ C   |✅ diff ✅ truncated_diff |✅ diff ✅ truncated_diff | Planned |
| **bitwiseNOT** | ✅ Python ✅ C   |✅ diff | ✅ diff | Planned |
| **Sbox**      | ✅ Python ✅ C   |✅ diff ✅ truncated_diff |✅ diff ✅ truncated_diff | Planned |
| **N_XOR**     | ✅ Python ✅ C   |✅ diff | ✅ diff | Planned |
| **Matrix**    | ✅ Python ✅ C   |✅ diff ✅ truncated_diff |✅ diff     | Planned |
| **ConstantAdd-xor** | ✅ Python ✅ C   |✅ diff | ✅ diff | Planned |
| **ConstantAdd-modadd** | ✅ Python ✅ C   | Planned | Planned | Planned |
| **ModMul**    | ✅ Python ✅ C   | Planned | Planned | Planned |

**Notes**: Users can define and integrate their operators into the framework.


### 2. Supported Symmetric Primitives  
OCP supports a wide range of symmetric primitives. The table below summarizes the currently implemented ciphers.  

| Cipher | Type | Description|
|--------|------|------|
| SPECK  | Permutation, Block Cipher | ARX ciphers |
| SIMON  | Permutation, Block Cipher | ARX ciphers |
| AES    | Permutation, Block Cipher | SPN ciphers |
| ASCON  | Permutation | SPN ciphers |
| SKINNY | Permutation, Block Cipher | SPN ciphers |
| GIFT   | Lightweight Block Cipher | SPN ciphers |
| ROCCA_AD | Permutation | SPN ciphers |

**Notes**: Users can define and integrate their ciphers into the framework.

---
## Cryptanalysis Techniques

OCP has implemented several widely used cryptanalysis techniques, including differential cryptanalysis, etc. For these techniques, OCP offers methods based on MILP, SAT, and CP. 
- **MILP-based methods**: . 
- **SAT-based methods**: . 

The cryptanalysis techniques and their methods are implemented in the `attacks.py` file, which contains various predefined attack strategies applicable to cryptographic primitives. A summary of these techniques and methods is provided in the table below:

| Cryptanalysis Techniques | Description | Methods |
|------------|------------|--------|
| **Differential Cryptanalysis** | Search for the best differential characteristics whose probabilities are highest. <br> Search for the minimal number of active S-boxes. <br> Search for the best truncated differential characteristics. | ✅ MILP <br> ✅ SAT <br> CP(Planned)|
| **Linear Cryptanalysis** | . | Planned |
| **Impossible Differential Cryptanalysis** | . | Planned |
| **Zero-Correlation Linear Cryptanalysis** | . | Planned |
| **guess-and-determine**| . | Planned |
| **Integral Cryptanalysis** | . | Planned |


---
## Functionalities
OCP provides the following functionalities:

1. automatically generate the Python and C code of the primitive encryption.
2. automatically generate MILP, SAT and CP models to search, for example, differential trails.
3. involving the "guess-and-determine" technique.

These functionalities, along with their respective tests, are executed through `tool.py`. The table below summarizes the currently implemented functionalities for primitives:

| Cipher | Encryption | Cryptanalysis|
|--------|------|------|
| SPECK_Permutation  | ✅ Python  ✅ C | ✅ MILP- and SAT-based search for the best differential trails 
| SPECK_Block_Cipher  | ✅ Python  ✅ C | ✅ MILP- and SAT-based search for the best related-key differential trails
| SIMON_Permutation  | ✅ Python  ✅ C | ✅ MILP- and SAT-based search for the best differential trails 
| SIMON_Block_Cipher  | ✅ Python  ✅ C | ✅ MILP- and SAT-based search for the best related-key differential trails 
| AES_Permutation  | ✅ Python  ✅ C | ✅ MILP-based search for the best truncated differential trails
| AES_Block_Cipher  | ✅ Python  ✅ C | ✅ MILP-based search for the best truncated related-key differential trails
| ASCON_Permutation  | ✅ Python  ✅ C | ✅ MILP- and SAT-based search for the best differential trails <br>  ✅ MILP- and SAT-based search for the minimal number of differentially active S-boxes
| SKINNY_Permutation  | ✅ Python  ✅ C | ✅ MILP-based search for the best truncated differential trails
| SKINNY_Block_Cipher  | ✅ Python  ✅ C | ✅ MILP-based search for the best truncated related-key differential trails
| GIFT_Permutation  | ✅ Python  ✅ C | ✅ MILP-based search for the best differential trails <br>  ✅ MILP- and SAT-based search for the minimal number of differentially active S-boxes
| GIFT_Block_Cipher  | ✅ Python  ✅ C | ✅ MILP-based search for the best related-key differential trails <br>  ✅ MILP- and SAT-based search for the minimal number of related-key differentially active S-boxes 
| ROCCA_AD_Permutation  | ✅ Python  ✅ C | ✅ MILP-based search for the best truncated differential trails that are used in Forgery attacks

**Note:** For each of the block ciphers above, we test the Python and C implementation codes generated by OCP using publicly available test vectors, confirming that the encryption results are consistent with the published results.

---
## Future Development  

We plan to enhance OCP by:  

- Adding more ciphers for benchmarking.  
- Expanding support for **new cryptanalysis techniques**.  

---
## Contributing to OCP  

OCP is an open-source project, and contributions are encouraged! You can contribute by:  
- Adding new operations.
- Adding new cryptographic primitives.  
- Adding new cryptanalysis techniques.  

To report bugs or request features, visit our **Issues** page.  
