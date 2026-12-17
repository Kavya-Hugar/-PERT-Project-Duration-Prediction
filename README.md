# PERT-Based Project Duration Prediction Using Python

## 📌 Project Overview

This project uses the Program Evaluation and Review Technique (PERT) to estimate project completion time, identify critical activities, and analyze activity slack (float).

Python is used to perform PERT calculations and visualize the project network.

## 🎯 Project Objectives

- Estimate project completion duration using PERT.
- Identify the critical path.
- Calculate activity float.
- Identify critical and non-critical activities.
- Visualize project activities and dependencies.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- NetworkX

## 📋 Project Activities

The project contains 10 activities:

| Activity | Description |
|---|---|
| A | Project Planning |
| B | Data Collection |
| C | Data Source Setup |
| D | Data Cleaning |
| E | Exploratory Data Analysis |
| F | Feature Engineering |
| G | Model Development |
| H | Dashboard Development |
| I | Model Testing |
| J | Deployment |

## 📊 Methodology

PERT uses three time estimates:

- Optimistic Time (O): Minimum expected time.
- Most Likely Time (M): Normal expected time.
- Pessimistic Time (P): Maximum expected time.

### PERT Expected Time Formula

TE = (O + 4M + P) / 6

### Critical Path Method

The critical path is the longest-duration path through the project network.

Activities on the critical path have zero total float.

## 📈 Project Results

- Total Activities: 10
- Project Completion Duration: 22 Days
- Critical Path: A → B → D → E → F → G → I → J

### Critical Activities

A, B, D, E, F, G, I, J

### Non-Critical Activities

- C: 1 day float
- H: 5 days float

## 📂 Project Structure

```text
PERT-Project-Duration-Prediction/
│
├── PERT_Project_Duration_Prediction (1).ipynb
└── README.md
```

## ▶️ How to Run the