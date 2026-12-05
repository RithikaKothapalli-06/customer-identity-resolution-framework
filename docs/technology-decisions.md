
# Technology Decisions

The project incorporated multiple technologies to address different aspects of customer identity resolution.

| Technology | Role |
|---|---|
| Python | Development and integration |
| Databricks | Large-scale data processing environment |
| Apache Spark | Distributed data processing |
| Splink | Probabilistic record linkage |
| PyTorch | Machine learning |
| XGBoost | Machine learning |
| GraphFrames | Graph-based processing |
| LLMs | Ambiguous match resolution |

## Why a Combined Approach?

Customer identity resolution involves different types of matching challenges.

Rule-based approaches are useful for predefined matching conditions, while probabilistic techniques help address variations in customer attributes.

Machine learning and graph-based techniques provide additional approaches to complex matching scenarios.

LLM-assisted resolution was incorporated to address ambiguous matches.

The combination of these approaches formed the technical foundation of the identity resolution pipeline.
