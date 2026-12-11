# AI Learning Agent

An educational Python project for exploring how AI agents work by building one step by step using the OpenAI Responses API.

The project focuses on understanding agent orchestration, tool calling, conversation state and memory while applying software engineering practices such as dependency injection, automated testing and continuous integration.

## Features

- Interactive command-line conversations
- Conversation state across questions using response IDs
- Iterative agent loop with multiple tool calls
- Bounded tool execution and tool error recovery
- Extensible tool registry using a Python protocol
- Rule-based routing for explicit memory requests
- Calculator and word count tools
- Session memory with store, retrieve and delete operations
- Application logging
- Automated tests, linting, formatting and continuous integration

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Python 3.13 | Application development |
| OpenAI Responses API | Model interaction and function calling |
| python-dotenv | Environment configuration |
| uv | Dependency management and packaging |
| pytest | Automated testing |
| Ruff | Linting and formatting |
| GitHub Actions | Continuous integration |

## Architecture

```mermaid
flowchart TD
    CLI[Command-line interface] --> Agent
    Agent --> Router[ToolRouter]
    Agent --> Client[LLMClient]
    Agent --> Registry[ToolRegistry]
    Client --> API[OpenAI Responses API]
    Registry --> Tools[Registered tools]
    Tools --> Calculator
    Tools --> WordCount[Word Count]
    Tools --> MemoryTools[Memory tools]
    MemoryTools --> Memory[SessionMemory]
```

| Component | Responsibility |
| --- | --- |
| `main.py` | Configures logging, constructs the agent, registers tools and runs the CLI. |
| `Agent` | Orchestrates model responses, tool execution and conversation state. |
| `LLMClient` | Loads configuration and communicates with the OpenAI Responses API. |
| `ToolRouter` | Forces specific memory tools for recognized request prefixes. |
| `ToolRegistry` | Registers tools, resolves them by name and exposes their definitions. |
| `Tool` | Defines the structural interface for tools using a Python `Protocol`. |
| `SessionMemory` | Stores string key-value pairs in local memory. |

Dependencies are injected into the agent, allowing its behavior to be tested without making live API requests.

## Agent Execution Flow

```mermaid
flowchart TD
    A[Receive user question] --> B[Determine initial tool choice]
    B --> C[Request model response]
    C --> D{Tool calls present?}
    D -->|No| E[Save response ID and return answer]
    D -->|Yes| F{Tool execution limit reached?}
    F -->|Yes| G[Raise RuntimeError]
    F -->|No| H[Execute requested tools]
    H --> I[Send tool outputs to model]
    I --> D
```

The agent sends the question, instructions, tool definitions and optional conversation state to the model. The initial request also includes the router's tool choice, when applicable.

If the model requests tools, the agent executes them locally and sends their outputs back to the model using the corresponding call IDs. This process repeats until a final response is received or the execution limit is reached.

`MAX_STEPS` is currently set to five. Each iteration may execute multiple tool calls. After the fifth tool execution round, the agent still accepts a final answer, but raises a `RuntimeError` if the model requests further tools.

Invalid JSON arguments, unknown tools and tool execution exceptions are returned to the model as tool outputs. This gives the model an opportunity to recover within the execution limit; recovery is not guaranteed.

## Project Structure

```text
ai-learning-agent/
├── .github/
│   └── workflows/
│       └── ci.yml
├── src/
│   └── learning_agent/
│       ├── __init__.py
│       ├── agent.py
│       ├── llm.py
│       ├── main.py
│       ├── memory.py
│       ├── tool_registry.py
│       ├── tool_router.py
│       ├── exceptions/
│       │   ├── __init__.py
│       │   └── memory.py
│       └── tools/
│           ├── __init__.py
│           ├── calculator.py
│           ├── forget.py
│           ├── get_memory.py
│           ├── remember.py
│           └── word_count.py
├── tests/
├── .env.example
├── .gitignore
├── README.md
├── pyproject.toml
└── uv.lock
```

## Getting Started

### Requirements

