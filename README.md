# 📡 Minitalk Project
*Small data exchange program using UNIX signals*

## 📝 Overview
Create a client-server program in C to exchange messages using **UNIX signals**. Learn about process communication, signal handling, and synchronization.

## 📖 Project Description
- Two programs: `client` and `server`.
- The `server` prints its PID and receives messages.
- The `client` takes the server PID and a string, sending the string via signals.
- Communication must only use `SIGUSR1` and `SIGUSR2`.
- Multiple clients can communicate consecutively without restarting the server.
- Messages must be displayed quickly.

## 💡 Key Concepts Learned
- UNIX signal handling (`signal`, `sigaction`, `sigemptyset`, `sigaddset`, `kill`).
- Process identification (`getpid`).
- Memory management (`malloc`, `free`).
- Timing and synchronization (`pause`, `sleep`, `usleep`).
- Error handling and robust client-server communication.

## 🛠️ Compilation and Usage
```
make
./server
./client <server_pid> "Your message here"
```
- The server prints the received message.
- Bonus: server can acknowledge every received message.
- Bonus: support for Unicode characters.

