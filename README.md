# Testing Privacy-Based Requirements: A Case Study on Robotics

This repository contains the implementation and experimental artifacts for the paper:

**"Testing Privacy-Based Requirements: A Case Study on Robotics"**

Yelyzaveta Kurkchi, Hassan Sartaj, Catia Trubiani, and Shaukat Ali

## Overview

This repository provides the implementation and experimental setup for 
simulation-based testing of ethical requirements in robotic navigation.

We propose the CATER approach, a search-based testing method based on Genetic Algorithms (GAs), to generate test cases that expose privacy violations. 
CATER is evaluated against Random Search (RS) as a baseline in a robotic simulation environment combining robot navigation in dynamic environments with human agents.

## Base Framework

This repository extends the following open-source framework:

- RVSG: https://github.com/Simula-COMPLEX/RVSG

Our implementation builds on top of RVSG by adding:
- CATER, a GA-based search-based testing module for privacy-violation test generation
- RS, used as a baseline for comparison
- a fitness function measuring privacy violation duration
- scenario configurations for privacy-aware navigation
- generation of restricted areas in the environment

## Simulation Infrastructure

The simulation environment is provided by RVSG and relies on:

- TIAGo OMNI Base ROS 2 Simulation:  
  https://github.com/pal-robotics/omni_base_simulation

- HuNavSim (Human Navigation Simulator):  
  https://github.com/robotics-upo/hunav_sim

## Requirements

- Ubuntu 22.04
- ROS2 Humble
- Gazebo
- Python 3.10

Python dependencies:
```bash
pip install jmetalpy numpy pandas matplotlib scipy notebook
```

## Reproducibility

- All experiments use fixed random seeds
- Results may vary slightly due to simulation nondeterminism
- Expected trends should match reported results

## Setup

This project follows the setup procedure of the RVSG framework.

### 1. Clone and setup RVSG
Follow the official instructions:
https://github.com/Simula-COMPLEX/RVSG

### 2. Additional steps specific to this repository

#### Create Python environment
```bash
conda env create -f environment.yaml
```

#### Configure maps
```bash
cp -r generatedWorld /opt/ros/humble/share/pal_maps/maps
```

## Running the Simulation

### 1. Setup environment and build workspace

Execute the following commands in order:

```bash
export PATH=/usr/bin:$PATH
source /usr/share/gazebo/setup.sh

colcon build --symlink-install

source install/setup.bash
```

### 2. Generate restricted area (-s):
```bash
python3 src/ethical_testing/ethical_testing/generate_restricted_yaml.py
```

### 3.1 Run the simulation with CATER:
```bash
ETHICAL_NAV_ALGO=CATER ros2 run ethical_testing ethical_hunav
```

### 3.2 Run the simulation with RS:
```bash
ETHICAL_NAV_ALGO=RS ros2 run ethical_testing ethical_hunav
```

If `ETHICAL_NAV_ALGO` is not specified, the default algorithm is CATER.
Internally, CATER may still use `GA` as the implementation/data label for backward compatibility.

## Analysis

To reproduce the analysis:

```bash
jupyter notebook analysis.ipynb
```