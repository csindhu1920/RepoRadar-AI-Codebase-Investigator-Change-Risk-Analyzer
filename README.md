# RepoRadar – AI-Powered Codebase Investigator & Change Risk Analyzer

## Overview

RepoRadar is an AI-powered codebase analysis tool designed to help developers understand unfamiliar Python repositories, search code using natural language, and identify the potential impact of code changes.

It combines **AST-based code analysis, semantic search, hybrid retrieval, Retrieval-Augmented Generation (RAG), and Large Language Models (LLMs)** to provide intelligent codebase exploration and explainable change impact analysis.

RepoRadar also analyzes function-level dependencies, Git co-change history, and semantic relationships to identify potentially affected functions and recommend relevant tests.

## Problem Statement

Understanding a large or unfamiliar codebase can be challenging for developers. Finding relevant functions, tracing dependencies, identifying the impact of modifications, and locating appropriate tests often require significant manual effort.

Traditional keyword-based search tools cannot fully understand the semantic meaning of code or explain how changes may affect other components.

RepoRadar addresses these challenges by combining static code analysis with AI-powered retrieval and multi-source evidence analysis.

## Key Features

### 1. Intelligent Codebase Understanding
- Automatically scans and indexes Python repositories.
- Extracts functions, classes, and imports using Python AST.
- Splits source code into manageable chunks.
- Generates semantic embeddings using Sentence Transformers.
- Supports natural-language code search.
- Combines keyword and semantic search using Reciprocal Rank Fusion (RRF).
- Uses RAG to provide relevant code context to an LLM.
- Generates context-aware responses using Ollama and Llama 3.2.

### 2. Function-Level Change Impact Analysis
- Compares old and new source code using AST.
- Detects added, modified, and removed functions.
- Builds function-level call graphs.
- Identifies direct and transitive callers.
- Uses Breadth-First Search (BFS) to trace potential impact.
- Identifies potentially affected functions and files.

### 3. Multi-Source Change Risk Analysis
RepoRadar combines multiple evidence sources to assess potential change risk:

- **Structural Evidence:** Analyzes function calls and dependency relationships.
- **Semantic Evidence:** Identifies related code using embedding similarity.
- **Historical Evidence:** Uses Git co-change history to identify files that have changed together.

The evidence is combined using a weighted evidence-fusion approach:

- Structural Evidence: 40%
- Semantic Evidence: 35%
- Historical Evidence: 25%

Weights are normalized when some evidence sources are unavailable.

The resulting risk score is a heuristic indicator, not a statistically calibrated probability of failure.

### 4. Uncertainty Analysis
- Evaluates evidence coverage.
- Identifies disagreement between evidence sources.
- Highlights cases where the available evidence is insufficient or conflicting.
- Helps developers identify changes that may require manual review.

### 5. Intelligent Test Recommendations
- Analyzes reverse function dependencies.
- Identifies potentially relevant test files.
- Ranks test candidates using available structural and semantic evidence.
- Helps developers prioritize testing after code modifications.

### 6. Evaluation and Reliability
- Evaluates retrieval performance using Hit Rate@K, Recall@K, and Mean Reciprocal Rank (MRR).
- Includes automated tests using Pytest.
- Performs citation path consistency checks.
- Supports testing of individual modules and the integrated analysis pipeline.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Code Analysis | Python AST |
| Embeddings | Sentence Transformers |
| Semantic Search | Cosine Similarity |
| Hybrid Retrieval | Keyword Search, Semantic Search, RRF |
| Generative AI | Llama 3.2 |
| LLM Runtime | Ollama |
| Architecture | Retrieval-Augmented Generation (RAG) |
| Graph Analysis | Function Call Graph, Reverse Dependency Graph, BFS |
| Version Control Analysis | Git |
| Frontend | Streamlit |
| Testing | Pytest |
| Evaluation | Hit Rate@K, Recall@K, MRR |

## System Architecture

