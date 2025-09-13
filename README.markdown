# Multi-Model Workflow (Azure AI Foundry)

This repository contains a PromptFlow workflow implemented in Azure AI Foundry.  
It demonstrates how to build a multi-model orchestration pipeline where multiple LLMs process different aspects of financial data (assets, liabilities, stock), and a final summarization model combines the results.

## Overview

The workflow works as follows:

- **Assets LLM (GPT-4.1)** → Extracts insights related to company assets.  
- **Liabilities LLM (GPT-5-mini)** → Extracts liabilities information.  
- **Stock LLM (GPT-5-mini)** → Retrieves stock-related insights.  
- **Summary LLM (GPT-5-mini)** → Aggregates all outputs (assets, liabilities, stock) into a coherent summary report.  

This showcases how different LLM deployments can be combined in a single workflow to handle specialized tasks before producing a final consolidated output.

## Inputs & Outputs

### Inputs
| Name    | Type   | Description              |
|---------|--------|--------------------------|
| company | string | Company name to analyze |


##### Flow
![Azure AI Foundry](assets/input.png)

### Outputs
| Name                       | Type   | Description                        |
|----------------------------|--------|------------------------------------|
| Assets_individual_output   | string | Insights on company assets         |
| Liabilities_individual_output | string | Insights on company liabilities    |
| Stock_individual_output    | string | Stock-related information          |
| Summary                    | string | Aggregated summary combining all sections |


##### Output
![Azure AI Foundry](assets/output.png)

## Project Structure
```
.
├── flow.dag.yaml           # Workflow definition
├── assets_llm.jinja2       # Prompt template for assets
├── liabilities_llm.jinja2  # Prompt template for liabilities
├── stock_llm.jinja2        # Prompt template for stock analysis
├── summary_llm.jinja2      # Prompt template for summarization
├── requirements.txt        # Python dependencies
└── README.md               # Documentation
```

## Components

🔹 **1. assets_llm**  
**Model**: GPT-4.1  
**Task**: Extract information on a company's assets.

🔹 **2. liabilities_llm**  
**Model**: GPT-5-mini  
**Task**: Extract information on liabilities.

🔹 **3. stock_llm**  
**Model**: GPT-5-mini  
**Task**: Provide stock market–related insights about the company.

🔹 **4. summary_llm**  
**Model**: GPT-5-mini  
**Task**: Aggregate results from the three individual models into a consolidated summary.

## Running the Workflow

1. **Clone Repository**  
   ```bash
   git clone https://github.com/<your-org>/<your-repo>.git
   cd <your-repo>
   ```

2. **Install Dependencies**  
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure Connections in Azure AI Foundry**  
   Ensure you have an Azure OpenAI connection configured:  
   - `reserch-agent-resource_aoai` → For GPT-4.1 and GPT-5-mini

4. **Test Flow**  
   ```bash
   pf flow test \
     --flow flow.dag.yaml \
     --inputs company="Microsoft"
   ```

## Example Output:

```json
{
  "Assets_individual_output": "Microsoft has strong cloud and software assets...",
  "Liabilities_individual_output": "Microsoft carries long-term debt obligations...",
  "Stock_individual_output": "Microsoft stock is trading at...",
  "Summary": "Microsoft demonstrates a strong asset base, manageable liabilities, and positive stock momentum..."
}
```

## Workflow Architecture

```mermaid
flowchart LR
    A[Company Input] --> B[Assets LLM - GPT-4.1]
    A --> C[Liabilities LLM - GPT-5-mini]
    A --> D[Stock LLM - GPT-5-mini]
    B --> E[Summary LLM - GPT-5-mini]
    C --> E
    D --> E
    E --> F[Final Summary Output]
```

## References

- [Azure AI Foundry](https://azure.microsoft.com/en-us/products/ai-foundry)  
- [PromptFlow SDK](https://microsoft.github.io/promptflow/)  
- [Azure OpenAI Service](https://azure.microsoft.com/en-us/products/ai-services/openai-service)