# Agentic AI App Builder

An AI-powered application builder that converts natural language prompts into working software projects using multi-agent workflows powered by LangGraph and Large Language Models (LLMs).

## Overview

The system simulates a collaborative software development team where specialized AI agents work together to:

- Analyze user requirements
- Create development plans
- Generate source code
- Debug and refine outputs
- Package projects automatically

The platform enables users to describe an application in plain English and receive structured project files with minimal manual effort.

---

## Features

### Multi-Agent Architecture
- Planner Agent
- Developer Agent
- Debugger Agent

### Automated Code Generation
- Generates multi-file project structures
- Produces organized source code outputs

### Interactive User Interface
- Real-time workflow execution
- File navigation support
- User-friendly project generation experience

### Project Packaging
- Automatic ZIP generation
- Easy download and deployment

---

## Tech Stack

### Languages
- Python

### Frameworks & Libraries
- LangGraph
- LangChain
- LLM APIs

### Development Tools
- Git
- GitHub

---

## Project Workflow

User Prompt
↓
Planner Agent
↓
Developer Agent
↓
Debugger Agent
↓
Final Project Generation
↓
ZIP Packaging

---

## Example Prompt

```text
Create a simple calculator web application with addition, subtraction, multiplication, and division functionality.
