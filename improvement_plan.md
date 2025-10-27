# CV Enhancement Plan for Smart PDF Chat

## Overview
This plan outlines prioritized improvements to elevate the Smart PDF Chat project into a standout CV piece, focusing on advanced AI/ML features, production readiness, and demonstration of diverse technical skills.

## Prioritized Enhancements

### 1. Multi-LLM Support
**Goal**: Allow users to choose from multiple LLMs (e.g., Flan-T5, Mistral-7B, Llama-2, GPT-3.5) via a UI dropdown, with automatic fallback to base model on errors.

**Steps**:
- **Model Configuration**: Create a config dict mapping model names to Hugging Face/OpenAI endpoints, with required API keys for proprietary models.
- **Model Loading Function**: Refactor `load_models()` to accept a `model_choice` parameter; load selected model dynamically with caching.
- **UI Integration**: Add a selectbox in sidebar for model selection; store choice in session state; reload models on change.
- **Fallback Handling**: Wrap generation in try-except; if error (e.g., API limit), log and switch to Flan-T5.
- **API Integration**: For OpenAI, use `openai` library; for Hugging Face, use transformers pipeline.
- **Testing**: Add unit tests for model switching and error handling.
- **Benefits**: Demonstrates API management, error resilience, and model versatility.

### 2. Advanced RAG Techniques
**Goal**: Enhance retrieval with query expansion, re-ranking, hybrid search, and dynamic top-K for better accuracy and context.

**Steps**:
- **Query Expansion**: Integrate a synonym expander (e.g., via WordNet or SentenceTransformers); augment query with related terms before embedding.
- **Hybrid Search**: Combine semantic (vector) and keyword (BM25) retrieval; use libraries like `rank-bm25` for sparse search.
- **Re-ranking**: After initial retrieval, use Cohere Rerank API to score and reorder top chunks by relevance.
- **Dynamic Top-K**: Implement logic to adjust top-K (e.g., 5 for simple queries, 10 for complex) based on query length or entity count.
- **Integration**: Update `RAGSystem.query()` to include these steps; add UI toggles for enabling features.
- **Evaluation**: Compare retrieval accuracy with/without enhancements using metrics.
- **Benefits**: Showcases advanced NLP optimization, improving precision from 95%+ to higher.

### 3. Evaluation Metrics
**Goal**: Compute and visualize BLEU, ROUGE, BERTScore on answers; require ground truth datasets for comparison.

**Steps**:
- **Dataset Preparation**: Create or source a labeled dataset (e.g., PDF excerpts with Q&A pairs); store as JSON/CSV.
- **Metrics Module**: Implement functions using `nltk` (BLEU/ROUGE) and `bert-score`; compute on generated vs. ground truth.
- **Evaluation Function**: In `RAGSystem`, add an `evaluate()` method to run metrics on a test set.
- **UI Tab**: Add a new Streamlit tab for evaluation; display metrics as charts (e.g., bar plots for scores).
- **Batch Testing**: Allow users to upload test questions; generate answers and show scores.
- **Benefits**: Demonstrates data science validation skills, with quantifiable improvements (e.g., ROUGE-1 > 0.8).

### 4. Other RAG Types: Agentic RAG
**Goal**: Implement agentic RAG, where the system uses tools, multi-step reasoning, or iterative refinement for complex queries.

**Steps**:
- **Agent Framework**: Use LangChain or LlamaIndex for agent setup; define tools (e.g., search, calculator, PDF re-reader).
- **Multi-Step Reasoning**: For queries needing synthesis, break into sub-steps (e.g., "Summarize and compare"); use LLM for planning.
- **Tool Integration**: Add tools like "read_specific_page" or "web_search"; chain with retrieval.
- **Fallback to Standard RAG**: Detect simple queries to use basic RAG; complex ones trigger agent.
- **UI Enhancements**: Add query type detection; show reasoning steps in chat.
- **Examples**: For "Compare findings on page 5 and 10", agent retrieves both, synthesizes.
- **Benefits**: Highlights cutting-edge AI (agentic workflows), differentiating from vanilla RAG.

## Timeline and Implementation Notes
- **Multi-LLM Support**: 2-3 weeks (start here as foundation).
- **Advanced RAG Techniques**: 4-5 weeks (parallel with Evaluation).
- **Evaluation Metrics**: 4-5 weeks.
- **Agentic RAG**: 3-4 weeks (last, as it builds on others).
- Ensure modular code for integration; update requirements.txt for new dependencies (e.g., langchain, openai).
- Document each feature in README with demos and performance metrics.
- This plan transforms the project into a professional portfolio example, showcasing end-to-end AI product development skills.
