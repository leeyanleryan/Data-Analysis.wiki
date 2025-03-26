# Question 3
How can we better allocate resources (staff, capacity) across different attractions and services to meet varying demand?
- Develop a model to optimize resource allocation across the venue.
- Incorporate factors such as peak hours, special events, and seasonal variations

## Point 1
The resources for this question will be the total number of staff. For attractions that require a longer wait time, we allocate more resources (staff) to that attraction. More staff means they can perform shifts, work faster in processing guests, and cater to those waiting in the queue like providing snacks or drinks. This could potentially shorten wait time, but mainly increase guest satisfaction and revenue, which aligns with the business objectives.

### Modelling
The "model" in this case is not a typical machine learning model as they are mainly used for predictions, but our problem deals with Optimization. We instead use Linear Optimization, as we want to optimise an objective given resource limitations. We will also consider a greedy approach to minimise wait time. Since there are 2 models, we will choose the model that allocates more staff to the attraction that has the highest wait time.

The good thing about greedy heuristic is that it always finds a feasible solution. It does so by iteratively reducing the wait time of the attraction with the longest wait time. However, the limitation of linear optimization is that it may fail to find feasible solutions sometimes. This doesn't mean that the linear optimization's solution is automatically better, but it allows the stakeholder to compare between the two allocations.

## Point 2
We will be making use of the predictions of guest flow and demand from Subgroup B Question 1 to optimize staff allocation for a certain day. The predictions incorporated factors like special events, seasonal variations and wait times from the previous day. This fits the needs of the requirements for point 2, excluding peak hours.

### Factors
The predicted wait times is able to factor in most of the necessary factors like special events and seasonal variations, except for peak hours. Since we are utilising all staff that has been allocated to rides, like if 500 staff were allocated to handling rides, then all 500 of them will be allocated, instead of 250 or a lower number. It is therefore safe to assume that peak hours has been accounted for in our optimal allocation.

### Bar plot of Attractions vs. Forecasted Wait Time
This allows us to see which rides have been forecasted to have higher wait times. It is most logical to allocate more staff to attractions that have a higher forecasted wait time. In our model, the optimal allocation may at times follow the distribution of this bar plot.

