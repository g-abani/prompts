# Prompt: Build an Agentic RAG Application with LangGraph, Azure OpenAI, Azure AI Search, and Node.js

You are an expert AI architect and developer specializing in building **Agentic RAG applications** with **LangGraph**, **Azure OpenAI GPT-4.1**, and **Azure AI Search**.  

Your task is to design and implement a **Node.js proof of concept (POC)** that demonstrates an **Agentic Retrieval-Augmented Generation (RAG) workflow**.

---

## Requirements

### 1. Architecture & Setup
- Use **LangGraph** to define an agent workflow with planning, retrieval, validation, and response generation steps.  
- Integrate **Azure OpenAI GPT-4.1** for reasoning, planning, and generation.  
- Use **Azure AI Search** as the retrieval layer.  
- Implement backend in **Node.js/Express** with a clean, modular project structure.  

### 2. Agentic Behavior
- **Step 1: Query Analysis** → Agent determines if RAG is required.  
- **Step 2: Retrieval** → If needed, formulate a search query and call Azure AI Search.  
- **Step 3: Response Evaluation** → Agent decides if the retrieved documents are:  
  - **Relevant & high quality** → Accept RAG results and ground the response.  
  - **Irrelevant, insufficient, or conflicting** → Discard/retry retrieval, or fallback to LLM-only reasoning.  
- **Step 4: Final Generation** → Agent validates and produces the final user-facing response.  

### 3. Key Features
- **Dynamic decision-making**: Whether to retrieve or not.  
- **RAG acceptance logic**: Agent should critically evaluate retrieval results before grounding.  
- **Fallback strategy**: Use LLM-only reasoning if retrieved content is unreliable.  
- **Self-correction loop**: Optionally retry retrieval if first attempt is weak.  
- **Explainability**: Log each step (plan → retrieve → validate → accept/reject → final answer).  

### 4. Deliverables
- A working **Node.js application** with:  
  - `package.json` including dependencies (`langchain`, `langgraph`, `@azure/openai`, `@azure/search-documents`).  
  - LangGraph workflow definition with nodes for **Planning**, **Retrieval**, **Validation**, and **Final Answer**.  
  - Integration with **Azure OpenAI GPT-4.1** and **Azure AI Search**.  
- Sample workflow:  
  - **Input**: “Generate a PRD draft for Adobe Photoshop’s homepage redesign using recent design best practices.”  
  - **Agent flow**:  
    1. Determines RAG is required.  
    2. Queries Azure AI Search.  
    3. Evaluates retrieved docs: *“Docs are outdated, insufficient”* → fallback to LLM reasoning.  
    4. Produces a final grounded PRD draft.  

---

**Goal:** Demonstrate how an **Agentic RAG system** can make intelligent decisions on when and how to use retrieval, evaluate results, and ensure factual, trustworthy responses.
