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
#### Making the Stoichiometric Vectors
```python
v_1 = (-1,1,0)
v_2 = (0,-1,1)
v_3 = (1,0,-1)
```

#### Choosing an Initial State
By default, you should pass the model class an initial state. This can be a tuple of zeros. This can be changed later in the solver. 
```python
x_0 = (10,0,0) # initial populations of the three species.
species_names = ('A','B','C')
```
The tuple `species_names` contains names of the individual species names which appear in the figures.

#### Putting it all together

```python
ABC_model = Model( propensities = [reaction_1,reaction_2,reaction_3],
                   transitions = [v_1,v_2,v_3],
                   initial_state = x_0,
                   species = species_names 
                  )
```
#### Model Attributes
ABC_model now has the following four attributes `propensities`, `transitions`, `initial_state` and `species`. To see what is stored in here you should print the items:
```python
print(ABC_model.propensities)
print(ABC_model.transitions)
print(ABC_model.initial_state)
print(ABC_model.species)

# inside a propensity
print(ABC_model.propensities[0](*ABC_model.initial_state))
```


## Source Code

``` python
from pyme.model import Model

# propensities
reaction_1 = lambda *x : 1.0*x[0]
reaction_2 = lambda *x : 1.0*x[1]
reaction_3 = lambda *x : 1.0*x[2]

# transitions
v_1 = (-1,1,0)
v_2 = (0,-1,1)
v_3 = (1,0,-1)

# starting state
x_0 = (10,0,0) # initial populations of the three species.
species_names = ('A','B','C')

# First Model Class
ABC_model = Model( propensities = [reaction_1,reaction_2,reaction_3],
                   transitions = [v_1,v_2,v_3],
                   initial_state = x_0,
                   species = species_names 
                  )

print(ABC_model.propensities)
print(ABC_model.transitions)
print(ABC_model.initial_state)
print(ABC_model.species)

# inside a propensity
print(ABC_model.propensities[0](*ABC_model.initial_state))
```





