
# System Architecture

This diagram presents a high-level view of the customer identity resolution pipeline and its major technical components.

```mermaid
flowchart TD
    A["Customer Data Sources"] --> B["Databricks Data Processing"]

    B --> C["Data Preparation and Attribute Processing"]

    C --> D["Identity Matching Layer"]

    D --> E["Rule-Based Matching"]
    D --> F["Probabilistic Matching - Splink"]
    D --> G["ML-Based Matching - PyTorch / XGBoost"]
    D --> H["Graph-Based Techniques - GraphFrames"]

    E --> I["Candidate Match Assessment"]
    F --> I
    G --> I
    H --> I

    I --> J["LLM-Assisted Resolution"]
    J --> K["Identity Consolidation"]

    K --> L["Unified Customer 360 Profiles"]

    L --> M["Data Quality and Validation"]

    M --> N["Consolidated Customer Data"]
```

## Architecture Components

| Component | Responsibility |
|---|---|
| Customer Data Sources | Source customer records from multiple systems |
| Databricks Processing | Large-scale data processing |
| Data Preparation | Prepare customer attributes for matching |
| Rule-Based Matching | Apply predefined matching rules |
| Probabilistic Matching | Identify likely record relationships |
| ML-Based Matching | Incorporate machine learning techniques |
| Graph-Based Techniques | Represent and process record relationships |
| LLM-Assisted Resolution | Support resolution of ambiguous matches |
| Identity Consolidation | Consolidate matched records |
| Customer 360 | Generate unified customer profiles |