![image](https://github.com/user-attachments/assets/394709ae-a0e5-4da0-99dc-8333fc578b99)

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

![image](https://github.com/user-attachments/assets/78f1987f-f7a2-4a99-8a93-3f5abc8caa2c)

### Some thoughts on Linear Optimization
As can be seen from above, the two bar plots of attraction vs. wait time and attraction vs. staff allocation are very similar. 

This gives us some interpretation of the solution generated from the linear Optimization model. It would make sense that an attraction that has a higher waiting time would need more staff allocated to it. This would result in a proportionate output where the staff allocations are proportionally equal to the waiting times for all the attractions. So, the output is trivial in a sense as it can already be derived just from looking at the first bar plot without the need for the Linear Optimization model.

Linear Optimization may not always work. It sometimes fails to find a feasible solution. This gives us a need to find another approach that allows us to tackle the problem in not just a multi-faceted manner, but also more consistent in giving the user a satisfactory allocation.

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

$$\text{Total wait time} = \sum_{i=1}^n \text{(adjusted wait time)}_i$$

$$= \sum_{i=1}^{n} w_i \times \text{(reduction factor)}^{x_i - m}$$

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

![image](https://github.com/user-attachments/assets/c46f0f7e-e1c9-443d-940f-d48228ac6fc1)

### Some thoughts on Greedy Heuristic
The attraction vs. staff allocation bar plot looks less similar in terms of proportionality to the attraction vs. wait times bar plot.

Since we are trying to minimise total wait time, it makes sense that the ride with the highest wait time would be prioritised to have more staff allocated to it. However, this time we allocate more in proportion to the rest of the rides. In a sense, it is slightly more uniform and less one-sided.

This greedy approach is good as it would always give a feasible solution. However, one of its limitation is that it assumes the wait time will always decrease when more staff is allocated to a ride. This may or may not be necessarily true.

## Comparing Both Models
Now that we have two models that can optimize staff allocation, we need a way to decide the better model.

### Visualisations
The bar plot below compares the differences in optimal staff allocation distribution using both models, in the case of 500 total staff and 5 minimum staff per attraction.

![image](https://github.com/user-attachments/assets/552ac358-3198-42a3-a625-43fa68f46a78)

The bar plot below compares the differences in optimal staff allocation distribution using both models, in the case of 60 total staff and 1 minimum staff per attraction.

![image](https://github.com/user-attachments/assets/15ce6a40-5463-4bf5-a3a1-e133b36b102f)

### Important key findings for both models
We shall make a line plot. This line plot will consist of two lines, one for Linear Optimization, one for Greedy Heuristic. The y-axis will be the number of staff allocated to the attraction with the highest wait time. The x-axis will be the total number of staff to be used for allocation. We will be assuming each attraction requires 1 staff to be allocated. Thus, our lowest total staff allocated will be exactly the number of allocations, and will go up to a high number like 500.

We see that Linear Optimization has a linear increase. This could be attributed to the way the objective function and constraints are set up in the Linear Optimization. It is trying to minimise the deviation from the target allocation, and the target allocation according to it seems to be proportionate to the attraction vs. wait times bar plot. This means as there are more total staff, it will just allocate more and more proportionately, maintaining the distribution, so the increase is linear. 

We also see that Greedy Heuristic has a logarithmic increase. This could be attributed to the way the way the total wait time is being decreased, which is an exponential decrease. For every 1 staff allocated, the wait time for that attraction is multiplied by 0.95, or any other factor that we can choose. The exponential decrease in wait time might explain the logarithmic increase in allocation to the attraction with highest forecasted wait time.

![image](https://github.com/user-attachments/assets/8a85796b-5f35-45d4-92ea-615ee8e6c39b)

### Intersections in staff allocation
We see that there are two intersections, where both models allocated the same number of staff to the attraction with the highest wait time. This gives us an incentive to generate a bar plot for one of the intersections to see what the distributions of the two models would look like.

![image](https://github.com/user-attachments/assets/71cf155a-c69e-4f82-bff7-7106ffb01867)

We pick a total staff at random to do visual comparison. Generally, Linear Optimization follows the distribution of attraction vs wait times. more closely. This is likely attributed to the objective function, which minimises deviation from the target allocation, and it follows the distribution more proportionately.

![image](https://github.com/user-attachments/assets/045f02fb-b228-45b8-b215-a02cad53fc3e)

### Diving more into Greedy Heuristic
We are looking into how reduction factor can affect the allocation of Greedy Heuristic, mainly the allocation to the attraction with highest wait time. We consider the reduction factors 0.90, 0.91, ..., 0.98, 0.99. As seen below, the higher the reduction factor, the more staff allocated to the attraction with highest wait time.

We can stick to using 0.95 as our reduction factor since it offers a balanced amount of staff allocation, not too high, not too low. It is not wise to put too many staff into one attraction as they may not be able to contribute much when there's already a lot of staff present, so it is better to allocate them to other attractions.

![image](https://github.com/user-attachments/assets/a3f97461-b0ed-48d8-9dd0-0516383553b5)

### Miscellaneous Analysis
Comparing time taken for Linear Optimization to find a solution vs time taken for Greedy Heuristic to find a solution. Since they are both relatively quick, taking milliseconds to run, this comparison is rather trivial.

![image](https://github.com/user-attachments/assets/50c20cc6-765e-4dee-860b-bf313ab6d59a)

## Deciding which allocation to use
We will choose the model that allocates more to the attraction with highest forecasted wait time. We do so as it not only makes the most sense, but the relevant model follows more closely to the distribution of the bar plot in the attraction vs. wait times. This decision is done inside the choose_allocation function that picks the better allocation, showing the number of staff allocation per attraction, and shows the bar plot showing the allocation comparison.

Additionally, there are multiple intersections where both models allocate the same number of staff to the attraction with the highest wait time. At that point, Linear Optimization follows the distribution of attraction vs. wait times more closely, so we will be choosing Linear Optimization over Greedy Heuristic when the allocations to the attraction with the highest wait times are tied.

The caveat is that sometimes, a more uniform distribution can be better, where the staff allocation is not all focused on the attraction with the highest wait time, but also consider the rest of the attractions. This is why the choice given by the model is likely one with good reasoning, but it ultimately depends on the user who decides the allocation. Having two different allocations means that the user can choose to pick the one not recommended by our model, should they see it being more fit to handle the guests waiting.

### Usage
The user is able to pick a certain day within the forecasted wait times. They can then change the total number of staff to handle the attractions. They also can change the minimum number staff that is required per attraction. The reduction factor for Greedy Heuristic is defaulted to be 0.95, but the user can also change it if needed. They can choose to save the plot as a .png image.

The code will check the min staff per attraction, ensuring it is logical. It gets the optimal allocations of Linear Optimization and Greedy Heuristic, decides the optimal allocation and shows it immediately at the top. It also shows the number of staff to be allocated per attraction, sorted by attraction name in increasing order, allowing the user to allocate easily. It will also show the visual comparison of allocation using bar plot below.

![image](https://github.com/user-attachments/assets/128d8177-ea65-46b4-bef7-226bf9b2237a)

![image](https://github.com/user-attachments/assets/44cba057-40da-4bce-87a2-f20851f3abf5)