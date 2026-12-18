## OpenHands (formerly OpenDevin)

Open-source AI software developer agent.

### Setup
```bash
docker pull ghcr.io/all-hands-ai/openhands
docker run -p 3000:3000 ghcr.io/all-hands-ai/openhands
```

### Capabilities
- Browses the web
- Writes and runs code
- Uses terminal commands
- Creates full projects from description

It's like giving an AI its own computer to work on tasks.

## Roo Code — Fork of Cline

Enhanced fork with additional features.

### Differences from Cline
- Multiple modes (Code, Architect, Debug)
- Custom modes with specific instructions
- Better context management
- Community-driven development

### Setup
Install from VS Code marketplace → Search "Roo Code"

## Goose — Block's AI Developer Agent

### Features
- Extensible via toolkits
- Runs terminal commands
- Manages files and projects
- Can browse the web

### Setup
```bash
pip install goose-ai
goose session start
```

Modular design — add toolkits for GitHub, Jira, etc.

## OpenCommit — AI Commit Messages

Generates meaningful commit messages from your staged changes.

### Setup
```bash
npm install -g opencommit
oco config set OCO_API_KEY=<key>
```

### Usage
```bash
git add .
oco  # generates commit message from diff
```

Follows conventional commit format. Saves time on writing descriptive messages.

## V0 — Vercel's AI UI Generator

### What it does
- Generates React + Tailwind components from prompts
- Uses shadcn/ui component library
- Exports clean, usable code

### Best for
- UI prototyping
- Component design
- Landing pages
- Dashboard layouts

Output is clean and production-ready compared to most generators.


<!-- updated examples -->

## Gemini CLI — Google's Terminal AI

### Setup
```bash
npm install -g @anthropic-ai/gemini-cli  # placeholder
gemini
```

### Features
- Free with Google account
- 1M token context window
- Can read and edit local files
- Supports extensions (Google Search, etc.)

Huge context window makes it good for analyzing large codebases.


<!-- updated examples -->

## Cursor — AI-First Code Editor

Fork of VS Code with deep AI integration.

### Standout features
- Tab completion that understands context
- Cmd+K for inline edits
- Chat with codebase awareness
- Multi-file editing in one prompt

### Tips
- Use `.cursorrules` to set project conventions
- Reference files with `@filename` in chat
- Composer mode for multi-file changes
