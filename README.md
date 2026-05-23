# Conversation Intent Classifier

A locally-running AI tool that analyzes workplace conversations and identifies who has the next pending action item.

Paste any conversation between two or more people and the model will read the full context — not just the last message — to determine who needs to act next.

## Features

- Works with any number of speakers (auto-detected from the conversation)
- Understands full conversation context, not just the last message
- Distinguishes between closing remarks ("Thanks!") and explicit overrides ("I'll do it myself")
- Runs 100% locally — no data leaves your machine
- Clean browser-based UI via Gradio

## Output

- **Simple**: who has the next action (e.g. `ACTION PENDING ON MANAGER`)
- **Detailed**: overall intent, reasoning, and confidence level

## Tech Stack

- [Ollama](https://ollama.com) — local LLM runtime
- [Llama 3.1 8B](https://ollama.com/library/llama3.1) — open-source language model
- [Gradio](https://gradio.app) — browser UI
- Python

## Setup

### 1. Install Ollama

Download the Ollama app from [ollama.com](https://ollama.com) and open it.

### 2. Pull the model

```bash
ollama pull llama3.1
```

### 3. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebook

Open `conversation_classifier.ipynb` in VS Code and run all cells top to bottom. A browser tab will open automatically.

## Usage

Paste a conversation in this format:

```
Engineer: Can you review the PR and approve it?
Manager: Sure, I'll take a look today.
Engineer: Thanks!
```

Click **Classify Intent** and get:

```
ACTION PENDING ON: MANAGER

OVERALL INTENT: Engineer is waiting for Manager to review and approve the PR.
REASONING: Manager committed to reviewing the PR. Engineer's "Thanks!" is a
closing remark and does not change the outstanding action.
CONFIDENCE: HIGH
```

## Privacy

All processing happens locally on your machine. Your conversation data is never sent to any external server or API.
