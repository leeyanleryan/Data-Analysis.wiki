## Linear Optimization
Linear Optimization is a mathematical model that aims to achieve a feasible solution (either maximum or minimum) where the objective function and constraints can be represented by linear relationships.

### Objective function
Our objective is to minimise the total deviation from the target or optimal allocation for each attraction. This can be represented as:

$$\text{Minimize } \sum_{i=1}^{n} d_i$$

where:
- $d_i$: the deviation of the staff allocated from the target staff allocated for attraction $i$

### Constraints
Constraint 1: the sum of staff allocations across all attractions should not exceed the total number of staff available. This can be represented as:

$$\sum_{i=1}^{n} x_i \leqslant T$$

where:
- $x_i$: the number of staff allocated to attraction $i$
- $T$: the total number of staff available on the chosen date

Constraint 2: each ride must have at least the minimum number of required staff, as assigned by USS. This can be represented as:

$$x_i \geqslant m \quad \forall i \in {1,2,...,n}$$

where:
- $x_i$: the number of staff allocated to attraction $i$
- $m$: the minimum number of staff to be allocated per ride

Constraint 3: each ride's staff allocation needs to be close to its target proportional allocation, with some minor deviations. This can be represented as:

$$x_i = target_i + d_i$$

where:
- $x_i$: the number of staff allocated to attraction $i$
- $d_i$: the devation of the staff allocated from the target staff allocated for attraction $i$

### Bar Plot of Attractions vs. Staff allocations using Linear Optimization
For this bar plot, we assume 500 total staff, and 5 minimum staff per attraction.
![attVSlinear500,5](https://github.com/user-attachments/assets/b3d0c7e2-039a-4ed6-8ac2-e7809feff510)

## Greedy Heuristic
Rather than viewing the problem as minimising the total deviation from the target allocation, we can instead view it more simply as minimising the wait times, if we assume that allocating 1 staff to an attraction would reduce the wait time. 

We can view our new problem as a non-linear Optimization problem, but taking a greedy approach is much simpler to understand and interpret. It is greedy as we are always allocating staff to the attraction that requires the highest time.

### Wait time
The wait time for each attraction $i$ after allocating $x_i$ staff can be represented as:

$$\text{(adjusted wait time)}_i = w_i \times \text{(reduction factor)}^{x_i - m}$$

where:
- $\text{(reduction factor)}$: each additional staff reduces the wait time by a factor, if $w_i=100$ and $\text{(reduction factor)}=0.9$, then having 1 additional staff would mean $\text{(adjusted wait time)}_i=100*0.9^{6-5}=90$
- $w_i$: wait time for attraction $i$
- $m$: the minimum number of staff to be allocated per ride

### Total wait time
Using the previous adjusted wait time function, the total wait time after adjustment can be represented as:

$$\text{Total wait time} = \sum_{i=1}^n \text{(adjusted wait time)}_i = \sum_{i=1}^{n} w_i \times \text{(reduction factor)}^{x_i - m}$$

### Objective function
Our objective is to minimise the total adjusted wait time. This can be represented as:
$$\text{Minimize } \sum_{i=1}^{n} w_i \times \text{(reduction factor)}^{x_i - m}$$

### Constraints
Constraint 1: the sum of staff allocations across all attractions should not exceed the total number of staff available. This can be represented as:

$$\sum_{i=1}^{n} x_i \leqslant T$$

where:
- $x_i$: the number of staff allocated to attraction $i$
- $T$: the total number of staff available on the chosen date

Constraint 2: each ride must have at least the minimum number of required staff, as assigned by USS. This can be represented as:

$$x_i \geqslant m \quad \forall i \in {1,2,...,n}$$

where:
- $x_i$: the number of staff allocated to attraction $i$
- $m$: the minimum number of staff to be allocated per ride

### Bar Plot of Attractions vs. Staff allocations using Greedy Heuristic
For this bar plot, we assume 500 total staff, and 5 minimum staff per attraction.
![attVSgreedy500,5](https://github.com/user-attachments/assets/e1f7522a-7cbf-4acc-8b51-6ebf1c357a43)

