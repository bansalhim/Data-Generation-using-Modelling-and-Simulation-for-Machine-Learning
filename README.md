# Assignment: Data Generation using Modelling and Simulation for Machine Learning

**Student Name:** Himanshu Bansal  
**Roll No:** 102303786  
**Tools Used:** SimPy, Python, Scikit-Learn  

---

## 📌 Project Overview
This project demonstrates the complete pipeline of generating a synthetic dataset using **Discrete-Event Simulation (DES)** and using that data to train **Machine Learning models**.

The objective is to model a **Queueing System** (M/M/n queue) where customers arrive, wait for a server, get served, and leave. By simulating this process thousands of times with different parameters, we create a dataset to predict the **Average Waiting Time** based on system configuration.

---

## ⚙️ Step 1: Simulation Logic (SimPy)
We used the `SimPy` library to build the simulation environment.

### The Logic (`run_simulation` function)
The simulation models a real-world service center with the following components:
1.  **Arrival Process**: Customers arrive randomly following an exponential distribution (`1.0 / arrival_rate`).
2.  **Resource (Servers)**: A limited number of counters (`n_servers`) handle the customers.
3.  **Queueing**: If all servers are busy, customers wait in a queue.
4.  **Service Process**: Once a server is free, service begins and takes a random amount of time (`1.0 / service_time`).
5.  **Metric**: We calculate `Wait Time = Service Start Time - Arrival Time`.

### ✅ Verification Run
Before generating the full dataset, a single test run was performed to verify the logic:
* **Input**: Arrival Rate = 5, Service Time = 4, Servers = 2
* **Output (Avg Wait)**: `0.6982` (This confirms the simulator is working correctly).

---

## 📊 Step 2: Data Generation
To build a robust dataset for Machine Learning, we ran the simulation **1000 times**. For each run, we randomized the input parameters within realistic bounds.

### Parameter Ranges (Features)
We used the following bounds for random sampling:
| Parameter | Range | Description |
| :--- | :--- | :--- |
| **Arrival Rate** | `1` to `10` | Customers arriving per time unit. |
| **Service Time** | `2` to `8` | Average time taken to serve one customer. |
| **Servers** | `1` to `5` | Number of active service counters. |

### The Target Variable
* **Avg_Wait**: The average time a customer waited in line during that simulation run.

**Dataset Statistics:**
* Total Samples: 1000
* Mean Waiting Time: ~3.72 units
* Max Waiting Time: ~55.90 units (High congestion scenarios)

---

## 🧠 Step 3: Machine Learning Modeling
We treated this as a **Regression Task** to predict `Avg_Wait` based on `Arrival_Rate`, `Service_Time`, and `Servers`.

### Models Implemented
We trained and evaluated the following models:
1.  **Linear Regression** (Baseline)
2.  **Ridge Regression** (Regularized Linear)
3.  **Decision Tree Regressor** (Non-linear)
4.  **Random Forest Regressor** (Ensemble)
5.  **K-Neighbors Regressor** (Distance-based)
6.  **Support Vector Regressor (SVR)**
7.  **Neural Network (MLPRegressor)** (Deep Learning)

---

## 🏆 Step 4: Results & Conclusion
The models were evaluated using **Mean Squared Error (MSE)** and **R² Score**.

### Findings
* Linear models failed to capture the complexity of the queueing system.
* Non-linear models (Trees and Neural Networks) performed significantly better because waiting times grow exponentially as the system nears capacity.

### ✅ Best Performing Model
* **Model**: **Neural Network (MLPRegressor)**
* **Mean Squared Error (MSE)**: `19.9659`
* **Conclusion**: The Neural Network successfully learned the complex, non-linear relationship between the system parameters and customer waiting times.

---

## 💻 How to Run this Project

### 1. Install Dependencies
Run the following command to install the required libraries:
```bash
pip install simpy numpy pandas scikit-learn matplotlib
