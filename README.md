🧠 RL-Based Adaptive Scheduling for Operating Systems

Adaptive CPU Scheduling using Reinforcement Learning (Single-Core & Multi-Core Systems)
📍 University of Southern California
📅 Feb 2025 – Apr 2025

🚀 Overview

Traditional CPU scheduling algorithms like FCFS, SJF, and Round Robin rely on static heuristics and struggle under dynamic and unpredictable workloads.

This project explores Reinforcement Learning (RL)–based adaptive CPU scheduling, demonstrating how intelligent agents can learn optimal scheduling policies that outperform classical schedulers across key performance metrics.

The system simulates both single-core and multi-core CPU environments and evaluates multiple RL algorithms under varying workload conditions.

🎯 Objectives

Design a custom OS scheduling simulation to model realistic CPU workloads

Evaluate RL-based schedulers against traditional baselines

Compare single-agent vs multi-agent RL approaches

Analyze performance across throughput, waiting time, turnaround time, response time, and context-switch overhead

🧩 System Design
🔹 Single-Core Scheduling

Implemented and evaluated:

DQN (Deep Q-Network)

PPO (Proximal Policy Optimization)

Key Findings:

DQN achieved the highest throughput

PPO minimized context-switch penalties

Both RL approaches adapted better than heuristic-based schedulers under changing workloads

🔹 Multi-Core Scheduling

Designed a Multi-Agent Reinforcement Learning (MARL) framework using:

MAPPO (Multi-Agent PPO)

QMIX

Key Findings:

QMIX delivered:

Lowest turnaround time

Highest overall CPU efficiency

MAPPO minimized:

Waiting time

Response time

Both approaches outperformed FCFS, SJF, and Round Robin consistently

📊 Performance Metrics Evaluated

Throughput

Turnaround Time

Waiting Time

Response Time

Context-Switch Overhead

CPU Utilization / Efficiency

🧠 Why Reinforcement Learning?

Unlike static schedulers, RL agents:

Learn directly from system feedback

Adapt to dynamic workloads

Optimize long-term performance instead of greedy heuristics

Scale effectively in multi-core environments

This makes RL a strong candidate for next-generation OS scheduling.

🛠️ Technologies & Tools

Python

Reinforcement Learning

DQN

PPO

MAPPO

QMIX

Custom OS Scheduling Simulator

Performance Evaluation & Statistical Analysis

📈 Results Summary
Scheduler	Key Strength
DQN	Highest throughput
PPO	Lowest context-switch overhead
QMIX	Lowest turnaround time, highest efficiency
MAPPO	Best waiting & response times
FCFS / SJF / RR	Consistently outperformed
📌 Key Takeaway

Reinforcement Learning–based schedulers demonstrate superior adaptability, scalability, and efficiency compared to traditional CPU scheduling algorithms—especially in multi-core systems with dynamic workloads.

🔮 Future Work

Extend simulation to heterogeneous cores

Integrate real OS traces

Explore hierarchical RL schedulers

Benchmark against Linux CFS-style policies
