# Value Function Loss Too Large

**Author:** kapok

**Abstract:**
When I am training wheel-leg robot tracking task, I had encounter a problem which is the value function loss(Abbreviated as VFL) of A2C-PPO is too big And the loss gradully increase after 200 iterations. My analysis is as follow.

## Loss function and Explosion
### Loss Function
The Loss function of A2C is:
$$ Loss = ValueFuncLoss + SurrogateLoss  $$
Here, value function loss is:
$$ ValueFuncLoss= \frac{1}{N}(Return - Value)^2 $$ Where N is the quantity of sampled Trajectories.

And return is:
$$ Return = \sum_{k=0}^{T-t-1} \gamma^{k} r_{t+k} $$
The value is:
$$ Value=\theta^{critic}(s_t) $$
Surrogate loss is
$$ \mathbb{E}(\hat{A_t}exp( \frac{log(\pi _ \theta(a_t|s_t))}{log(\pi_{\theta_{old}} (a_t|s_t)})) ,t\in {trajectory} $$

### Loss Explosion
In my code, I have reward at range(0,30) according to the distance from ee to goal, since $ValueFunctionLoss=\frac{1}{N}(Return - Value)^2$, Let's assume that the average Loss is $\frac{30}{2}^2=225$,
That's why the Value Function Loss is big, which cause the policy will never converge.

## Solution
To avoid the diverge fo value function loss, the total rewards must be kept at range(0,1), which can be implement by rewards normalization.