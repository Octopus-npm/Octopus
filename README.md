 
<div align="center">

<img src="https://raw.githubusercontent.com/Codewithpabitra/Octopus/main/assets/Octopus_logo.gif" width="160" alt="Octopus logo" />

# OCTOPUS

### `YOUR TERMINAL. YOUR COMMANDS. YOUR AI AGENT.`

**Terminal AI Agent — speak naturally, execute instantly.**

No GUI. No workflow builder. Just your terminal and plain English.

<br/>

```text
             ▄████▄
           ▄████████▄
          ███ ▄██▄ ███
            ▀██████▀
          ▌  ▌  ▌  ▌

       THINK. ACT. EXECUTE.
```

<br/>

[![npm](https://img.shields.io/npm/v/octopus-agent?style=for-the-badge&logo=npm&logoColor=white&color=CB3837)](https://www.npmjs.com/package/octopus-agent)
[![npm downloads](https://img.shields.io/npm/dt/octopus-agent?style=for-the-badge&logo=npm&color=blue)](https://www.npmjs.com/package/octopus-agent)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Groq](https://img.shields.io/badge/Powered_by-Groq-F55036?style=for-the-badge)](https://groq.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

[**Website**](https://codewithpabitradev.vercel.app) · [**NPM Package**](https://www.npmjs.com/package/octopus-agent) · [**GitHub**](https://github.com/Codewithpabitra/Octopus)

</div>

---

## 🐙 What is Octopus?

Octopus is a terminal-based autonomous AI agent powered by **Groq**.

Give it a task in plain English. It understands your intention, plans the necessary steps, and executes real actions on your machine.

From running shell commands and managing files to handling Git operations, sending emails, and browsing the web — Octopus brings multiple capabilities into one intelligent terminal agent.

```bash
npx octopus-agent
```

No complicated workflow builder. No unnecessary interfaces. Just tell Octopus what you need.

## 🎬 See Octopus in action

<div align="center">

<img src="https://raw.githubusercontent.com/Codewithpabitra/Octopus/main/assets/demo.png" alt="Octopus terminal demo" width="100%" />

</div>

---

## 🦑 Meet the tentacles

Each tentacle gives Octopus a different capability.

### ⚡ 1. Shell — Execute commands

Run terminal commands using natural language.

```text
"show my running processes"
"what is my IP address?"
"list files in downloads"
```

### 📁 2. File — Manage your files

Read, write, search, and list files across your system.

```text
"read ~/notes.txt"
"write my ideas to ~/ideas.txt"
"search for invoice files in documents"
```

### ✉️ 3. Email — Send emails

Send emails through Gmail. Octopus generates the subject and message body from your instructions.

```text
"email John that the meeting is cancelled"
"send Priya the project update"
```

### 🌐 4. Web — Browse the internet

Scrape pages, capture screenshots, summarize content, and search for news.

```text
"search for the latest AI news"
"summarize https://dev.to/some-article"
"take a screenshot of github.com"
"get the content from https://nodejs.org"
```

### 🐙 5. Git — Your AI-powered Git assistant

Perform Git operations and understand your repository using natural language.

**Local operations**

```text
"show git status"
"commit my changes with a good message"
"show last 5 commits"
"what changed in my files?"
"undo my last commit"
"create a branch called feature/auth"
"what's in my stashes?"
"show stale branches older than 30 days"
```

**Remote operations**

```text
"push my changes"
"pull latest from remote"
"am I ahead or behind remote?"
"how many branches in remote repo?"
"what is the remote origin?"
"fetch latest from remote"
```

**AI-powered operations**

```text
"generate my standup"
"write a PR description"
"is it safe to push?"
"who has committed the most?"
"show repo stats"
```

### ⎇ 6. Supervisor — Multi-step task orchestration

This is where Octopus becomes more than a collection of commands.

The Supervisor automatically identifies tasks that require multiple tentacles, creates an execution plan, and coordinates the steps.

No special syntax required.

```text
"check if it is safe to push, run tests, then push"

"generate my standup and email it to my manager"

"scrape a page, summarize it, and save it to a file"

"run a full security check before I deploy"
```

**How it works:**

1. Understands your request.
2. Breaks it into smaller steps.
3. Identifies the required tentacles.
4. Executes the steps in order.
5. Handles failures and stops cleanly when necessary.

---

## ⚡ Quick start

### Option 1 — Run instantly

No global installation required.

```bash
npx octopus-agent
```

### Option 2 — Install globally

```bash
npm install -g octopus-agent
```

Start Octopus:

```bash
octopus
```

### Option 3 — Run from source

```bash
git clone https://github.com/Codewithpabitra/Octopus.git

cd Octopus

npm install

npm run dev
```

---

## ⚙️ Configuration

Octopus requires a Groq API key.

Get your free API key from:

[console.groq.com](https://console.groq.com)

### Run the setup wizard

```bash
npm run setup
```

Or configure your environment manually.

Create a `.env` file in the project root:

```env
GROQ_API_KEY=gsk_your_key_here
GROQ_MODEL=openai/gpt-oss-120b

GMAIL_USER=you@gmail.com
GMAIL_APP_PASSWORD=xxxx xxxx xxxx xxxx
```

**Environment variables**

| Variable | Description |
|---|---|
| `GROQ_API_KEY` | Your Groq API key |
| `GROQ_MODEL` | Groq model to use |
| `GMAIL_USER` | Gmail account |
| `GMAIL_APP_PASSWORD` | Gmail app password |

For Gmail, generate an App Password from your Google Account security settings.

[Google App Passwords](https://myaccount.google.com/apppasswords)

> Never commit your `.env` file or expose your API keys publicly.

---

## ⌨️ Commands

| Command | Description |
|---|---|
| `help` | Show available tentacles and examples |
| `clear memory` | Clear conversation history |
| `exit` | Exit Octopus |

---

## 🧠 Persistent memory

Octopus remembers your recent conversation context across sessions.

Memory is stored locally on your machine:

```text
~/.octopus/memory.db
```

Octopus uses SQLite for persistent memory.

Your local memory database stays on your machine; requests to the AI model are sent to Groq to generate responses.

---

## 💻 Platform support

| Platform | Support |
|---|---|
| Windows | ✅ Supported |
| macOS | ✅ Supported |
| Linux | ✅ Supported |

---

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 18+ |
| Language | TypeScript |
| AI / LLM | Groq API |
| Email | Nodemailer + Gmail |
| Web | Playwright + Google News RSS |
| Git | simple-git |
| Supervisor | Multi-agent orchestration |
| Memory | SQLite + better-sqlite3 |
| Terminal UI | Chalk + Ora |

---

## 🗺️ Roadmap

- [x] Shell tentacle
- [x] File tentacle
- [x] Email tentacle
- [x] Web tentacle — scraping, screenshots, summarization, and search
- [x] Git tentacle — 15+ operations with AI
- [x] Cross-platform support
- [x] Persistent SQLite memory
- [x] Pixel octopus terminal animation
- [x] Landing page
- [x] Supervisor — multi-step task orchestration
- [ ] WhatsApp tentacle
- [ ] Google Calendar tentacle
- [ ] Session login for web services
- [ ] Community plugin API

---

## 🤝 Contributing

Contributions are welcome!

Want to add a new tentacle?

1. Create a file inside `src/tentacles/yourname.ts`.
2. Export an `execute` function.
3. Add the action type to `src/core/intentParser.ts`.
4. Connect the tentacle in `src/core/router.ts`.
5. Test your implementation and submit a pull request.

Feel free to open issues for bugs, feature requests, or suggestions.

---

## ⭐ Support the project

If Octopus makes your workflow easier, consider giving the repository a star!

It helps the project reach more developers and motivates further development.

<div align="center">

### BUILT TO LIVE IN YOUR TERMINAL.

```text
       ▄████▄
     ▄████████▄
    ███ ▄██▄ ███
      ▀██████▀
     ▌  ▌  ▌  ▌
```

**Built with curiosity by [Codewithpabitra](https://github.com/Codewithpabitra)**

[![GitHub stars](https://img.shields.io/github/stars/Codewithpabitra/Octopus?style=social)](https://github.com/Codewithpabitra/Octopus)

[GitHub](https://github.com/Codewithpabitra/Octopus) · [NPM](https://www.npmjs.com/package/octopus-agent) · [MIT License](LICENSE)

</div>