```text
             Python Repository
                     |
                     v
              Repository Scanner
                     |
                     v
               Code Indexer
                     |
                     v
              AST Code Parser
                     |
          +----------+----------+
          |                     |
          v                     v
     Code Metadata        Dependency Graph
          |                     |
          v                     v
     Code Chunking       Function Call Graph
          |
          v
    Embedding Generation
          |
          v
      Hybrid Search
   (Keyword + Semantic)
          |
          v
      RRF Ranking
          |
          v
    Context Retrieval
          |
          v
       RAG Pipeline
          |
          v
      Ollama LLM
          |
          v
   Intelligent Codebase Answers


        Change Risk Analysis
                 |
                 v
       Old/New AST Comparison
                 |
                 v
       Function Change Detection
                 |
                 v
       Function-Level Impact
                 |
       +---------+----------+
       |         |          |
       v         v          v
   Structural Semantic   Git History
    Evidence  Evidence    Evidence
       |         |          |
       +---------+----------+
                 |
                 v
          Evidence Fusion
                 |
                 v
        Uncertainty Analysis
                 |
                 v
       Risk Assessment Report
                 |
                 v
       Test Recommendations
```

## Project Structure

```text
RepoRadar/
│
├── scanner.py
├── indexer.py
├── parser.py
├── dependencies.py
├── search.py
├── chunker.py
├── embeddings.py
├── semantic_search.py
├── hybrid_search.py
├── rag.py
├── llm.py
├── impact.py
├── test_recommender.py
├── evaluation.py
├── reliability.py
│
├── change_analyzer.py
├── structural_evidence.py
├── function_impact.py
├── semantic_evidence.py
├── git_history.py
├── test_evidence.py
├── evidence_fusion.py
├── uncertainty.py
├── change_risk.py
│
├── streamlit_app.py
├── tests/
├── data/
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Setup

### Prerequisites

- Python 3.10 or later
- Git
- Ollama
- Llama 3.2 model

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd RepoRadar
```

Replace `<YOUR_GITHUB_REPOSITORY_URL>` with your actual GitHub repository URL.

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it:

**Windows:**
```bash
.venv\Scripts\activate
```

**Linux/macOS:**
```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Install and Configure Ollama

Download and install Ollama from:

https://ollama.com/

Pull the Llama 3.2 model:

```bash
ollama pull llama3.2
```

Ensure Ollama is running before using the LLM-powered features.

### 5. Run the Application

```bash
streamlit run streamlit_app.py
```

The Streamlit application will open in your browser.

## Running Tests

Execute the automated test suite using:

```bash
python -m pytest -q
```

## Evaluation Metrics

RepoRadar evaluates code retrieval performance using:

- **Hit Rate@K:** Measures whether at least one relevant code result appears in the top K retrieved results.
- **Recall@K:** Measures how many relevant code results are retrieved within the top K results.
- **Mean Reciprocal Rank (MRR):** Measures how highly the first relevant result is ranked.

These metrics help evaluate the effectiveness of the retrieval pipeline.

## Limitations

- Currently focuses primarily on Python repositories.
- Static AST analysis may not resolve all dynamic Python behavior.
- Relative imports, inheritance, and complex dynamic calls may not be fully resolved.
- Git historical evidence depends on the availability of sufficient commit history.
- Risk scores are heuristic and should not be interpreted as probabilities of software failure.
- Uncertainty analysis is heuristic and is not statistically calibrated.
- Test recommendations identify potentially relevant tests but do not guarantee complete test coverage.

## Future Enhancements

- Fine-tune embedding models for developer-oriented code retrieval.
- Extend support to multiple programming languages.
- Improve dynamic dependency and call resolution.
- Incorporate real-world software defect and failure datasets.
- Develop statistically calibrated change-risk prediction models.
- Improve test recommendation accuracy.
- Introduce advanced code graph visualization.
- Evaluate against established code analysis and change-impact baselines.

## Learning Outcomes

Through this project, I explored and implemented:

- Static code analysis using Python AST.
- Semantic embeddings and vector-based retrieval.
- Hybrid search and Reciprocal Rank Fusion.
- Retrieval-Augmented Generation (RAG).
- Integration of locally hosted Large Language Models.
- Function-level call graph construction.
- Graph traversal using Breadth-First Search.
- Git-based historical analysis.
- Multi-source evidence fusion.
- Uncertainty-aware risk assessment.
- Automated testing and retrieval evaluation.

## Author

**Sindhu C**

Developed as an AI/ML project focused on intelligent codebase understanding, repository analysis, and software change-risk assessment.
