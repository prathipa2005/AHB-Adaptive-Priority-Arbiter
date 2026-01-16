# AHB Bus Arbitration using Adaptive Priority Arbiter

## 📌 Project Overview
This project implements and compares three arbitration techniques for AMBA AHB Bus:
- Fixed Priority Arbiter
- Round Robin Arbiter
- Adaptive Priority Arbiter (based on waiting time)

The goal is to eliminate starvation while maintaining good performance.

## 🧠 Problem with Existing Arbiters
- Fixed Priority: Fast but causes starvation
- Round Robin: Fair but increases latency
- Adaptive Priority: Dynamically changes priority based on waiting time

## 🚀 Proposed Solution
The Adaptive Priority Arbiter monitors how long each master waits and boosts its priority dynamically.

## 🛠️ Implemented Modules
- fixed_arbiter.v
- round_robin_arbiter.v
- adaptive_arbiter.v
- tb_ahb.v

## Simulation
Simulated using Verilog testbench.

## Author
Prathipa L  
3rd Year ECE, GCT Coimbatore
