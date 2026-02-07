# Indoor Programmable Drone Swarm Testbed

## Motivation
Swarm robotics has gained significant attention due to its potential applications in search and rescue, environmental monitoring, warehouse automation, and autonomous transportation. Drone swarms provide an effective platform to study distributed networking, decentralized decision-making, and collision avoidance.

Most current swarm networking research relies heavily on simulations, which fail to capture real-world effects such as wireless interference, packet loss, communication delays, sensor noise, and the physical dynamics of drones. Existing physical swarm platforms are often expensive, proprietary, or difficult to modify, limiting experimentation.

This project addresses the need for an affordable, programmable, and indoor-friendly drone swarm platform that allows researchers and students to deploy custom algorithms, control networking conditions, and observe real-world swarm behavior in a safe and repeatable environment.

---

## Problem Statement
Current approaches to studying drone swarm networking and collision avoidance face several limitations:

- Over-reliance on simulations  
- Centralized control architectures  
- Limited ability to control networking conditions  
- Poor observability of swarm behavior  
- High hardware costs  

As a result, there is no widely accessible experimental platform that enables systematic real-world investigation of how network conditions and control dynamics influence swarm behavior and collision avoidance.

---

## Proposed Solution
This project develops a programmable indoor drone swarm testbed based on low-cost ESP32 mini drones. The system enables real-world experimentation on swarm networking and decentralized collision avoidance through:

- Decentralized onboard swarm intelligence  
- Accurate indoor localization  
- Configurable communication and networking conditions  
- Real-time monitoring and experiment logging  

---

## System Overview

### Hardware
- ESP32 microcontroller for onboard computation  
- UWB (Ultra-Wideband) modules for precise indoor localization  
- Lightweight quadcopter mini drone platform  

### Communication
- ESP-NOW peer-to-peer wireless communication  
- Beacon packets for neighbor discovery  
- State packets for distributed collision avoidance  

### Control and Networking
- Collision detection using inter-drone distance thresholds derived from UWB localization  
- Decentralized decision-making executed locally on each drone  
- Configurable packet loss, delay, and communication range for controlled networking experiments  
- Local PID controllers for flight stability  

### Experiment Management
- Master drone / hub used only for:
  - Experiment configuration  
  - Safety control  
  - Data collection  
- Web-based interface for experiment setup, monitoring, and log analysis  

---

## Expected Outcomes
- A functional indoor drone swarm research platform  
- Real-world datasets for swarm networking and collision avoidance studies  
- A reusable experimental framework suitable for:
  - Academic research  
  - Engineering education  
  - Demonstrations and prototyping  

---

## Conclusion
This project bridges the gap between simulation-based swarm studies and real-world experimentation by providing a low-cost, extensible, and programmable indoor drone swarm platform. The system enables systematic research in swarm robotics, distributed networking, and autonomous systems under realistic operating conditions.
