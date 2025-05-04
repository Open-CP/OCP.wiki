## Differential Cryptanalysis

OCP provides a unified and automated model framework for differential cryptanalysis. It integrates a broad range of functionalities and modeling techniques, enabling the evaluation of various ciphers under multiple attack scenarios.

---

### Supported Functionalities

- Calculating the minimum number of (related-key) differentially active S-boxes.  
- Searching for the best (related-key) differential trails.  
- Searching for the best truncated (related-key) differential trails.  
- Searching for differential distinguishers for constructing attacks, such as collision and forgery attacks.


### Automated Modeling Methods

- Traditional MILP and SAT-based modeling techniques.  
- Integration of Matsui's branch-and-bound method into both MILP- and SAT-based methods.  
<!-- - Nonlinear modeling for modular addition operations (planned/experimental). -->

The functionalities are summarized in the table below:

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
