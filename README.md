# Game-Theoretic Interaction Between Human and Autonomous Vehicles

**ECE 5644 Game Theory for Communication Networks · Final project · Ethan Kao**

Autonomous vehicles usually treat nearby human drivers as passive obstacles. Real drivers are strategic, varied, and sometimes aggressive. This project models a human driver and an autonomous vehicle (AV) as players in a **noncooperative, finite-horizon dynamic game**. The AV picks its acceleration online, balancing safety and progress.

## Approach

- **Two solution concepts:**
  - **Stackelberg equilibrium:** the human leads and the AV plays a best response.
  - **Nash equilibrium:** both players act simultaneously.
- **Model:**
  - Discrete-time vehicle dynamics with explicit safety constraints
  - A multi-objective payoff for progress, comfort and collision avoidance
- **Learning in games:** an online *aggressiveness estimator* infers how aggressive the human is and adjusts the AV's payoff weights.
- **Receding-horizon control:** the game is re-solved at every time step.

## Findings

- **Stackelberg control** keeps a **larger minimum following distance** when the human drives aggressively.
- **Nash control** is more efficient, but with smaller safety margins.

📄 Paper: [`Final Project/`](Final%20Project) · Literature: [`Project article/`](Project%20article)

## Also in this repo

Homework 1–5: Nash equilibria, mixed strategies, Stackelberg games, auctions, matching and coalitional games.
