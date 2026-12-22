# Udp Telemetry Simulator

This project was developed for **educational purposes** to practice low-level systems programming, network communication, and concurrency in the C programming language.

It features a client-server architecture where a simulated rocket sends telemetry data (altitude and speed) to a ground station (panel) over UDP. A mutex-protected ring buffer holds the most recent readings.

## 🚀 Features

*   **UDP Communication:** Fast, connectionless data transmission between the client (rocket) and server (panel) via `127.0.0.1:8080`.
*   **POSIX Threads:** Enqueue and dequeue operations run in threads created with the `pthread` library.
*   **Ring Buffer:** A circular queue with 5 slots (holding up to 4 readings), guarded by a `pthread_mutex_t`.
*   **Real-Time Simulation:** Live tracking of a falling rocket's altitude and speed, ending with automated impact detection.

## 📂 File Structure

*   **`rocket.c`**: The client module that generates the simulated telemetry data and transmits it to the server over UDP.
*   **`panel.c`**: The server module (ground station) that listens on port 8080, processes the incoming data, and prints it to the console.
*   **`ringbuffer.c`**: Contains the mutex-protected enqueue and dequeue functions shared between the client and server.
*   **`buffer.h`**: The header file defining the shared data structures and function prototypes.
*   **`Makefile`**: The build script that compiles the project.

## 🛠️ Build and Run Instructions

You need the `gcc` compiler and the `make` utility (a Linux environment is recommended).

**1. Compile the project:**
```bash
make
```
This generates two executables: `panel` and `rocket`.

**2. Start the server (ground station):**
```bash
./panel
```

**3. Launch the rocket simulation in a new terminal:**
```bash
./rocket
```

## 📝 Simulation Scenario

The `rocket` program starts at an altitude of 1000 units. In each loop iteration, it decreases the altitude and increases the speed. The data is written to the ring buffer and sent over the network via UDP. When the altitude reaches `0` with a positive speed, the `panel` program detects an impact and stops.
