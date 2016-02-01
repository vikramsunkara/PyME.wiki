# Hybrid FSP Solver Tutorial

We construct a hybrid approximation of the Zombie model. This model was first analysed by Jahnke 2011, parameters can be found in * "ON REDUCED MODELS FOR THE CHEMICAL MASTER EQUATION", MULTISCALE MODEL. SIMUL, Vol. 9, No. 4, pp. 1646-1676 *

The model has two species *S_1 (Zombies) * and *S_2 (Humans)* These undergo the following reactions:

Reactions | Propensity | Stoichiometry
----------|------------|---------------
S_1 -> death | 2.0 [S_1] | (-1,0)
S_2 -> death | 2.5 [S_2] | (0,-1)
-> S_1       | (0.0)     | (1,0)
-> S_2       | 75        | (0,1)
S_1 + S_2 -> S_1 + S_1 | 0.2[S_1][S_2] | (1,-1)


The model file for this is given in [link]. We evolve the system forward to `t=0.1` to have a smooth density so that we can project it into the hybrid framework. 

## Initialising the Hybrid Solver.

```python
#import model
from Zombie_model import * 


# import Hybrid Solver

from pyme.Hybrid_FSP import Hybrid_FSP_solver

"""
("S_1 = Zombies","S_2 = People")
* S_1 is considered stochastic 
* S_2 will be approximated by marginal distributions
"""
stoc_vector = np.array([True,False]) 

# initialising the Hybrid Solver
Zombie_solver = Hybrid_FSP_solver(Zombie_model,stoc_vector,"MRCE",1e-7)
Zombie_solver.set_initial_values(Zombie_OFSP.domain_states,Zombie_OFSP.p,t=Zombie_OFSP.t)
```
Here we are using the `'MRCE'`, Model Reduction by Conditional Expectations as the hybrid method. We initialise with the OFSP domain states and probability at time point `t=0.1`.




