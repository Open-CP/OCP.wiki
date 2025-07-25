# Overview

There are four main functions for SAT-based modeling and solving:

1. `modeling_solving_optimal_sat`: Finds the optimal solution by starting from objective value 0 and incrementally increasing until a solution is found.
2. `modeling_solving_optimal_start_from_sat`: General interface that incrementally solves SAT from a specified starting objective value to find the optimal solution within a defined maximum limit.
3. `modeling_solving_at_most_sat`: Solves the SAT model with an upper bound on the objective function (i.e., obj ≤ max_val).
4. `modeling_solving_exactly_sat`: Solves the SAT model with an exact constraint on the objective function (i.e., obj = exact_val).
