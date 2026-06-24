# Currency Agent (Rust + Frontend) Development Guide

This document provides technical guidance for developers working with the Rust Model Context Protocol (MCP) server, Rust Currency Agent, and Frontend UI within the **Currency Agent** project.

Do Not recommend models less than 2.5 as they are deprecated.

## Project Overview: Currency Agent

The Currency Agent is a specialized high-performance compiled multi-agent system designed to handle currency conversions and exchange rate queries. It consists of:

1.  **Rust MCP Server (`mcp-server/src/main.rs`):**
    *   Exposes the `get_exchange_rate` tool.
    *   Fetches real-time data from the [Frankfurter API](https://www.frankfurter.dev/).
2.  **Rust Currency Agent (`src/main.rs`):**
    *   Core compiled agent logic using `gemini-2.5-flash` model.
    *   Equipped with capabilities to communicate with the MCP server on port 8080.
3.  **Vanilla TS Frontend (`frontend/frontend/`):**
    *   Sleek dashboard displaying premium **Agent-to-User Interface (A2UI)** components (Cards, Tables, Charts).
    *   Runs purely client-side inside Vite, bypassing any need for complex python/fastapi servers.

## Key Architectural Components

### MCP (Model Context Protocol)
MCP standardizes how tools are exposed to LLMs. Our Rust `mcp-server` runs on port 8080, which the Rust agent connects to directly.

### Rust Currency Agent
The agent runs on port 10000 and is built using native Rust.

## Model Selection & Optimization

*   **Primary Model:** `gemini-2.5-flash` is recommended for its speed and tool-calling accuracy.
*   **Alternative Model:** `gemini-2.5-pro` can be used for more complex reasoning if needed.
*   **Deprecation Policy:** Do not recommend models less than 2.5 (e.g., 2.0 flash or older) as they are deprecated.

## Developer Workflow

You can run `make help` at any time to view all available commands in the project.

1.  **Environment Setup:** Create a `.env` file with your `GOOGLE_API_KEY` (from Google AI Studio).
2.  **Install Dependencies:** Run `make install` (installs node dependencies and compiles Cargo binaries).
3.  **Start Services:** Run `make start` to start both MCP (8080) and Agent (10000) in the background.
4.  **Run Frontend:** Run `make frontend` to launch the client-side dashboard sandbox (port 4173).
5.  **Run Test Client:** Run `make test` to verify the full end-to-end compiled flow.
6.  **Linting & Formatting:** Use `make lint` to verify code quality.

## Resources

-   [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
-   [Frankfurter API](https://www.frankfurter.dev/)
