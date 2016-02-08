# OFSP Solver
In this tutorial we will construct a OFSP solver and evolve it through time. We will use the model (A -> B -> C) from the [model class tutorial](The Model Class).

```python
class OFSP_Solver:
	"""
	Attributes
	------------------------

	domain_states : ndarray 
		the states that the density is being computed over. They are stacked in a matrix of shape (num species, num states)

	p : ndarray
		the probability density vector. shape (num states,).

	t : float
	    time at which the solver is at.
	
	sink : float
		amount of probability that has accumulated in the sink state.

	print_stats : list
		a list of statistics that the solver is at.
		[ time , num of state, prob in sink, number of steps to compression ].

	"""

	def __init__(self,model,compress_window,step_error,expander_name="SE1",validity_test=None):
		"""
		OFSP solver for solving the CME for a given model over time.

		Parameters
		------------------------
		model 			: CMEPY Model Class
		compress_window : int , 
							number of steps before compressing the domain.
		step_error		: float, 
							global error allowed in the sink state per step.
		expander_name 	: str , 
							"SE1" Simple N-step expander.
		validity_test	: func , 
							Validity function is by default looking for non negative states
		"""
```
So to make an OFSP solver, you have to pass it the following:

*  `model`: CMEPY model class.
* `compress_window` : the number of steps after which a compression should happen.
* `step_error` : the amount of probability allowed to flow into the sink state in a single step of the solver.

With just these three parameters, you can initialise the FSP solver. Let us consider the following code:

### Initialising the Solver

```python
# calling the class
from pyme.OFSP import OFSP_Solver

# OFSP solver for the ABC model
OFSP_ABC = OFSP_Solver(ABC_model,10,1e-6)
```
In the above initialisation, we have asked to compress the state space every 10 steps and in each step a maximum of 1e-6 amount of probability can flow into the sink state.

#### Validity Test
Validity test is the passing of a function with which you can restrict the addition of states which are not in the state space. For example: If a specie could only take on two states, 1 or 0, then you can write a function which checks all new states added to the solver are valid. The function must take a matrix `X` which has shape *(num of species, num of states)* and then returns a boolean vector of length *num of states*. **By default a non negative validity function is set.** For the example of the [ABC model](The Model Class), we can write a function which conserves the total population.

```python
def validity_func(X):
  return np.sum(np.abs(X),axis=0) == 10 # since we started with 10 states.
# The solver initialisation would look like
OFSP_ABC = OFSP_Solver(ABC_model,10,1e-6,validity_test = validity_func)
```


### Stepping the Solver

```python
T = np.arange(0.01,1.0,0.01)
for t in T:
    OFSP_ABC.step(t)
    OFSP_ABC.print_stats # Prints some information of where the solver is.
```
**Caution: Please take sensible step sizes. If the density is transient, then smaller step sizes are appropriate to handle the domain expansion appropriately.**

You can check point the state space and the probability distribution at different points in time.

```python
OFSP_ABC.check_point()
```

### Plotting Marginals
```python
# non interactive
OFSP_ABC.plot()
# interactive
OFSP_ABC.plot(inter=True)
```
If you put the plot function inside the time loop and set `inter = True`, then at each step the marginals would be redrawn and you would have a ongoing visual. *Caution: Matplotlib's interactive mode is a bit funny, you will have to turn off the interactive mode manually to plot other items afterwards*

![Marginal Distribution](https://github.com/vikramsunkara/PyME/blob/master/pyme/Tutorial/ABC_model.png)
### Probing States

You can ask the solver to keep track of particular states at particular points in time. To do so, you need to stack the states you wish to probe into a numpy matrix with dimensions *( num of species , num of states to probe)*. Then calling the function `OFSP_Solver.probe_states(X)` will store the data internally.

```python

X = np.zeros((3,2))
X[:,0] = [8,2,0]
X[:,1] = [7,2,1]

OFSP_ABC.probe_states(X)

### To plot the probed and checked data.
OFSP_ABC.plot_checked()
```
![Marginal Distribution](https://github.com/vikramsunkara/PyME/blob/master/pyme/Tutorial/ABC_probed.png)
## Attributes 

The OFSP solver has the following attributes
* `t` : Current time point of the solver.
* `domain_states` : the current adaptive state space.
* `p` : the current probability distribution.
* `sink` : Probability lost so far into the sink state.

# Source Code

```python
import numpy as np

# Importing the model class
from pyme.Tutorial.ABC_model import ABC_model

# calling the class
from pyme.OFSP import OFSP_Solver

# OFSP solver for the ABC model
OFSP_ABC = OFSP_Solver(ABC_model,10,1e-6)

"""
# Example with Validity function

def validity_func(X):
  return np.sum(np.abs(X),axis=0) == 10 # since we started with 10 states.
# The solver initialisation would look like
OFSP_ABC = OFSP_Solver(ABC_model,10,1e-6,validity_test = validity_func)

"""

T = np.arange(0.01,1.0,0.01)
for t in T:
	OFSP_ABC.step(t)
	OFSP_ABC.print_stats 		# Prints some information of where the solver is.

	""" Runtime plotting"""
	#OFSP_ABC.plot(inter=True)  # For interactive plotting

	""" Check Point"""
	OFSP_ABC.check_point()

	""" Probing """
	X = np.zeros((3,2))
	X[:,0] = [8,2,0]
	X[:,1] = [7,2,1]
	OFSP_ABC.probe_states(X)


OFSP_ABC.plot()
OFSP_ABC.plot_checked()
```