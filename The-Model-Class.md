# CMEPY's model class

To understand how the model class works, let us consider writing a valid model class for a simple Enzyme cascade.
Let us consider three species: A, B and C. We have three reactions: 
+  A -> B
+  B -> C
+  C -> A

#### Importing the Model Class
```python
from pyme.model import Model
```
#### Making the Propensity Functions
```python
reaction_1 = lambda *x : 1.0*x[0]
reaction_2 = lambda *x : 1.0*x[1]
reaction_3 = lambda *x : 1.0*x[2]
```
The propensity functions take in a tuple `x`, a state in the state space, and return a non negative positive value. Above `x[0]` corresponds to species A and `x[1]` species B. One must be cautious to keep the positions consistent.
#### Making the stoichiometric vectors
```python
v_1 = (-1,1,0)
v_2 = (0,-1,1)
v_3 = (1,0,-1)
```

#### Choosing an initial vector
By default, you should pass the model file an initial state. This can be a tuple of zeros. This can be changed later in the solver.
```python
initial_states = (10,0,0)
```








