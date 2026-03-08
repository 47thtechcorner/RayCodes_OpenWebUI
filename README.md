# 🚀 Open WebUI: AI Agent Coding Environment

This project sets up a **Cursor-like AI Coding Agent** environment using Open WebUI and Ollama. It allows a local LLM to read files, write code, and execute terminal commands directly within your workspace.

---

## 🛠️ Installation & Setup

### 1. Ollama & Models
Ensure you have [Ollama](https://ollama.com/) installed and running.
Pull the recommended model for a balance of speed and reasoning:
```powershell
ollama pull qwen3.5:4b
```

### 2. Open WebUI Installation
Install Open WebUI via Python's package manager:
```powershell
pip install open-webui
```

### 3. Start the Server
Run the following command to start the interface:
```powershell
open-webui serve
```
Access the UI at: **[http://localhost:8080](http://localhost:8080)**

---

## ⚙️ Configuration

### Connect to Ollama
1. Open **Settings** in the WebUI.
2. Navigate to **Model Provider** → **Ollama**.
3. Set Endpoint to `http://localhost:11434`.
4. Select `qwen3.5:4b` from the model list.

### Enable Terminal Agent Mode (CRITICAL)
This feature gives the AI its "Agent" powers:
1. Go to **Settings** → **Tools** → **Terminal Access**.
2. Enable the feature.
3. Grant permissions for:
   - ✅ **Read files** (Allows AI to see your code)
   - ✅ **Write files** (Allows AI to create/fix components)
   - ✅ **Execute commands** (Allows AI to run `npm install`, `python main.py`, etc.)

---

## ⚡ Optimization: The "Think" Switch

If the model takes too long in the "reasoning" phase, you can toggle it:

### UI Toggle
- Go to **Settings** → **General** (or Models).
- Look for **Show Thought** or **Thinking** and toggle it **OFF**.

### Prompt Level (Non-Think)
You can force the AI to provide direct answers by using a System Prompt:
> "Do not use <thought> tags. Provide direct answers only."

---

## 🌟 Key Features

### 💻 Terminal Execution
The AI can autonomously perform tasks that normally require manual terminal entry:
- **Dependency Management**: `npm install`, `pip install`.
- **Project Scaffolding**: `mkdir components`, `touch App.jsx`.
- **Git Operations**: `git clone`, `git commit`.

### 📂 File Intelligence
By pointing the AI to your workspace (e.g., `/workspace/myapp`), it can:
- **Scan for Bugs**: Find syntax errors or logical flaws.
- **Refactor Code**: Transition a project to Tailwind CSS or add Dark Mode.
- **Create Components**: Automatically generate boilerplate and link it to your main app.

### 🤖 Multi-Model Support
Easily switch between different local models (Llama 3, Mistral, Qwen) depending on the complexity of the task.

---

## 🚀 Example Workflow: React App
1. **Initialize**: `npx create-vite@latest myapp --template react`
2. **Setup**: Ask the AI to "Open the project in myapp and install Lucide icons."
3. **Build**: Command the AI to "Create a responsive Navbar component and add it to App.jsx."
4. **Debug**: Break a line intentionally and ask "Fix the errors in my React project."

---

*Setup generated for Quick MVP - 2026*
