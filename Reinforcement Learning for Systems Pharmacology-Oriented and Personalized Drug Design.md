[Paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC9824901)

### Expert Opinion
- The paper gives a balanced view: RL is useful for goal-directed molecular generation, but practical impact can be overestimated when rewards rely heavily on imperfect ML surrogate scorers.
- In that setting, optimization can exploit scoring artifacts and produce high-scoring molecules that are weakly novel, unrealistic, or not truly drug-like.
- The review is especially useful as a concise map of RL method families and their trade-offs for molecular design.

## Overview of RL
In RL, an agent interacts with a Markov Decision Process (MDP).

An MDP is often written as $(S, A, P, R, \gamma)$ where:
- $S$ is the state space
- $A$ is the action space
- $P$ is the transition dynamics
- $R$ (often denoted $r$) is the reward function, e.g. $r(s_t, a_t)$
- $\gamma \in [0,1]$ is the discount factor
- $R(\tau) = \sum_{t=1}^{\infty}\gamma^{t-1}r(s_t, a_t)$ is the discounted return along trajectory $\tau$

Value function: expected discounted return from state $s$ (paper Eq. 1).

Action-value function: expected discounted return from state-action pair $(s,a)$ (paper Eq. 2).

RL objective: maximize expected return, e.g. $\mathbb{E}[V(s_1)]$ with $s_1 \sim \mu$ (paper Eq. 3).

### Value Based
Learns value functions ($V$ or $Q$), then derives a policy from those values (for example, greedy or $\epsilon$-greedy action selection). Uses Bellman relations and TD updates. Representative methods include Q-learning, Sarsa, FQI, and DQN; DQN stabilizes neural value learning with target networks and replay buffers.

### Policy Based
Directly optimizes policy parameters to maximize expected return, typically via policy gradients (for example, REINFORCE). Gradients are based on log action probabilities weighted by returns or advantages. Common variance-reduction methods include reward-to-go and baselines.

### Actor Critic
Combines a policy (actor) with a value estimator (critic). The critic provides lower-variance training signals (for example TD error or advantage) for policy updates. Common variants include A2C/A3C, TRPO, PPO, and off-policy continuous-control methods such as DDPG, TD3, and SAC.

### Model Based
Uses an explicit model of dynamics for planning and policy improvement. Typical categories include: (1) shooting or MPC-style planning over action sequences, (2) joint model-policy optimization (PILCO-like approaches), and (3) Dyna-style methods that mix real and model-generated experience. These methods can be sample efficient but depend on model fidelity.

## Paper-Specific Takeaways (Systems Pharmacology + Personalized Design)
- RL is a strong framework for multi-objective molecular optimization (potency, selectivity, ADMET, and synthesizability), but outcomes depend heavily on reward construction.
- Reward misspecification is a central failure mode: agents can optimize proxy scores rather than genuine therapeutic relevance.
- Pharmacology-oriented tasks benefit from integrating mechanistic and systems-level constraints, not only black-box predictive models.
- Personalized design adds uncertainty and sparse labels (for patient subgroups), so external validation beyond in-silico reward gains is important.
- Practical guidance: use carefully shaped multi-term rewards, enforce chemical validity and diversity constraints, and evaluate with orthogonal tests to reduce reward hacking.

related
[[Related Note]]