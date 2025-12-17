# Async Job Scheduler

## Overview

This project is a simple command-line job scheduler built using Python and the asyncio library.  
It reads job definitions from a YAML file and runs them at fixed time intervals while handling job dependencies.

This project was done to understand the basics of asynchronous programming and how job orchestration tools like Airflow or Dagster work at a very basic level.

---

## Requirements

- Python 3.8 or higher
- PyYAML

---

## Setup Instructions

1. Clone the repository:

```bash
git clone <your-github-repo-url>
cd async-job-scheduler
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

---

## How to Run the Scheduler

Run the following command:

```bash
python scheduler.py
```

The scheduler runs continuously and checks every second for jobs that are ready to run.

To stop the scheduler, press:

```
Ctrl + C
```

---

## jobs.yml File Format

All job configurations are defined in the `jobs.yml` file.

### Basic Structure

```yaml
jobs:
  - name: job_name
    command: "shell command"
    interval: interval_in_seconds
    dependencies:
      - dependency_job_name
```

### Field Explanation

- `name` (required): Unique name of the job
- `command` (required): Shell command to execute
- `interval` (required): Time interval (in seconds) between job executions
- `dependencies` (optional): List of jobs that must complete successfully before this job runs

---

## Sample jobs.yml

```yaml
jobs:
  - name: job_a
    command: "echo Job A running"
    interval: 5

  - name: job_b
    command: "echo Job B running"
    interval: 5
    dependencies:
      - job_a

  - name: job_c
    command: "exit 1"
    interval: 10

  - name: job_d
    command: "echo Job D running"
    interval: 10
    dependencies:
      - job_b
      - job_c
```

---

## Dependency Handling

- A job runs only when its interval time has passed.
- Jobs with dependencies will wait until all dependent jobs run successfully.
- If any dependency fails, the job will not run and will keep waiting.
- Multiple jobs can run at the same time using asyncio.

---

## Logging

All logs are printed to the console in JSON format.

### Sample Log Output

```json
{"timestamp":"2025-01-01T10:00:00","level":"INFO","event":"SCHEDULER_START","message":"Scheduler started"}
```

```json
{"timestamp":"2025-01-01T10:00:05","level":"INFO","event":"JOB_START","job_name":"job_a","message":"Job started"}
```

```json
{"timestamp":"2025-01-01T10:00:05","level":"INFO","event":"JOB_SUCCESS","job_name":"job_a","message":"Job A running"}
```

```json
{"timestamp":"2025-01-01T10:00:10","level":"ERROR","event":"JOB_FAILURE","job_name":"job_c","message":"Job failed"}
```

---

## Notes

- All timestamps are logged in UTC.
- Jobs that return a non-zero exit code are treated as failed jobs.
- This project is meant only for learning and demonstration purposes.
