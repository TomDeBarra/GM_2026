[README.md](https://github.com/user-attachments/files/35402976/README.md)# Assignment 4 — Unity MCP Setup Instructions

This guide explains how to connect **Claude Desktop** to the Unity project using **Model Context Protocol (MCP)**. Once configured, Claude can call the `move_forward` tool to make the player character walk forward for **5 seconds**.

## 1. Files already included in the repository

The project already contains the required code:

- **`PlayerMovement.cs`** — Controls the player's movement and animations.
- **`MCPController.cs`** — Receives movement commands from the local Python server.
- **`UnityMCP/server.py`** — Runs the MCP server for Claude and the Flask HTTP server used by Unity.

**However you must do the following steps on your own computer as they are impossible to include in the repo.**
** All you have to do is just type a few lines in command prompt and install Ollama **

## 2. Install Python dependencies

Make sure [Python](https://www.python.org/downloads/) is installed. It already is on college PCs. Then open **Command Prompt (CMD)** and run:

```cmd
python -m pip install "mcp>=2,<3" flask ollama
```

This installs the Python MCP SDK and Flask as well as Ollama stuff for Python which are required by `server.py`.
This command probably will not work if you don't have Python already installed.

**How it works:** Claude Desktop → Python MCP server (`server.py`) → Flask HTTP endpoint → Unity `MCPController.cs` → `PlayerMovement.cs`.

## 2. Install Ollama