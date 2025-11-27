
# 🌱 FarmSmart — Reinforcement Learning for Efficient Irrigation

This project is all about building a smart irrigation system using Reinforcement Learning.
Instead of manually deciding how much water to give to crops, the model learns this automatically based on real environmental data like moisture, temperature, humidity, crop type, and soil type.

FarmSmart is divided into **three phases**:

---

## ⭐ Phase A1 — Basic Reinforcement Learning

In this part, I implemented simple RL methods like:

* Monte Carlo
* TD(0)
* SARSA
* Q-Learning

This helped me understand how RL works and how an agent learns from rewards.

---

## ⭐ Phase A2 — Data-Driven Environment

Here I used the actual dataset (`data_core.csv`) and created:

* Crop-wise and crop–soil-wise moisture targets
* A more realistic environment
* Weather-based evaporation and random rainfall

This made the RL training more meaningful and closer to real farming.

---

## ⭐ Phase A3 — Deep Q-Network (DQN)

This is the main part of the project.
I built a DQN model that learns irrigation decisions from continuous inputs:

```
[Moisture, Temperature, Humidity, Crop, Soil]
```

The DQN uses a neural network, replay buffer, epsilon-greedy exploration, and a target network to learn stable irrigation patterns.

The actions the agent can take:

```
0 → No water
1 → Low
2 → Medium
3 → High
```

---

## 🧠 What the Model Learns

The model tries to keep moisture in the ideal range (different for each crop-soil type) by getting:

* Positive rewards for correct irrigation
* Negative rewards for under/over watering
* A penalty for wasting water

Over time, it starts making smart decisions.

---

## 📈 Results

* DQN performs much better than simple RL
* Moisture stays stable
* Water usage goes down
* The agent learns when to irrigate and when not to

---

## 📁 Project Files

* **A1/** → Basic RL algorithms
* **A2/** → Data-driven environment using the dataset
* **A3/** → DQN implementation
* **data/** → Dataset used
* **README.md** → Project info

---

## 👩‍💻 Team Members

* Diksha
* Diwanshi
* Harshada

---

## 📬 Contact

If you want to reach out, you can email me at:
**[harshadadkokande@gmail.com](mailto:harshadadkokande@gmail.com)**

---


