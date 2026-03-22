# C2 Beacon – Command & Control Simulation System

## Overview

C2 Beacon is an educational project that demonstrates how a basic command and control (C2) system works. It simulates the interaction between a central server and multiple beacon agents, allowing commands to be issued remotely and results to be collected in real time.

The goal of this project is to understand how attackers maintain communication with compromised systems, and how such activity can be detected from a defensive perspective.

---

## Features

* WebSocket-based communication between server and agents
* Beacon agent that connects to the server and waits for tasks
* Remote command execution and result collection
* Encoded message exchange using XOR + Base64
* Task queueing and asynchronous processing
* Real-time interaction through a simple operator interface
* Simulation of common attacker actions (system info, process listing, persistence)

---

## Tech Stack

* Python
* FastAPI
* WebSockets
* SQLite
* Docker (for setup and isolation)

---

## Architecture

The system consists of three main components:

1. **Beacon (Agent)**
   Runs on a target machine and connects back to the server. It receives tasks, executes them locally, and sends results back.

2. **Server**
   Handles beacon connections, manages task queues, and stores results. Acts as the central control point.

3. **Operator Interface**
   Used to send commands to beacons and view results. Communicates with the server in real time.

---

## How It Works

* The beacon starts and connects to the server using a WebSocket connection
* It registers itself by sending basic system information
* The server stores the beacon and keeps the connection open
* An operator sends a command through the interface
* The server queues the task and forwards it to the beacon
* The beacon executes the command and sends the output back
* The server stores the result and displays it to the operator

---

## Installation

```bash
git clone https://github.com/K1sh0rx/C2-Beacon.git
cd C2-Beacon
```

Start the system using Docker:

```bash
docker compose up --build
```

---

## Usage

Start a beacon agent:

```bash
just beacon
```

Open the operator interface in your browser:

```
http://localhost:47430
```

Once the beacon is connected, you can send commands and view results in real time.

---

## Example Commands

```
sysinfo
proclist
shell whoami
shell ls -la
```

---

## Detection Perspective

This project is intentionally simple and does not include evasion techniques. It is useful for understanding how defenders can identify C2 activity:

* Repeated outbound connections to the same server
* Long-lived WebSocket sessions
* Encoded message patterns
* Unusual process execution behavior on endpoints

---

## Limitations

* No encryption (only basic encoding)
* No process injection or stealth techniques
* Runs as a visible process on the host
* Not intended for real-world offensive use

---

## Learning Outcomes

* Understanding C2 architecture and communication flow
* Working with WebSockets for real-time systems
* Designing asynchronous task pipelines
* Simulating attacker techniques in a controlled environment
* Observing how such activity can be detected

