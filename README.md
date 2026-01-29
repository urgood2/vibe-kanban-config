# VibeKanban + Oh-My-OpenCode Configuration

My personal configuration for [VibeKanban](https://www.vibekanban.com/) with [oh-my-opencode](https://github.com/code-yeongyu/oh-my-opencode) agent switching.

## Overview

This setup enables switching between oh-my-opencode agents (Prometheus, Atlas, Sisyphus) directly from VibeKanban's executor variant dropdown.

### Agent Workflow

| Agent | Purpose | Trigger |
|-------|---------|---------|
| **Sisyphus** | Default executor - writes code, runs tests | `OPENCODE → DEFAULT` |
| **Prometheus** | Planner - creates detailed plans through interviews | `OPENCODE → PLAN` |
| **Atlas** | Orchestrator - executes plans, delegates to specialists | `OPENCODE → EXECUTE` |

**Typical workflow:**
1. Select `OPENCODE → PLAN` (Prometheus) to create a plan
2. Prometheus interviews you and writes plan to `.sisyphus/plans/`
3. Select `OPENCODE → EXECUTE` (Atlas) to execute the plan
4. Atlas reads the plan and orchestrates implementation

## Installation

### Prerequisites

- [VibeKanban](https://www.vibekanban.com/) v0.0.162 (⚠️ v0.0.163+ has a regression)
- [OpenCode](https://opencode.ai/) with [oh-my-opencode](https://github.com/code-yeongyu/oh-my-opencode) plugin
- LLM Proxy or direct API access

### Setup

1. **Copy profiles.json** to VibeKanban config directory:
   ```bash
   # macOS
   cp profiles.json ~/Library/Application\ Support/ai.bloop.vibe-kanban/profiles.json

   # Linux
   cp profiles.json ~/.config/ai.bloop.vibe-kanban/profiles.json
   ```

2. **Copy oh-my-opencode.json** (optional - for agent model customization):
   ```bash
   cp oh-my-opencode.json ~/.config/opencode/oh-my-opencode.json
   ```

3. **Pin VibeKanban version** (important!):
   ```bash
   # Instead of: npx vibe-kanban
   # Use: npx vibe-kanban@0.0.162
   ```

## Configuration Details

### profiles.json

The `profiles.json` defines executor variants for VibeKanban:

```json
{
  "executors": {
    "OPENCODE": {
      "DEFAULT": {
        "OPENCODE": {
          "base_command_override": "/opt/homebrew/bin/opencode"
        }
      },
      "PLAN": {
        "OPENCODE": {
          "base_command_override": "/opt/homebrew/bin/opencode",
          "append_prompt": "@plan"
        }
      },
      "EXECUTE": {
        "OPENCODE": {
          "base_command_override": "/opt/homebrew/bin/opencode",
          "append_prompt": "/start-work"
        }
      }
    }
  }
}
```

**Key insight:** The `append_prompt` key appends the command to your message, triggering oh-my-opencode's agent system.

### oh-my-opencode.json

Configures which models each agent uses. This config uses an LLM proxy setup:

| Agent | Model | Use Case |
|-------|-------|----------|
| sisyphus | Claude Opus 4.5 | Main orchestration |
| prometheus | Claude Opus 4.5 | Planning |
| atlas | Claude Sonnet 4.5 | Execution orchestration |
| oracle | GPT-5.2 (high) | Architecture & debugging |
| code-reviewer | Claude Sonnet 4.5 | Code review |
| explore | Claude Haiku 4.5 | Fast codebase exploration |
| thorough-reviewer | GPT-5.2-Codex (xhigh) | Deep review |

**Note:** Adjust model names if you're not using an LLM proxy (e.g., change `llm-proxy/firmware/claude-opus-4-5` to `anthropic/claude-opus-4-5`).

## Shell Helper (Optional)

Add to your `~/.zshrc` for one-command VibeKanban launch on a remote machine:

```bash
vb() {
  pkill -f "ssh.*-L.*8080.*devbox" 2>/dev/null
  ssh devbox 'pgrep -f vibe-kanban > /dev/null || (cd ~/Projects/MyProject && export PATH="/Users/me/.bun/bin:/Users/me/.opencode/bin:/opt/homebrew/bin:$PATH" && export LLM_PROXY_API_KEY=MY_KEY && PORT=8080 nohup npx vibe-kanban@0.0.162 > /tmp/vk.log 2>&1 &)'
  sleep 3
  ssh -f -N -L 8080:localhost:8080 devbox
  open http://localhost:8080
}
```

## Troubleshooting

### Agent not switching

- **Check VK version:** Must be v0.0.162. Version 0.0.163+ has a regression where `append_prompt` doesn't work.
- **Verify profiles loaded:** Check VK logs for "Loaded user profile overrides from profiles.json"

### Prometheus not creating plans

- Ensure `.sisyphus/` directory exists in your project
- Check that oh-my-opencode plugin is installed: `opencode` should show oh-my-opencode banner

### Models not found

- Adjust model names in `oh-my-opencode.json` to match your provider
- If using direct APIs instead of proxy, use format like `anthropic/claude-opus-4-5`

## Version Compatibility

| VibeKanban | Status |
|------------|--------|
| v0.0.162 | ✅ Works |
| v0.0.163 | ❌ `append_prompt` broken |

## License

MIT - Use freely!
