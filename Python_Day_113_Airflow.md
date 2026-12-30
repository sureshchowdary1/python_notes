# Python Day 113 Notes: Apache Airflow

Airflow **schedules** pipelines. A **DAG** is a set of tasks with an order and no loops. This uses Airflow 3.
```python
from datetime import datetime
from airflow.sdk import dag, task

@dag(schedule="@daily", start_date=datetime(2026, 1, 1), catchup=False)
def sales():
    @task(retries=2)
    def extract():
        return [1, 2, 3]

    @task
    def load(rows):
        print(sum(rows))

    load(extract())

sales()
```
Put it in the `dags` folder; on Windows use Docker or WSL. Pass only small values between tasks.
**Practice:** add a transform task.
