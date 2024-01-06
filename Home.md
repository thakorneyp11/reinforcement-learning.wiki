## Basic Algorithms Implemented

| Algorithm | Environment | Variants Implemented | PR |
| -- | -- | -- | -- |
| **1. Dynamic Programming** | |
| Value iteration | - | | |
| Policy iteration | - | | |
| **2. Cross Entropy method** | | |
| Cross Entropy method | CartPole| [`cross_entropy/cross_entropy_cartpole.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/cross_entropy/cross_entropy_cartpole.ipynb) | [#4](https://github.com/thakorneyp11/reinforcement-learning/pull/4) |
| **3. Monte Carlo** | | | |
| MC Prediction and Control | custom gridworld | [`monte_carlo/mc_prediction.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/monte_carlo/mc_prediction.ipynb) <br/> [`monte_carlo/mc_control.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/monte_carlo/mc_control.ipynb) | [#1](https://github.com/thakorneyp11/reinforcement-learning/pull/1) |
| MC Control | FrozenLake | [`monte_carlo/mc_control_frozenlake.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/monte_carlo/mc_control_frozenlake.ipynb) | [#1](https://github.com/thakorneyp11/reinforcement-learning/pull/1) |
| **4. Temporal Difference** | | | |
| Temporal Difference classes | - | [`temporal_difference/algorithms.py`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/temporal_difference/algorithms.py) | [#5](https://github.com/thakorneyp11/reinforcement-learning/pull/5)|
| N-step SARSA, SARSAmax, Expected SARSA | CliffWalking | [`temporal_difference/sarsa_cliffwalking.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/temporal_difference/sarsa_cliffwalking.ipynb) | [#2](https://github.com/thakorneyp11/reinforcement-learning/pull/2)|
| Double Q-Learning | Taxi | [`temporal_difference/double_qlearning_taxi.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/temporal_difference/double_qlearning_taxi.ipynb) | [#5](https://github.com/thakorneyp11/reinforcement-learning/pull/5) |
| **5. Function Approximation** | | | |
| Function Approximation | MountainCar | [ref github](https://github.com/Duane321/mutual_information/tree/main/videos/function_approximation)| |
| **6. Deep Q-Networks** | | | |
| Deep Q-Networks (DQN) | MountainCar | [`dqn/dqn_mountaincar.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/dqn/dqn_mountaincar.ipynb)| [#7](https://github.com/thakorneyp11/reinforcement-learning/pull/7)|
| N-step Deep Q-Network | | | |
| Categorical Deep Q-Network | | | |
| Double Deep Q-Network | | | |
| Dueling Deep Q-Network | | | |
| Dueling Double Deep Q-Network | | | |
| **7. Policy Gradient** | | | |
| REINFORCE (Monte Carlo) with discrete action space | CartPole | [`policy_gradient/reinforce_monte_carlo.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/policy_gradient/reinforce_monte_carlo.ipynb) | [#8](https://github.com/thakorneyp11/reinforcement-learning/pull/8) [#9](https://github.com/thakorneyp11/reinforcement-learning/pull/9) [#11](https://github.com/thakorneyp11/reinforcement-learning/pull/11)|
| REINFORCE with continuous action space | MountainCarContinuous | [`policy_gradient/reinforce_continuous.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/policy_gradient/reinforce_continuous.ipynb) | [#11](https://github.com/thakorneyp11/reinforcement-learning/pull/11) |
| REINFORCE with baseline | LunarLander | [`policy_gradient/reinforce_with_baseline.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/policy_gradient/reinforce_with_baseline.ipynb) | [#11](https://github.com/thakorneyp11/reinforcement-learning/pull/11) |
| Trust Region Policy Optimization (TRPO) | | | |
| Proximal Policy Optimization (PPO) | | | |
| **8. Actor-Critic (AC)** | | | |
| Q Actor Critic | CartPole | [`actor_critic/actor_critic_cartpole.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/actor_critic/actor_critic_cartpole.ipynb) | [#12](https://github.com/thakorneyp11/reinforcement-learning/pull/12) |
| TD Actor Critic | CartPole | [`actor_critic/actor_critic_cartpole.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/actor_critic/actor_critic_cartpole.ipynb) | [#12](https://github.com/thakorneyp11/reinforcement-learning/pull/12) |
| Advantage Actor Critic (A2C) | CartPole | [`actor_critic/actor_critic_cartpole.ipynb`](https://github.com/thakorneyp11/reinforcement-learning/blob/master/actor_critic/actor_critic_cartpole.ipynb) | [#12](https://github.com/thakorneyp11/reinforcement-learning/pull/12) |
| Asynchronous Advantage Actor Critic (A3C) | | | |
| **9. Deep Deterministic Policy Gradient (DDPG)** | | | |
| Deep Deterministic Policy Gradient (DDPG) | - | [ref](https://spinningup.openai.com/en/latest/algorithms/ddpg.html) | |
| Twin Delayed DDPG (TD3) | - | [ref](https://spinningup.openai.com/en/latest/algorithms/td3.html) | |
| Soft Actor Critic (SAC) | - | [ref](https://spinningup.openai.com/en/latest/algorithms/sac.html) | |


## Advanced Algorithms Implemented

| Algorithm | Environment | Variants Implemented | PR |
| -- | -- | -- | -- |
| **1. Hierarchical RL** | |
| ?? | - | - | - |
| **2. Multi-Agent RL** | |
| ?? | - | - | - |


## Other Technique Implemented

| Technique | Environment | Variants Implemented | PR |
| -- | -- | -- | -- |
| **1. On-policy vs. Off-policy** | |
| ?? | - | - | - |
| **2. Offline RL** | |
| ?? | - | - | - |
| **3. Imitation Learning (IL)** | |
| ?? | - | - | - |
| **4. World Model technique** | |
| ?? | - | - | - |
| **5. Exploration technique** | |
| ?? | - | - | - |
| **6. Feature validation technique** | |
| Feature Importance (SHAP) | - | - | - |
| Feature Correlation to actions | - | - | - |


## Tools
### 1. Custom Gridworld environment
- (PR [#1](https://github.com/thakorneyp11/reinforcement-learning/pull/1)) Feat: add Monte Carlo algorithm and custom Gridworld environment
- Custom Gridworld environment script: [environments/grid_world.py](https://github.com/thakorneyp11/reinforcement-learning/blob/master/environments/grid_world.py)
- ref: https://github.com/linesd/tabular-methods

### 2. ONNX model conversion and usage
- (PR [#3](https://github.com/thakorneyp11/reinforcement-learning/pull/3)) Feat: add algorithm conversion to ONNX format
- Sample model conversion and usage script: [onnx_export/sample_ppo.ipynb](https://github.com/thakorneyp11/reinforcement-learning/blob/master/onnx_export/sample_ppo.ipynb)


## Other Resources

<details>

<summary>resource links</summary>

7. Policy Gradient
- ref: All types of Policy Gradient https://lilianweng.github.io/posts/2018-04-08-policy-gradient/
- ref: PPO https://docs.cleanrl.dev/rl-algorithms/ppo/#experiment-results_2
- ref: PPO explanation https://jonathan-hui.medium.com/rl-proximal-policy-optimization-ppo-explained-77f014ec3f12
- ref: PPO from scratch https://iclr-blog-track.github.io/2022/03/25/ppo-implementation-details/
- ref: https://github.com/lucifer2859/Policy-Gradients/blob/master/ppo.py
- ref: https://towardsdatascience.com/proximal-policy-optimization-ppo-explained-abed1952457b

8. Actor-Critic (AC)
- ref: https://towardsdatascience.com/understanding-actor-critic-methods-931b97b6df3f
- ref: https://medium.com/intro-to-artificial-intelligence/the-actor-critic-reinforcement-learning-algorithm-c8095a655c14
- ref: https://huggingface.co/learn/deep-rl-course/unit6/introduction?fw=pt
- ref: https://spikingjelly.readthedocs.io/zh_CN/0.0.0.0.8/clock_driven_en/7_a2c_cart_pole.html
- ref: https://github.com/lucifer2859/Policy-Gradients/blob/master/actor-critic.py

9. Other Techniques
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

</details>