- Python 3.13.x (`>=3.13,<3.14`)
- [uv](https://docs.astral.sh/uv/)
- An OpenAI API key with access to a compatible model

### Installation

```bash
git clone https://github.com/NAdeKeijzer/ai-learning-agent.git
cd ai-learning-agent
uv sync --locked
```

### Configuration

Create a `.env` file in the project root based on `.env.example`:

```dotenv
OPENAI_API_KEY=your-api-key
OPENAI_MODEL=your-model
```

Select a model available to your API account that supports the Responses API and function calling. Live API requests may incur usage costs.

Never commit your `.env` file or API key. The `.env` file is ignored by Git.

### Running the Agent

```bash
uv run ai-learning-agent
```

Example interaction (illustrative; logging omitted):

```text
AI learning agent
Type 'exit' to quit.

You: What is 6 times 7?
AI: 6 times 7 is 42.

You: Remember that my favourite colour is blue.
AI: Remembered: your favourite colour is blue.

You: What did I tell you about my favourite colour?
AI: Your favourite colour is blue.

You: exit
Goodbye!
```

## Available Tools

| Tool | Purpose | Example request |
| --- | --- | --- |
| `calculator` | Evaluates arithmetic expressions using Python's abstract syntax tree rather than arbitrary code evaluation. | What is 6 times 7? |
| `word_count` | Counts words in supplied text. | Count the words in this sentence. |
| `remember` | Stores a new key-value pair in session memory. | Remember that my favourite colour is blue. |
| `get_memory` | Retrieves a stored value. | What did I tell you about my favourite colour? |
| `forget` | Removes a stored key-value pair. | Forget my favourite colour. |

The router recognizes requests beginning with `remember `, `forget `, `what did i tell you` or `what have i told you`, ignoring case and surrounding whitespace. It forces the corresponding tool on the initial model request. Other requests leave tool selection to the model.

## Memory and Conversation State

The agent uses two distinct mechanisms:

- **Conversation state:** the agent retains the previous response ID to continue a conversation through the OpenAI Responses API. The `reset_conversation()` method clears this ID.
- **Session memory:** a local `SessionMemory` instance is shared by the three memory tools. Values are stored as strings under unique keys. Duplicate keys are rejected, and deleting an unknown key raises a memory error.

Session memory is not persisted across application restarts. Resetting the conversation ID does not clear session memory. Removing a memory entry does not remove information from earlier conversation messages.

## Adding a New Tool

1. Create a tool module under `src/learning_agent/tools/`.
2. Implement the `Tool` protocol: a `name`, a `definition` property containing the function definition and parameter schema, and an `execute(arguments)` method.
3. Register an instance in `create_agent()` in `main.py`, before constructing the agent.
4. Add unit tests for the tool, including invalid inputs and relevant edge cases.
5. Update agent instructions or routing rules if the tool requires specific selection behavior.
6. Run the tests and code quality checks.

The agent obtains its tool definitions from the registry during initialization, so tools should be registered before the agent is constructed.

## Testing

```bash
uv run pytest -v
```

The test suite covers direct model answers, tool execution, multiple tool calls, conversation reset, execution limits, tool error recovery, API request construction, application setup, session memory, tool routing, registration, arithmetic and word counting.

Automated tests use test doubles for model interactions. A manual CLI smoke test with valid API credentials can additionally verify live model connectivity and tool calling.

## Code Quality

```bash
uv run ruff check .
uv run ruff format --check .
```

To apply formatting:

```bash
uv run ruff format .
```

## Continuous Integration

GitHub Actions runs formatting, linting and automated tests on a clean Linux environment using the project's locked dependencies.

## Development Workflow

Development takes place on short-lived branches rather than directly on `main`.

```text
main → feature branch → development → local checks
     → commit → push → pull request → CI and review → merge
```

## Current Limitations

- Session memory is local and non-persistent.
- Tool routing uses a small set of English request prefixes rather than general intent classification.
- Tool execution is bounded by the step limit; a final answer is not guaranteed.
- Tool errors can be returned to the model, but the CLI does not implement a general exception recovery loop for API or agent failures.
- Conversation reset is available programmatically, but not exposed as a CLI command.
- Live model behavior is nondeterministic and depends on API availability and model capabilities.

## Learning Goals

This project is primarily a learning exercise in building AI agents from foundational components rather than relying on a high-level agent framework.

The main goals are to understand how model responses drive local tool execution, how state and memory differ, how orchestration can be bounded and made testable, and how software engineering practices support reliable agent development.

Future iterations may explore persistent memory, more flexible routing, improved observability and more advanced agent capabilities.
