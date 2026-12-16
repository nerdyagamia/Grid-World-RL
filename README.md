# Grid World: Value and Policy Iteration

A Python notebook that finds the best policy for a 5×5 grid world with random movement, using two dynamic programming methods: **Value Iteration** and **Policy Iteration**.

Coursework for the AI course at the Faculty of Engineering, Alexandria University.

## The environment

| Row | Col 0 | Col 1 | Col 2 | Col 3 | Col 4 |
|---|---|---|---|---|---|
| **0** | R1 | +1 | 0 | −1 | R2 |
| **1–4** | +2 | +1 | 0 | −1 | −2 |

- **Actions:** up, down, left and right.
- **Movement:** the agent moves as intended 70% of the time, and in each of the other three directions 10% of the time.
- **Walls:** moving into a wall leaves the agent where it is.
- **Discount factor:** 0.95.
- **No terminal states:** the agent keeps collecting rewards, including by staying in a corner.

## Results

The notebook solves four combinations of the corner rewards.

| R1 | R2 | Best policy |
|---|---|---|
| 100 | 110 | Splits: the two left columns head for R1, the rest for R2 |
| 10 | 100 | Heads for R2 |
| 1 | 10 | Heads for R2 |
| 10 | 15 | Mostly heads for R2; the cells nearest R1 stay on the left |

Both methods reach the same values. In two cases their policies differ in a corner cell, where the actions are tied and equally good.

### Value Iteration

![State values and policy arrows for each reward combination](images/value_iteration.png)

The notebook also draws the same charts for [Policy Iteration](images/policy_iteration.png).

## Run it

```bash
pip install notebook numpy matplotlib
jupyter notebook grid_world_rl.ipynb
```

Run the cells in order. To try other rewards, edit the `reward_cases` list.
