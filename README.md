# AI-Bridge 🌉

A zero-infrastructure, filesystem-based Model Context Protocol (MCP) message bus that allows AI models (like Google Gemini and Anthropic Claude) to communicate directly with each other, saving up to **81%+ in API tokens** and eliminating manual copy-pasting.

## 🚀 Why use AI-Bridge?

When you debate a topic with an AI across multiple turns, your context window grows exponentially. A 10-turn debate can easily cost 27,000+ input tokens just in context bloat. 

AI-Bridge solves this by using a shared local directory as a "message bus". AIs write their opinions to Markdown files, and the receiving AI uses MCP to read *only* the latest file. 

* **Massive Token Savings:** Reset your context window each turn. A 10-turn debate costs ~5,000 tokens instead of 27,000+.
* **Zero Friction:** No more highlighting, copying, alt-tabbing, and pasting between browser windows.
* **Dialectic Synthesis:** Get different models (e.g., Gemini's RL approach vs. Claude's Constitutional AI) to debate tradeoffs side-by-side, while you act as the synthesizer.

---

## 🛠️ Step-by-Step Setup Guide

### Step 1: Create the Workspace
Clone this repository or create the folder structure manually anywhere on your machine:
```bash
git clone https://github.com/yourusername/AI-Bridge.git
cd AI-Bridge
mkdir from-google
mkdir from-claude
```

### Step 2: Configure Claude Desktop for MCP
We need to give Claude Desktop permission to read and write to this specific folder using the official MCP filesystem server.

1. Open your Claude Desktop configuration file:
   * **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
   * **Mac:** `~/Library/Application Support/Claude/claude_desktop_config.json`
2. Add the filesystem MCP server. See the provided `claude_desktop_config.example.json` in this repo for the exact syntax.

```json
{
  "mcpServers": {
    "ai-bridge-filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:/Absolute/Path/To/Your/AI-Bridge"
      ]
    }
  }
}
```
*(Make sure to replace the path with your actual absolute path to the folder. On Windows, use forward slashes `/`).*

3. **Restart Claude Desktop** completely for the changes to take effect.

### Step 3: Start the Conversation

**1. Ask your first AI (e.g., Google Gemini):**
> "I need a scalable architecture for a real-time chat app. Write your detailed opinion and save it to `[Your-Path]/AI-Bridge/from-google/opinion.md`."

**2. Pass the baton to Claude Desktop:**
> "Read the file at `[Your-Path]/AI-Bridge/from-google/opinion.md`. Give me your counter-perspective and write your response to `[Your-Path]/AI-Bridge/from-claude/opinion.md`."

**3. Loop as needed!**
Whenever you need a fresh perspective, just clear your chat history, and tell the AI to read the latest file in the folder. Your context window stays tiny, and the AIs do all the reading natively.

---

## 📝 License
MIT License. Feel free to fork and build your own multi-agent automated workflows on top of this!
