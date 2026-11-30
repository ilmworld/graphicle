# 🧠 graphicle - Give Your Coding Agents Memory

[![Download graphicle](https://img.shields.io/badge/⬇_Download_graphicle-6A0DAD?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ilmworld/graphicle/releases)

**graphicle** is one small program that makes your AI coding assistant genuinely useful on a real project. It builds a map of your code and a memory of what has been learned, then hands both to your assistant. The assistant stops guessing, stops forgetting, and stops re-reading the same files over and over.

It works with Claude Code, Codex, Cursor, and any tool that speaks the Model Context Protocol (MCP). Everything runs on your own computer. Nothing is uploaded anywhere.

---

## ✨ What Is graphicle?

Imagine hiring a very fast new helper who has never seen your project. On day one, they open every folder, skim every file, and still miss the connections between things. That is what your AI assistant does right now, every single time you start a conversation.

graphicle changes that. It reads your project once, understands how the pieces fit together, and stores that understanding in a form your assistant can look up in an instant. It is like giving your helper a detailed floor plan of the building plus a notebook of everything they have already figured out.

The whole thing is a single Rust program. That means it is fast, small, and does not need a complicated setup with databases, servers, or cloud accounts.

---

## 🚀 Download and Run graphicle

Everything you need lives on the releases page:

**➡️ [Visit this link to download the application](https://github.com/ilmworld/graphicle/releases)**

Visit this link to download the application. The page shows the available downloads; choose the one for Windows. Once the download finishes, run the application.

That is the whole installation process. There is no account to create, no subscription, and no installer wizard with ten screens.

---

## 🧭 Your First Five Minutes

You do not need to understand code to get graphicle working. Follow these steps in order and take your time.

**Step 1 — Download.** Visit the releases page linked above and download the application for Windows.

**Step 2 — Run it.** Open the downloaded application. A window will appear with a short setup guide. The first time it runs, it will ask which folder contains the project you want to work on. Pick the folder and confirm.

**Step 3 — Wait for the scan.** graphicle will read through your project and build its map. A progress bar shows how far along it is. Small projects take seconds; very large ones may take a minute or two. You only need to do this once per project — after that, graphicle keeps the map up to date automatically as files change.

**Step 4 — Connect your assistant.** The setup window shows a short block of text to copy. Paste it into your AI assistant's settings where it asks for MCP servers. The assistant will confirm the connection. If you use Claude Code, Codex, or Cursor, graphicle can often detect them and offer to connect automatically with a single click.

**Step 5 — Ask a question.** Open your assistant and ask something normal, like "where is the login screen handled?" or "what would break if I changed the payment settings?" You should notice the answers pointing at real files and real names instead of vague guesses.

---

## 🔍 What graphicle Actually Does for You

graphicle performs two jobs that work beautifully together.

**It builds a code graph.** A graph is just a map of connections. Which file uses which other file. Which function calls which other function. Which settings flow into which screen. Your project becomes a web of linked parts rather than a pile of separate documents. When your assistant asks "what touches this?", graphicle can answer precisely instead of searching blindly.

**It keeps a memory.** Every time your assistant learns something — a naming convention, a design decision, a gotcha in the build process — that note is saved. Next week, next month, or in a brand-new conversation, the note is still there. Your assistant stops asking the same questions and stops contradicting its earlier advice.

Together, these two jobs solve the most common frustration with AI coding tools: they are brilliant in the moment and forgetful the next day.

---

## 🧩 Connecting graphicle to Your AI Assistant

graphicle is built to plug into the tools you already use. The setup window handles the details, but here is the general idea in plain language.

- **Claude Code** — graphicle adds itself to Claude Code's list of helper tools. After connecting, Claude Code can look things up in your project map whenever it needs to.
- **Codex** — the same connection, using the standard MCP setting. Copy the block graphicle gives you into the Codex configuration.
- **Cursor** — Cursor has a settings screen for MCP servers. Add graphicle there and it becomes available inside the editor.
- **Any other MCP client** — anything that supports the Model Context Protocol can connect. graphicle follows the standard, so no special adaptation is needed.

You only connect once per tool. After that, it just works in the background.

---

## 🛠️ Everyday Things You Can Do With It

You do not need to learn commands. These are simply the kinds of questions that suddenly get good answers.

- **"Where is this feature handled?"** Ask about any part of your app and get pointed to the exact files involved.
- **"What depends on this?"** Before changing something, find out what else would be affected — without reading the whole project.
- **"Why was it built this way?"** The memory holds past decisions, so the answer survives long after the original conversation is gone.
- **"Find anything related to invoices."** Search by meaning, not just by exact word, so you find things even when the naming is unusual.
- **"Summarise how the sign-up flow works."** Your assistant traces the chain of connections and explains it in order.

Because the map lives on your computer, all of this happens instantly and privately.

---

## 📋 What You Need Before You Start

graphicle is lightweight, but check these basics first.

- **Operating system:** Windows 10 or Windows 11, 64-bit edition.
- **Memory:** 4 GB of RAM or more. 8 GB is comfortable for large projects.
- **Free disk space:** Around 200 MB for the program, plus a small amount extra for each project map.
- **Your project:** A folder on your computer containing the files you want graphicle to understand. It can be large or small.
- **Your AI assistant:** Any one of Claude Code, Codex, Cursor, or another MCP-compatible client, already installed.

If you are unsure whether your computer is 64-bit, that has been the standard on Windows for many years, so any reasonably modern machine will be fine.

---

## 🗂️ Where Your Information Lives

Everything graphicle creates stays inside a hidden folder next to your project. Nothing is sent to a server. There is no account, no login, no telemetry, and no internet connection required after the initial download.

If you ever want a completely clean slate, close the application and delete that folder. The next launch rebuilds the map from scratch. To remove graphicle entirely, delete the application and any project folders it created. There is nothing else left behind.

This local-first design is deliberate. Your code is your business, and the tool that reads it should respect that.

---

## ❓ Common Questions

**Do I need to know how to program?**
No. You need to be able to download a file, run it, and copy a short piece of text into a settings box. That is the extent of it.

**Will it change my files?**
graphicle reads your project and writes only its own map and memory. Your source files are never modified.

**Do I have to run it every day?**
No. Run it once to build the map. It keeps itself current as you work. You can reopen it any time to check status or connect a new assistant.

**Does it work with more than one assistant?**
Yes. You can connect Claude Code, Codex, and Cursor to the same project map. They all read from the same understanding.

**Is my code uploaded anywhere?**
No. Everything happens on your computer.

**How much space does the map take?**
Usually a tiny fraction of the project itself. The map stores connections and summaries, not copies of your files.

---

## 💬 Getting Help

If something does not behave as expected, the fastest route is the issues area of the project page. Describe what you clicked, what you expected, and what happened instead. Screenshots help enormously.

Before opening a new report, skim the existing ones — someone may have hit the same thing and found a fix already.

---

Keywords: agent-memory, ai-agents, claude-code, code-analysis, code-graph, code-intelligence, code-search, codex, coding-agents, context-engineering, cursor, developer-tools, graphrag, knowledge-graph, local-first, mcp, mcp-server, model-context-protocol, rust, tree-sitter