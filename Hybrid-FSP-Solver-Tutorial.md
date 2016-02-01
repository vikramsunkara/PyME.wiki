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
 



