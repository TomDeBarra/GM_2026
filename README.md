[README.md](https://github.com/user-attachments/files/35402976/README.md)# Assignment 4 — Unity MCP Setup Instructions

This guide explains how to connect **Claude Desktop** to the Unity project using **Model Context Protocol (MCP)**. Once configured, Claude can call the `move_forward` tool to make the player character walk forward for **5 seconds**.

## 1. Files already included in the repository

The project already contains the required code:

- **`PlayerMovement.cs`** — Controls the player's movement and animations.
- **`MCPController.cs`** — Receives movement commands from the local Python server. Constantly sends get requests to flask endpoint /next, if mcp command queued it sets AIPlayermovement = true for 5 seconds
- **`UnityMCP/server.py`** — Runs the server.py Python script that will basically handle flask (receives get/post requests at /next /chat end points)
- **`AIChat.cs`** — If you press enter it sends a POST request, will send 'move forward' to /chat endpoint in flask handled by server.py, server.py forwards it to Ollama which decides whether server.py should tell MCPController.cs that's constantly using get on /next if it should move or not (add move=true to queue named commands or no? Ollama decides basically), also an AI generated text response is returned

**However you must do the following steps on your own computer as they are impossible to include in the repo.**
** All you have to do is just type a few lines in command prompt - install python dependencies, start server.py and install Ollama and start a specific ollama model**

## 2. Install Python dependencies

Make sure [Python](https://www.python.org/downloads/) is installed. It already is on college PCs. Then open **Command Prompt (CMD)** and run:

```cmd
python -m pip install "mcp>=2,<3" flask ollama
```

This installs the Python MCP SDK and Flask as well as Ollama stuff for Python which are required by `server.py`.
This command probably will not work if you don't have Python already installed.

**How it works:** Claude Desktop → Python MCP server (`server.py`) → Flask HTTP endpoint → Unity `MCPController.cs` → `PlayerMovement.cs`.

## 2. Install Ollama
Install Ollama manually (download setup exe, click install manually in grey on download page)
Open a new cmd prompt (if you have one already open, close and reopen it)
Enter the following and leave cmd prompt open
ollama --version (verify that ollama is installed if not try reopening cmd)
ollama pull qwen3:4b-instruct
ollama serve (this should say ollama is already running if not it will start it)
ollama run qwen3:4b-instruct (this will start up the chatbot, essential for the MCP to work)

## 3. Run server.py

Go into your file directory in file explorer where you have server.py in my downloaded repo
Type cmd in the search bar to open up cmd prompt in that directory
Enter "python server.py"

## 4. Run Unity game
If you did the previous steps correctly you will be able to type move forward and the character will move forward as a result of instructions sent to Ollama from Unity