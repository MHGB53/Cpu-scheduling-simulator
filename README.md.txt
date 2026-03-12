# CPU Scheduling Simulator 🖥️

A command-line C program that simulates standard operating system CPU scheduling algorithms. This tool calculates and visualizes process execution timelines, providing metrics like Turnaround Time and Average Waiting Time.

## 🚀 Features
This simulator supports the following scheduling algorithms:
* **FCFS** (First-Come-First-Served)
* **SJF** (Shortest Job First - Preemptive/SRTF)
* **Priority Scheduling**
* **Round Robin**

## 🛠️ How to Compile and Run
Ensure you have a C compiler (like `gcc`) installed on your system.

1. Clone the repository:
   ```bash
   git clone [https://github.com/MHGB/cpu-scheduling-simulator](https://github.com/MHGB/cpu-scheduling-simulator.git)

Compile the code:
gcc main.c os.c -o scheduler

Run the executable:
./scheduler
