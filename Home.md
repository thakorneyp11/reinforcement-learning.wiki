## Algorithms Implemented
note: most algorithm explanation is included in their PRs

| Algorithm | Variants Implemented | PR |
| -- | -- | -- |
| **1. Dynamic Programming** | |
| Value iteration | - | |
| Policy iteration | - | |
| **2. Cross Entropy method** | |
| Cross Entropy method on CartPole environment | [`cross_entropy/cross_entropy_cartpole.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/cross_entropy/cross_entropy_cartpole.ipynb) | [#4](https://github.com/thakorneyp11/reinforcement-learning/pull/4) |
| **3. Monte Carlo** | | |
| MC Prediction and Control on custom Gridworld environment | [`monte_carlo/mc_prediction.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/monte_carlo/mc_prediction.ipynb) <br /> [`monte_carlo/mc_control.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/monte_carlo/mc_control.ipynb) | [#1](https://github.com/thakorneyp11/reinforcement-learning/pull/1) |
| MC Control on FrozenLake environment | [`monte_carlo/mc_control_frozenlake.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/monte_carlo/mc_control_frozenlake.ipynb) | [#1](https://github.com/thakorneyp11/reinforcement-learning/pull/1) |
| **4. Temporal Difference** | | |
| importable class | [`temporal_difference/algorithms.py`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/temporal_difference/algorithms.py) | [#2](https://github.com/thakorneyp11/reinforcement-learning/pull/2)|
| N-step SARSA, SARSAmax, Expected SARSA on CliffWalking environment | [`temporal_difference/sarsa_cliffwalking.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/temporal_difference/sarsa_cliffwalking.ipynb) | [#2](https://github.com/thakorneyp11/reinforcement-learning/pull/2)|
| Double Q-Learning on Taxi environment | [`temporal_difference/double_qlearning_taxi.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/temporal_difference/double_qlearning_taxi.ipynb) | [#5](https://github.com/thakorneyp11/reinforcement-learning/pull/5) |


### 4. Temporal Difference
- (PR [#2](https://github.com/thakorneyp11/reinforcement-learning/pull/2)) Feat: add Temporal Difference algorithm
- (PR [#5](https://github.com/thakorneyp11/reinforcement-learning/pull/5)) Feat: add Double Q-Learning on Taxi environment
- N-step SARSA, SARSAmax, Expected SARSA on CliffWalking environment: [temporal_difference/sarsa_cliffwalking.ipynb](https://github.com/thakorneyp11/reinforcement-learning/blob/master/temporal_difference/sarsa_cliffwalking.ipynb)
- Copy of above scripts as importable classes: [temporal_difference/algorithms.py](https://github.com/thakorneyp11/reinforcement-learning/blob/master/temporal_difference/algorithms.py)
- Double Q-Learning on Taxi environment: [temporal_difference/double_qlearning_taxi.ipynb](https://github.com/thakorneyp11/reinforcement-learning/blob/master/temporal_difference/double_qlearning_taxi.ipynb)

### 5. Function Approximation
- Function Approximation on MountainCar environment: [ref github](https://github.com/Duane321/mutual_information/tree/main/videos/function_approximation)

### 6. Deep Q-Networks
- (PR [#7](https://github.com/thakorneyp11/reinforcement-learning/pull/7)) Feat: add DQN algorithm on MountainCar environment
- Deep Q-Network (DQN) on MountainCar environment: [dqn/dqn_mountaincar.ipynb](https://github.com/thakorneyp11/reinforcement-learning/blob/master/dqn/dqn_mountaincar.ipynb)
- <del>N-step Deep Q-Network</del>
- <del>Categorical Deep Q-Network</del>
- <del>Double Deep Q-Network</del>
- <del>Dueling Deep Q-Network</del>
- <del>Dueling Double Deep Q-Network</del>

### 7. Policy Gradient
- (PR [#8](https://github.com/thakorneyp11/reinforcement-learning/pull/8)) Feat: add REINFORCE algorithm on LunarLander environment
- (PR [#9](https://github.com/thakorneyp11/reinforcement-learning/pull/9)) Feat: add REINFORCE for CartPole environment
- REINFORCE on Lunarlander environment: [policy_gradient/reinforce_lunarlander.ipynb](https://github.com/thakorneyp11/reinforcement-learning/blob/master/policy_gradient/reinforce_lunarlander.ipynb)
- REINFORCE on CartPole environment: [policy_gradient/reinforce_cartpole.ipynb](https://github.com/thakorneyp11/reinforcement-learning/blob/master/policy_gradient/reinforce_cartpole.ipynb)
- REINFORCE for continuous action space
- REINFORCE with baseline: [ref doc](https://medium.com/intro-to-artificial-intelligence/the-actor-critic-reinforcement-learning-algorithm-c8095a655c14)
- <del>Trust Region Policy Optimization (TRPO)</del>
- Proximal Policy Optimization (PPO)
- ref: All types of Policy Gradient https://lilianweng.github.io/posts/2018-04-08-policy-gradient/
- ref: PPO https://docs.cleanrl.dev/rl-algorithms/ppo/#experiment-results_2
- ref: PPO explanation https://jonathan-hui.medium.com/rl-proximal-policy-optimization-ppo-explained-77f014ec3f12
- ref: PPO from scratch https://iclr-blog-track.github.io/2022/03/25/ppo-implementation-details/
- ref: https://github.com/lucifer2859/Policy-Gradients/blob/master/ppo.py
- ref: https://towardsdatascience.com/proximal-policy-optimization-ppo-explained-abed1952457b

### 8. Actor-Critic (AC)
- Q Actor Critic
- TD Actor Critic
- Advantage Actor Critic (A2C)
- Advantage Actor Critic (A2C) in continuous actions
- <del>Asynchronous Advantage Actor Critic (A3C)</del>
- ref: https://towardsdatascience.com/understanding-actor-critic-methods-931b97b6df3f
- ref: https://medium.com/intro-to-artificial-intelligence/the-actor-critic-reinforcement-learning-algorithm-c8095a655c14
- ref: https://huggingface.co/learn/deep-rl-course/unit6/introduction?fw=pt
- ref: https://spikingjelly.readthedocs.io/zh_CN/0.0.0.0.8/clock_driven_en/7_a2c_cart_pole.html
- ref: https://github.com/lucifer2859/Policy-Gradients/blob/master/actor-critic.py

### 9. Deep Deterministic Policy Gradient (DDPG)
- <del>Deep Deterministic Policy Gradient (DDPG): [ref](https://spinningup.openai.com/en/latest/algorithms/ddpg.html)</del>
- <del>Twin Delayed DDPG (TD3): [ref](https://spinningup.openai.com/en/latest/algorithms/td3.html)</del>
- <del>Soft Actor Critic (SAC): [ref](https://spinningup.openai.com/en/latest/algorithms/sac.html)</del>
- https://github.com/trackmania-rl/tmrl

### X. Other Techniques
- On-policy vs. Off-policy
- Online Learning vs. Offline Learning
- "World model"
- <del>Exploration techniques<del>
- <del>Self-Imitation Learning on DQN to increase the training speed</del>
- https://docs.cleanrl.dev/
- https://docs.ray.io/en/latest/rllib/index.html#
- https://tianshou.readthedocs.io/en/master/
- https://github.com/thu-ml/tianshou/blob/master/docs/index.rst
- https://github.com/tinkoff-ai/CORL
- http://github.com/HumanCompatibleAI/imitation

## Advanced Algorithms
- Hierarchical Reinforcement Learning
- Multi-Agent Reinforcement Learning

## Tools
### 1. Custom Gridworld environment
- (PR [#1](https://github.com/thakorneyp11/reinforcement-learning/pull/1)) Feat: add Monte Carlo algorithm and custom Gridworld environment
- Custom Gridworld environment script: [environments/grid_world.py](https://github.com/thakorneyp11/reinforcement-learning/blob/master/environments/grid_world.py)
- ref: https://github.com/linesd/tabular-methods

### 2. ONNX model conversion and usage
- (PR [#3](https://github.com/thakorneyp11/reinforcement-learning/pull/3)) Feat: add algorithm conversion to ONNX format
- Sample model conversion and usage script: [onnx_export/sample_ppo.ipynb](https://github.com/thakorneyp11/reinforcement-learning/blob/master/onnx_export/sample_ppo.ipynb)