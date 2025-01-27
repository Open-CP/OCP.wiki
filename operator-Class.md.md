The "operator class" is a fundamental component in our graph modeling framework, which represents a constraint/operator object. It represents a type of node that can only be linked to Variable nodes, handling operations or constraints between groups of variables.

---

## Attributes
- **`input_vars`**: List of input variables associated with the operator.
- **`output_vars`**: List of output variables associated with the operator.
- **`model_version`**: Integer indicating the version of the model that this operator is associated with.
- **`ID`**: Unique identifier string for the operator.

---