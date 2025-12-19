# isaaclab-fanuc-Schunk-factory-Forge-peg-insert
This repository contains my custom modifications to the IsaacLab Factory/Forge PegInsert tasks (contact-rich assembly) — ported from Franka/Panda to a Fanuc robot with a Schunk gripper, including debugging tools, reward/state adjustments, and custom USD parts (peg/hole).

Focus: Peg-in-Hole (Factory PegInsert & Forge PegInsert).

Contents / Motivation

The goal is to build a robust RL environment for force- and contact-based assembly:

Factory PegInsert: Keypoint-based reward (pose/alignment-oriented) for centering and insertion.

Forge PegInsert: Extension with force/contact rewards + domain randomization (e.g., material, friction, dead-zone).
My changes mainly include:

Robotics porting (DOF/joint mapping) from Franka → Fanuc

Gripper integration (Schunk), including finger parameters, body names, and gripper DOFs

Observation/state dimension updates (asymmetric critic)

Custom parts (USD) & scene setup (table, placements)



