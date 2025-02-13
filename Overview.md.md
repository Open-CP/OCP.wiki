# Overview of OCP

## Architecture  

OCP consists of **five main components**, each playing a specific role in the cryptanalysis process:

| File | Description |
|------|------------|
| `variables.py` | Implements the variable class, which is used to handle different components of the cryptanalysis process. |
| `operators.py` | Defines mathematical and logical operators used to model cryptographic primitives. New operators can be added here. |
| `primitives.py` | Implements various symmetric-key primitives. Users can extend this module by adding new primitives. |
| `attacks.py` | - Implements multiple cryptanalysis techniques to evaluate cipher security.  support for **differential cryptanalysis (DC)**, **linear cryptanalysis (LC)**, **SAT-based attacks**, and **MILP-based attacks**. Contains various predefined attack implementations that can be applied to cryptographic primitives. |
| `tool.py` | Main entry point for the tool. This script is used to launch cryptanalysis tasks. Evaluates different cryptanalysis techniques against predefined metrics.  Allows researchers to test their implementations under controlled conditions.  |

---
## Functionalities

OCP supports multiple cryptographic operations, algorithms, and attack techniques. The table below summarizes the **currently implemented functionalities**:
OCP supports a wide range of **cryptographic operations, ciphers, and attack techniques**. 

For each operation, the corresponding **Python and C code** is provided alongside the supported **MILP, SAT, and CP models**.  
Within these models, **variant model versions** (e.g., `diff_0`, `truncated_diff`) are detailed in the individual operation sections.  

### **1. Supported Cryptographic Operations**  
 
The table below summarizes the **currently implemented operations**.  

| Operations    |Code       | MILP Model | SAT Model  | CP Model   |
|---------------|-----------|-----------|-----------|-----------|
| **Equal**     | ✅ Python  ✅ C   |✅ diff ✅ truncated_diff | ✅ diff ✅ truncated_diff | ❌ |
| **Rot**       | ✅ Python  ✅ C   |✅ diff | ✅ diff | ❌ |
| **Shift**     | ✅ Python  ✅ C   |✅ diff | ✅ diff | ❌ |
| **ModAdd**    | ✅ Python  ✅ C   |✅ diff | ✅ diff | ❌ |
| **bitwiseAND** | ✅ Python ✅ C   |✅ diff | ✅ diff | ❌ |
| **bitwiseOR**  | ✅ Python ✅ C   |✅ diff | ✅ diff | ❌ |
| **bitwiseXOR** | ✅ Python ✅ C   |✅ diff ✅ truncated_diff |✅ diff ✅ truncated_diff | ❌ |
| **bitwiseNOT** | ✅ Python ✅ C   |✅ diff | ✅ diff | ❌ |
| **Sbox**      | ✅ Python ✅ C   |✅ diff ✅ truncated_diff |✅ diff ✅ truncated_diff | ❌ |
| **N_XOR**     | ✅ Python ✅ C   |✅ diff | ✅ diff | ❌ |
| **Matrix**    | ✅ Python ✅ C   |✅ diff ✅ truncated_diff |✅ diff     | ❌ |
| **ConstantAdd-xor** | ✅ Python ✅ C   |✅ diff | ✅ diff | ❌ |
| **ConstantAdd-modadd** | ✅ Python ✅ C   | ❌ | ❌ | ❌ |
| **ModMul**    | ✅ Python ✅ C   | ❌ | ❌ | ❌ |

**Note:** The tool supports specific **model_version** for each operation, e.g., `diff_0` and `diff_1` for modeling in differential cryptanalysis, which are described in their respective sections.

### 2. Supported Primitives  

The table below summarizes the **currently implemented ciphers**.  

| Cipher | Type | Description|
|--------|------|------|
| SPECK  | Permutation, Block Cipher |
| AES    | Block Cipher |
| GIFT   | Lightweight Block Cipher |
| Custom | User-defined Ciphers | Extendable |

Users can **define and integrate** their own cipher structures into the framework.

### 3. Supported Cryptanalysis Techniques  

OCP has implemented several widely used cryptanalysis techniques, including:  

| Attack Type | Description | Status |
|------------|------------|--------|
| **Differential Cryptanalysis (DC)** | Finds differential characteristics in ciphers. | Implemented |
| **Linear Cryptanalysis (LC)** | Evaluates linear approximations of cipher behavior. | Planned |
| **SAT-Based Cryptanalysis** | Uses Boolean SAT solvers to attack cryptographic structures. | Planned |
| **MILP-Based Cryptanalysis** | Formulates cryptanalysis problems as MILP models. | Planned |
| **Integral Cryptanalysis** | Studies integral properties of cipher structures. | Planned |
| **Zero-Correlation Linear Cryptanalysis** | Analyzes ciphers using zero-correlation linear approximations. | Planned |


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
