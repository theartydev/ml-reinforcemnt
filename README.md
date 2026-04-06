# SARSA vs Q-Learning on FrozenLake

This project implements and compares two Temporal Difference learning algorithms:
- SARSA (on-policy)
- Q-Learning (off-policy)

## 📌 Objective
To analyze differences in:
- Convergence
- Stability
- Exploration vs Exploitation

## 🧠 Environment
FrozenLake (stochastic grid environment)

## ⚙️ Algorithms Implemented
- Q-Learning
- SARSA

## 📊 Results
- Q-Learning converges faster but is more aggressive
- SARSA is more stable and cautious
- Both achieve similar performance eventually

## 📈 Visualization
Includes smoothed reward curves comparing both algorithms.

## 🚀 Tech Stack
- Python
- NumPy
- Matplotlib
- Gymnasium

## 📂 How to Run
```bash
pip install -r requirements.txt
jupyter notebook

📌 Key Learnings
	•	Difference between on-policy and off-policy learning
	•	Impact of stochastic environments on RL algorithms
	•	Trade-offs between stability and optimality