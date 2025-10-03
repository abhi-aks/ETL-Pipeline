Overview
========

Welcome to Astronomer! This project sample template was generated after running 'astro dev init' using the Astronomer CLI. 

Project Introduction
================

The project collects weather data like temperature, windspeed, winddirection, weathercode and elevation depending upon the provided longitude and latitudes. The whole ETL pipeline could be triggered as per need or it can also be scheduled to run after every particular duration. From The collected data is originally into JSON format, as part of transformation it is converted into dictionary to give it more structured format, as part of loading it is then loaded into postgres sql through means of docker. There is no need to have postgres in local machine. This builds an entire ETL Pipeline. 

Project Contents
================

This  Astro project contains the following files and folders:

- dags: This folder contains the Python files for Airflow DAGs. By default, this directory includes one example DAG:
    - `example_astronauts`: This DAG shows a simple ETL pipeline example that queries the list of astronauts currently in space from the Open Notify API and prints a statement for each astronaut. The DAG uses the TaskFlow API to define tasks in Python, and dynamic task mapping to dynamically print a statement for each astronaut. For more on how this DAG works, see our [Getting started tutorial](https://www.astronomer.io/docs/learn/get-started-with-airflow).
- Dockerfile: This file contains a versioned Astro Runtime Docker image that provides a differentiated Airflow experience. If you want to execute other commands or overrides at runtime, specify them here.
- include: This folder contains any additional files that want to include as part of the project. It is empty by default.
- packages.txt: Install OS-level packages needed for project by adding them to this file. It is empty by default.
- requirements.txt: Install Python packages needed for project by adding them to this file. It is empty by default.
- plugins: Add custom or community plugins for the project to this file. It is empty by default.
- airflow_settings.yaml: Use this local-only file to specify Airflow Connections, Variables, and Pools instead of entering them in the Airflow UI as develop DAGs in this project.

Deploy Project Locally
===========================

Start Airflow on local machine by running 'astro dev start'.

This command will spin up five Docker containers on machine, each for a different Airflow component:

- Postgres: Airflow's Metadata Database
- Scheduler: The Airflow component responsible for monitoring and triggering tasks
- DAG Processor: The Airflow component responsible for parsing DAGs
- API Server: The Airflow component responsible for serving the Airflow UI and API
- Triggerer: The Airflow component responsible for triggering deferred tasks

When all five containers are ready the command will open the browser to the Airflow UI at http://localhost:8080/. You should also be able to access your Postgres Database at 'localhost:5432/postgres' with username 'postgres' and password 'postgres'.

Note: Make sure you do not have these ports allocated to other services, in that case you can either [stop your existing Docker containers or change the port](https://www.astronomer.io/docs/astro/cli/troubleshoot-locally#ports-are-not-available-for-my-local-airflow-webserver).

