# Hybrid FSP Solver Tutorial

The hybrid FSP solver has the following parameters and attributes:

```python
class Hybrid_FSP_solver:
	"""
	Hybrid FSP solver class 

	Attributes
	----------------------------

	domain_states : ndarray
			The states of the hybrid state space with the conditional expectations substituted in the respective positions
			shape (num of species, num of states)
	p : ndarray
			marginal probability vector. shape (num of states)
	t : float
			time point of the solver
	print_stats : List
			some statistics of where the solver is at

	"""

	def __init__(self,model,stoc_vector,model_name,sink_error,jac=None):
		"""
		Hybrid_FSP_Solver which can compute MRCE and HL hybrid approximations for a given model. 

		Parameters
		----------------------------------
		model 		: model.Model
		stoc_vector : numpy.ndarray  
		model_name 	: str
						 	'MRCE' or 'HL'.
		sink_error 	: float
							 maximum error allowed in the sink state.
		jac 		: (List of Functions)
							 The jacobian of the propensity functions.
		
		@return Hybrid_FSP_Solver	
		"""

```


We construct a hybrid approximation of the [Zombie model](#source-code-zombie-model). This model was first analysed by Jahnke 2011, parameters can be found in * "ON REDUCED MODELS FOR THE CHEMICAL MASTER EQUATION", MULTISCALE MODEL. SIMUL, Vol. 9, No. 4, pp. 1646-1676 *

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
#importing model
from Zombie_model import * 
# import Hybrid Solver
from pyme.Hybrid_FSP import Hybrid_FSP_solver
```
We wish to split the system and treat the Zombies stochastically and the People as conditional expectations
```python
"""
("S_1 = Zombies","S_2 = People")
* S_1 is considered stochastic 
* S_2 will be approximated by marginal distributions
"""
stoc_vector = np.array([True,False]) 
```
To initialise the Hybrid FSP solver, you need to minimum pass the following variables:
* `model` a CMEPY model class 
* `stoc_vector` array saying which species should be considered stochastic
* `model` "HL" or "MRCE"
* `sink_error` maximum probability allowed into the sink state before expanding the domain
```python
# initialising the Hybrid Solver
Zombie_solver = Hybrid_FSP_solver(Zombie_model,stoc_vector,"MRCE",1e-7)
Zombie_solver.set_initial_values(Zombie_OFSP.domain_states,Zombie_OFSP.p,t=Zombie_OFSP.t)
```
Here we are using the `'MRCE'`, Model Reduction by Conditional Expectations as the hybrid method. We initialise with the OFSP domain states and probability at time point `t=0.1`.

## Stepping the Hybrid Solver

```python
T = np.arange(Zombie_OFSP.t,2.0,0.1)

for t in T:
	Zombie_solver.step(t)
	Zombie_solver.print_stats

Zombie_solver.plot()
``` 

The Hybrid FSP solver also has the functions:
* `probe_states`
* `check_point`
* `plot`
* `plot_checked`

like in the [OFSP solver](OFSP Solver Tutorial).

## Caution: Plotting
The Hybrid Solver uses the same plotting widget as the OFSP solver, hence care must be taken care when interpreting the marginal. The deterministically considered species will give a marginal in the widget, but this is not the true marginal, it is only how much probability is associated to the corresponding conditional expectation value. Which is meaningless. Only interpret the marginals of the stochastically considered species.

# Source Code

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


T = np.arange(Zombie_OFSP.t,2.0,0.1)

for t in T:
	Zombie_solver.step(t)
	Zombie_solver.print_stats

Zombie_solver.plot()
```

# Source Code Zombie Model
```python
from pyme.model import Model

# Coefficents

c_1, c_2, c_3, c_4, c_5 = 2.0, 2.5, 0.0, 75.0, 0.2

# Reactions

# S_1 -> *
r1 = lambda *x : c_1*x[0]
v1 = (-1,0)

# S_2 -> *
r2 = lambda *x: c_2 *x[1]
v2 = (0,-1)

# *> S_1
r3 = lambda *x : c_3
v3 = (1,0)

# * -> S_2
r4 = lambda *x : c_4
v4 = (0,1)

#S_1 + S_2 -> S_1 + S_1
r5 = lambda *x : c_5*x[0]*x[1]
v5 = (1,-1)

Zombie_model = Model( propensities = [r1,r2,r4,r5],
						transitions = [v1,v2,v4,v5],
						species = ("S_1 = Zombies","S_2 = People"),
						initial_state = (1,30)
	)

## We run a small OFSP to make the state space more regular.

from pyme.OFSP import OFSP_Solver

Zombie_OFSP = OFSP_Solver(Zombie_model,10,1e-6)

Zombie_OFSP.step(0.1)

Zombie_OFSP.plot()
```

