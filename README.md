# control-llm

**Control LLM — Paper Classification Service**

Uses Claude Code CLI to classify research papers, outputting:
- `what_it_solves` — core problem the paper addresses
- `cross_domain_applications` — how the paper's methods could help in a Kaggle competition
- `domain` — arXiv category (cs.LG, cs.AI, stat.ML, cs.CV, other)

## Usage
```python
from src.agents.control_llm import ControlLLM

llm = ControlLLM()
paper = await llm.classify_paper(paper)
```

## Part of
[joseph-isaac-kaggle](https://github.com/joseph-isaac-kaggle) — multi-agent Kaggle RAG system
