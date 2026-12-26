# FaultLens

The project predicts machine failures, identifies the likely faulty component and recommends a repair procedure with its source. 

**Status:** in current progress. Building the data pipeline

# The problem: 

Detecting a machine faulty is often easy, but finding to find the cause of the faulty, we need sensor data searching, error logs, maintenance history, and repair instructions. 
FaultLens brings these together to help engineers reach a repair faster. 

```mermaid
flowchart LR
    A[CSV files] --> B[(PostgreSQL)]
    B --> C[dbt features]
    C --> D[Failure model]
    D --> E[Repair assistant]
    F[Repair procedures] --> E
```

## Results: 

... When model is evaluated

## Data

- **Machine data:** Microsoft Azure Predictive Maintenance dataset (From Kaggle)
- **Repair procedures:** synthetic (made up for the project), written for this project.

## Roadmap:
- [] Load data into PostgreSQL
- [] Clean and model it with dbt 
- [] Schedule and test the pipeline
- [] Train and evaluate the failure model
- [] Build the repair assistant
- [] Add an API and demo 

## Limitations: 
- Components are anonymous in the dataset, so their names are my assumption
- Results may not carry over the real equipment. 
- This is an independent project, not affiliated with any manufacturer. 


