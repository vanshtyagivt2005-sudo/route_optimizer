#  Smart Delivery Route Optimizer


##  Overview

This project is a simplified simulation of a dynamic routing engine, similar to those used by food delivery and ride-sharing companies. It combines **Data Structures and Algorithms (DSA)** with basic **Machine Learning (ML)** to calculate the most efficient route between two points on a map while accounting for real-time traffic conditions.

---

##  Motivation

While studying **Data Structures and Algorithms**, I recently learned about **graphs** and **Dijkstra's algorithm**. I became curious about how these concepts are applied in real-world systems, particularly in navigation apps that update routes on the fly.

This project was built as an exploration into how raw algorithms (like shortest-path) interact with dynamic, unpredictable data (like traffic and weather).



##  Problem Statement

Traditional shortest-path algorithms assume that edge weights (the distance or time between nodes) are static. However, in the real world, travel time fluctuates constantly based on external factors like the time of day and weather conditions. A static graph is insufficient for real-world logistics.

This project attempts to solve that by introducing a dynamic element: **edge weights that adapt based on predictive machine learning before the routing algorithm calculates the optimal path.**



##  How It Works

The project is broken down into **two distinct phases**:

###  Traffic Prediction (Machine Learning)

* The system uses a **K-Nearest Neighbors (KNN) Regressor**.
* It is trained on mock historical data with features including the **time of day** and **weather severity**.
* Given a current scenario *(e.g., 5:00 PM during a rainstorm)*, the KNN model predicts a **Traffic Multiplier** by looking at the most similar historical conditions.

###  Route Optimization (DSA)

* The city map is represented as a **Graph** using an **Adjacency List**.
* Before calculating the route, the base travel time of every road (edge) is multiplied by the ML-predicted **Traffic Multiplier**.
* **Dijkstra's Algorithm**, implemented using a **Priority Queue (Min-Heap)**, traverses this updated graph to find the true fastest route for the current conditions.

---

##  Technologies Used

*  Python 3.x
*  scikit-learn *(for the KNN Regressor)*
*  heapq *(Python standard library for the Min-Heap)*
*  numpy *(for data manipulation)*

---

##  Usage

To run the simulation, execute the script from the terminal:

```bash
python traffic_ml_predict.py
```

The script will:

 Initialize the graph.
 Train the mock ML model.
 Simulate a real-world delivery request with specific weather conditions.
 Output the optimized route and estimated arrival time.

---

##  Future Improvements

* **Advanced Machine Learning:** Upgrade the predictive model from a **K-Nearest Neighbors Regressor** to a **Random Forest Regressor** to better handle complex, non-linear relationships in larger datasets (e.g., how the combination of heavy rain and evening rush hour affects traffic exponentially rather than linearly).

* **Interactive Visualization:** Build a frontend GUI (using libraries like **matplotlib**, **networkx**, or a web framework) to visually display the city graph and dynamically highlight the route changing as the user toggles different weather or time conditions.
