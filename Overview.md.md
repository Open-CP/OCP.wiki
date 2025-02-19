# Overview of OCP

## Symmetric primitives in OCP

In OCP, symmetric primitives are systematically described by their states, rounds, layers, and specific positions, and are represented as a series of interconnected components like S-boxes, XOR, and AND.

### Component Class

```mermaid
graph LR
    variables --> primitives
    operators --> primitives
    style operators fill:#cfc,stroke:#333,stroke-width:2px
    style primitives fill:#fcc,stroke:#333,stroke-width:2px
    style variables fill:#cff,stroke:#333,stroke-width:2px
```
In OCP, primitives are implemented across three Python files, each corresponding to a specific class that plays a role in the cryptographic system:

| File | Class | Description |
|------|------------|------------|
| `variables.py` | Variable |Implements the Variable class, which forms essential components of primitives.. |
| `operators.py` | Operator, Equal, Sbox, Matrix, etc. | Defines operators commonly used in cryptographic primitives. Users can extend this module by adding new operators. |
| `primitives.py` | State, Primitive, Permutation, Skinny_permutation, Block_cipher, Skinny_block_cipher, etc.|Manages the implementation of various symmetric-key primitives. Users can extend this module by adding new primitives. |

#### **1. Supported Cryptographic Operators**  
OCP supports multiple cryptographic operators. For each operator, the corresponding **Python code, C code, MILP model, SAT model, and CP model** are implemented. The tool also supports various model versions (e.g., `diff_0`, `truncated_diff`) for each operation, which are detailed described in the respective sections. 
The table below summarizes the currently implemented operators:  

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

**Notes**: Users can define and integrate their operators into the framework.


#### 2. Supported Symmetric Primitives  
OCP supports a wide range of symmetric primitives. The table below summarizes the currently implemented ciphers.  

| Cipher | Type | Description|
|--------|------|------|
| SPECK  | Permutation, Block Cipher |
| SIMON  | Permutation, Block Cipher |
| AES    | Permutation, Block Cipher |
| ASCON  | Permutation |
| SKINNY | Permutation, Block Cipher |
| GIFT   | Lightweight Block Cipher |
| ROCCA_AD | Permutation |
| Custom | User-defined Ciphers | Extendable |

**Notes**: Users can define and integrate their ciphers into the framework.

## Cryptanalysis Techniques

| `attacks.py` | - Implements multiple cryptanalysis techniques to evaluate cipher security.  support for **differential cryptanalysis (DC)**, **linear cryptanalysis (LC)**, **SAT-based attacks**, and **MILP-based attacks**. Contains various predefined attack implementations that can be applied to cryptographic primitives. |
| **SAT-Based Cryptanalysis** | Uses Boolean SAT solvers to attack cryptographic structures. | Planned |
| **MILP-Based Cryptanalysis** | Formulates cryptanalysis problems as MILP models. | Planned |

OCP has implemented several widely used cryptanalysis techniques, including:  

| Attack Type | Description | Method | Status |
|------------|------------|--------|--------|
| **Differential Cryptanalysis** | Search for differential characteristics with the highest probabilities. <br> Search for the minimal number of active S-boxes. <br> Search for the best truncated differential characteristics. | MILP, SAT | Implemented |
| **Linear Cryptanalysis** | . | | Planned |
| **Integral Cryptanalysis** | . | | Planned |
| **Impossible Differential Cryptanalysis** | . | | Planned |
| **Zero-Correlation Linear Cryptanalysis** | . | | Planned |

---
## Functionalities
| `tool.py` | Main entry point for the tool. This script is used to launch cryptanalysis tasks. Evaluates different cryptanalysis techniques against predefined metrics.  Allows researchers to test their implementations under controlled conditions.  |

The table below summarizes the **currently implemented functionalities**:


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
