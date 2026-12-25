# AI Agent Framework

A Python-based framework for building and executing AI agents through configurable, workflow-driven task pipelines.

## Overview

The **AI Agent Framework** provides a reusable orchestration system for defining and running AI-powered tasks. Instead of implementing every agent separately, workflows can be configured using JSON and executed through a centralized orchestrator.

The framework is designed to support modular task execution, reusable components, and structured workflow management.

## Key Features

- **Workflow-Based Execution:** Define agent workflows using JSON configurations.
- **Centralized Orchestration:** Manage task execution through a reusable orchestrator.
- **Pluggable Executors:** Support different task types, including LLM operations, OCR, and external tools.
- **Retry Handling:** Include retry logic for task execution.
- **State Management:** Maintain workflow execution state.
- **Monitoring:** Track execution metrics and provide observability.
- **Visualization Layer:** Use Flask for a lightweight interface to view workflows or execution information.

## Architecture

```text
User Request
     |
     v
   Ingress
     |
     v
 Orchestrator
     |
     v
   Executors
 (LLM | OCR | Tools)
     |
     v
 State & Memory
     |
     v
   Final Output
```

## Example AI Agents

### 1. Document Analysis Agent
Processes documents through an OCR stage and generates a summary using an LLM.

**Workflow:** OCR → LLM Summary

### 2. Customer Support Agent
Processes incoming customer queries, normalizes the input, and generates an LLM-based response.

**Workflow:** Query Normalization → LLM Response

## Technology Stack

- **Language:** Python
- **Workflow Configuration:** JSON
- **Web Framework:** Flask
- **AI Integration:** Large Language Models (LLMs)
- **Document Processing:** OCR
- **Architecture:** Modular orchestration and pluggable executors

## Project Structure

The framework is organized around workflow orchestration, task executors, state management, and the visualization layer.

*Add the actual repository directory tree here.*

## Getting Started

Clone the repository:

```bash
git clone https://github.com/daminisaikia13342/AI-Agent-Framework.git
cd AI-Agent-Framework
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application using the project's actual entry-point command.

## Future Improvements

- Integration with additional LLM providers.
- Persistent workflow state storage.
- More reusable agent and tool integrations.
- Improved execution monitoring and visualization.
- Support for more complex multi-step workflows.

## Author

**Damini Saikia**

B.Tech Computer Science and Engineering

[GitHub Profile](https://github.com/daminisaikia13342)
