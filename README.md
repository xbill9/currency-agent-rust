# 💵💱💶 Currency Agent (Rust + Frontend)

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

A high-performance sample agent demonstrating Rust + Model Context Protocol (MCP) + Agent-to-User Interface (A2UI) working together.

![Architecture Overview](images/architecture.png)

## Overview

The sample aims at laying out a foundation and showcasing the capabilities of a pure compiled Rust backend and high-performance, responsive client-side Web UI. It is a currency converter agent that can convert between different countries' currencies.

### <img height="20" width="20" src="images/mcp-favicon.ico" alt="MCP Logo" /> Model Context Protocol (MCP)

> MCP is an open protocol that standardizes how applications provide context to LLMs. Think of MCP like a USB-C port for AI applications. Just as USB-C provides a standardized way to connect your devices to various peripherals and accessories, MCP provides a standardized way to connect AI models to different data sources and tools. - [Anthropic](https://modelcontextprotocol.io/introduction)

The MCP server in this example is written in **Rust** and exposes a tool `get_exchange_rate` that can be used to get the exchange rate between two currencies such as USD and EUR. It leverages the [Frankfurter](https://www.frankfurter.dev/) API to get the currency exchange rate. Our agent uses an MCP client to invoke this tool when needed.

### 🦀 Rust Currency Agent

The core agent logic is built with native high-performance Rust using the `gemini-2.5-flash` model. It handles user messages, connects to the local MCP server on port 8080, and runs on port 10000.

### 🎨 Agent-to-User Interface (A2UI)

> Agent-to-User Interface (A2UI) standardizes how agents supply layout, presentation, and interactive widgets back to the user-facing web application. Rather than outputting plain text or markdown tables, A2UI defines structured component JSON structures (like Cards, Tables, Columns, Rows, and Charts) that the web frontend can parse and render as highly polished, interactive UI cards.

Our elegant frontend dashboard parses A2UI formats directly and renders beautiful, responsive, premium Glassmorphic cards, charts, and tables.

## Getting Started

### Prerequisites

- [Rust / Cargo](https://www.rust-lang.org/tools/install)
- Git, for cloning the repository.
- Node.js & npm (for building and serving the frontend).

### Installation

1. Clone the repository:

```bash
git clone https://github.com/jackwotherspoon/currency-agent.git
cd currency-agent
```

2. Configure environment variables (via `.env` file):

Get an API Key from Google AI Studio: https://aistudio.google.com/apikey

Create a `.env` file by running the following (replace `<your_api_key_here>` with your API key):

```sh
echo "GOOGLE_API_KEY=<your_api_key_here>" >> .env \
&& echo "GOOGLE_GENAI_USE_VERTEXAI=FALSE" >> .env
```

Now you are ready for the fun to begin!

## Local Deployment

You can manage all services using the provided `Makefile`. To view all available commands, run:

```bash
make help
```

### Start background services

To start the Rust MCP Server and the Rust Currency Agent in the background:

```bash
make start
```

This will redirect output to `mcp.log` and `agent.log`.

### Check status

To see if the services are running:

```bash
make status
```

### Stop all services

To stop the background processes:

```bash
make stop
```

### Manual/Foreground Execution

If you prefer to run services in separate terminals (foreground):

**Rust MCP Server (Port 8080):**
```bash
make mcp
# or: cargo run --manifest-path mcp-server/Cargo.toml
```

**Rust Currency Agent (Port 10000):**
```bash
make agent
# or: cargo run --bin currency-agent
```

### Frontend Dashboard Application

This frontend renders dynamic, glassmorphic UI components directly from A2UI responses.

- **Install dependencies:**
  ```bash
  make frontend-install
  ```
- **Build and start frontend preview:**
  ```bash
  make frontend
  ```
- **Access UI:** Open `http://localhost:4173` in your web browser.

### Run Tests

You can run the complete Rust end-to-end test flow (compiling, launching services, running queries via test client, and stopping everything cleanly) with:

```bash
make test
```

## 📄 License

This project is licensed under the Apache 2.0 License - see the [LICENSE file](LICENSE) for details.
