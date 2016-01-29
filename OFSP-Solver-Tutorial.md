# OFSP Solver
In this tutorial we will construct a OFSP solver and evolve it through time. We will use the model (A -> B -> C) from the [model class tutorial](The Model Class).

```python
    # Constructor
	def __init__(self,model,compress_window,step_error,expander_name="SE1",validity_test=None):
		"""
		@brief OFSP solver for approximation the CME for a given model over time.
		@param model 			: CMEPY Model Class.
		@param compress_window 	: int , number of steps before compressing the domain.
		@param step_error		: float, global error allowed in the sink state per step.
		@param expander_name 	: str , "SE1" Simple N-step expander.
		@param validity_test	: func , Validity function on default looking for non negative states
		"""
```
So to make an OFSP solver, you have to pass it the following:

*  `model`, CMEPY model class
* `compress_window' : the number of steps after which a compression should happen
* `step_error` :



