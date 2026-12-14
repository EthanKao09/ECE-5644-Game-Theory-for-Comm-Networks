# Game Theory (ECE 5644)

## Final project: human drivers vs. self-driving cars as a game

Most autonomous driving stacks treat other cars like moving obstacles. Real drivers react to you, and some of them are aggressive. In this paper I set up the interaction between a human driver and an autonomous vehicle as a dynamic noncooperative game. The AV re-solves the game at every time step to pick its acceleration.

- I compared two setups:
  - Stackelberg: the human leads and the AV best-responds.
  - Nash: both act at the same time.
- The payoff weighs progress, comfort and collision avoidance. Safety constraints are built into the model.
- The AV keeps an estimate of how aggressive the human is and adjusts its own weights based on that.

In the car-following tests, Stackelberg kept a bigger gap when the human drove aggressively. Nash was more efficient but cut the safety margin closer.

The paper is in `Final Project/`. The papers I based it on are in `Project article/`.

The `HW 1` to `HW 5` folders have the homework.
