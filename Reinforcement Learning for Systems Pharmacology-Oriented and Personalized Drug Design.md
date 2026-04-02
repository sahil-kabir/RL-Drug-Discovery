[Paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC9824901/#S23)
### Expert Opinion
- Author is hating here, claims its value is overestimated because the objective functions, when using ML scorers, produce molecules that are not out of distribution 

Anyways, it looks like theres a  good overview of RL methods here

## Overview of RL
In RL, we typically train an agent to interact with a Markov Decision Process (MDP)

An MDP is defined by the tuple $(S, A, P, R, \gamma)$ where:
- $S$ is the state space
- $A$ is the action space
- $P$ is the transition probability matrix
- $r(s_{t}, a_{t})$ is the reward function
- $\gamma \in [0,1]$ is the discount factor
- $R(\tau) = \sum_{t=t}^{\infty}\gamma^{t-1}r(s_{t}, a_{t})$  defines the discounted cumulative reward over a trajectory $\tau$

Value Function - expected discounted sum of rewards given $s$  [eq 1]

Action Value Function - expected discounted sum of rewards given $s, a$ [eq 2]

objective in RL - maximize expectation of reward accumulation $\mathbb{E} [V(s_1)], s_1 \sim \mu$ full version in [eq 3]
### Value Based

### Policy Based

### Actor Critic

### Model Based


related
[[Related Note]]