# SEN 337 – Assignment 3: Apache Airflow DAGs

**Name:** MUHAMMAD SULEMAN SHARAF  
**Enrollment Number:** 02-131232-098

---

## Project Overview

This project demonstrates the implementation and execution of three Apache Airflow DAGs (Directed Acyclic Graphs). It covers workflow orchestration, branching, task dependencies, and scheduled idempotent execution.

## Implemented DAGs

| No. | DAG Name | Description |
|---|---|---|
| 1 | `dag1_fan_out_fan_in` | Demonstrates the Fan-Out and Fan-In workflow pattern. |
| 2 | `dag2_branching_pipeline` | Demonstrates conditional branching in an Airflow workflow. |
| 3 | `dag3_scheduled_idempotent` | Demonstrates scheduled and idempotent task execution. |

## DAG Execution Results

The following table shows the execution status of each DAG.

| No. | DAG Name | Execution Status | Result |
|---|---|---|---|
| 1 | `dag1_fan_out_fan_in` | Successful | Passed |
| 2 | `dag2_branching_pipeline` | Successful | Passed |
| 3 | `dag3_scheduled_idempotent` | Successful | Passed |

*Note: Update the execution status and result according to your actual Airflow run history.*

## Screenshots

### 1. Airflow Dashboard
![Airflow Dashboard](screenshots/airflow_dashboard.png)

### 2. DAG 1 – Fan-Out Fan-In
![DAG 1](screenshots/dag1.png)

### 3. DAG 2 – Branching Pipeline
![DAG 2](screenshots/dag2.png)

### 4. DAG 3 – Scheduled Idempotent
![DAG 3](screenshots/dag3.png)

## Technologies Used

- Apache Airflow
- Python
- Ubuntu (WSL2)
- Git and GitHub

## Repository Structure

```text
airflow-project/
│
├── dags/
│   ├── dag1_fan_out_fan_in.py
│   ├── dag2_branching_pipeline.py
│   └── dag3_scheduled_idempotent.py
│
├── screenshots/
│   ├── airflow_dashboard.png
│   ├── dag1.png
│   ├── dag2.png
│   └── dag3.png
│
├── .gitignore
└── README.md
```

## Conclusion

This assignment demonstrates practical experience with Apache Airflow DAG development, task dependencies, branching logic, workflow scheduling, and execution monitoring.
