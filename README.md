# Bluetooth IoT Sensor Simulation (RFCOMM)

## Project Description
This project demonstrates a basic **IoT Gateway and Sensor Node** communication system using **Bluetooth RFCOMM sockets** in Python. 

The system consists of:
1.  **Server (Gateway)**: A Bluetooth listener that waits for a connection and displays incoming sensor data.
2.  **Client (Sensor Node)**: A simulation of a temperature sensor that generates random values and transmits them to the gateway every 5 seconds.

---

## Technical Setup
* **Protocol**: Bluetooth RFCOMM (Serial Port Profile simulation)
* **Bluetooth MAC Address Used**: `FC:6D:77:16:65:88`
* **Port/Channel**: 4
* **Language**: Python 3.x

---

## How to Run

### 1. Pre-requisites
* Ensure Bluetooth is **Enabled** on both the server and client devices.
* **Pair the devices** manually in your Operating System settings before running the scripts.

### 2. Start the Server (Gateway)
Run the server script first so it can listen for the incoming connection:
```bash
python server.py
