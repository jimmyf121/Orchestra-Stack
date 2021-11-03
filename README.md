# Orchestra-Stack

A comprehensive framework designed for orchestrating complex Machine Learning (ML) workflows, serving optimized APIs, managing critical operational data, and applying predictive models in a cohesive system. Orchestra-Stack provides the tooling necessary to seamlessly connect data ingestion, predictive modeling, operational services, and agent interaction layers into a cohesive MLOps platform.

## Features

*   **ML Workflow Orchestration:** Manages the entire lifecycle of machine learning projects, from data parsing and feature definition to model training, prediction, and result recording.
*   **API Serving Layer:** Provides a robust serving architecture for predictive models and operational data through integrated router components.
*   **Predictive Model Application:** Includes mechanisms for defining model baselines (e.g., CNN benchmarks) and calculating relevant metrics automatically via dedicated recorders.
*   **Social & Operator Interaction:** Includes modules for checking social trends, handling authorization, and defining workflow steps, enabling the system to respond to external context.
*   **Data & Metadata Management:** Frameworks for tracking data lineage, managing configuration via Terraform, and cataloging project details.
*   **Custom Service Integrations:** Provides service layer abstractions, allowing for decoupled integration of tasks like order processing, file discovery, motion generation, and LLM integration.

## Architecture Overview

Orchestra-Stack is built upon a modular architecture that separates concerns into dedicated layers:

1.  **Infrastructure Layer:** Defined and managed by Terraform, ensuring reproducible deployment environments orchestrated via Docker.
2.  **Orchestration Core:** Manages the flow of ML and operational tasks, linked by the workflow documentation and operator logic.
3.  **Modeling & Data Layer:** Contains services for training predictive models (`baseline_cnn`), capturing performance data (`metrics_recorder`), managing feature definitions (`preset_definitions.py`), and handling ingested data (`src_vibelens_ingest_parsers_kilo.py`).
4.  **Service & Interface Layer:** Provides modular interfaces for internal and external interaction, including API serving, state management (`memoir_services_layer`), skill registry, and user interaction handlers (Slash Commands, Approval Handling).

## Setup and Installation

This framework relies on containerized deployment and Terraform for infrastructure management.

### Prerequisites

*   Docker
*   Terraform

### Installation Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/jimmyf121/Orchestra-Stack.git
    cd Orchestra-Stack
    ```

2.  **Environment Setup:**
    Ensure the required Python environment is set up (dependencies may need to be specified in a separate requirements file, not provided here).

3.  **Infrastructure Provisioning (using Terraform):**
    Configuration for deployment is managed in `terraform_config.tf`. Provision your infrastructure accordingly:
    ```bash
    # Initialize Terraform
    terraform init

    # Plan the changes
    terraform plan

    # Apply the configuration
    terraform apply
    ```

4.  **Build and Run Containers (Docker):**
    Use the provided `Dockerfile` to build the necessary application services within a consistent environment.
    ```bash
    docker build .
    docker compose up -d
    ```

## Usage

The core usage involves orchestrating a specific workflow defined by the project description, defining skill registries, and interacting with the orchestrated services via the exposed APIs or direct function calls.

Primary workflow execution involves triggering operations that flow through the operators, utilizing metadata, feeding observed metrics back through the recorders, and serving the final predictive results via the router. Specific functionality is defined in modules like the LLM orchestrator (`llm_orchestrator.py`), file discovery (`file_discovery.py`), and service routing (`router.py`).