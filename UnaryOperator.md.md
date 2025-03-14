# `UnaryOperator` Class

The `UnaryOperator` is a specialized subclass of the `Operator` class designed for operations that involve exactly one input and one output. This operator ensures that exactly one input and one output are provided, and typically checks that the bitsizes of input and output variables match, unless specifically designed to handle different sizes.

## Attributes
- **`input_vars`**: List of input variables. Must contain exactly one element.
- **`output_vars`**: List of output variables. Must also contain exactly one element.
- **`ID`** (optional): A unique identifier for the operator.

## Example
```python
# Example setup: Creating an instance of UnaryOperator with properly matched input and output
unary_op = UnaryOperator(input_vars=[Variable(bitsize=8, ID="input1")], 
                             output_vars=[Variable(bitsize=8, ID="output1")], 
                             ID="unary1")
```