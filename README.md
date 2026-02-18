# Garden Agent - Subject Matter Expert

This repo contains the Garden Agent, a Claude Code-driven AI agent that helps with garden management. It's an example of how to build a **Subject Matter Expert (SME) agent** using [herdctl](https://github.com/edspencer/herdctl).

The agent runs securely inside a Docker container, connects to Discord for two-way chat, and runs scheduled tasks automatically. For more about herdctl itself, check out [herdctl.dev](https://herdctl.dev).

## What is an SME Agent?

An SME agent is a Claude Code agent that has deep, persistent knowledge about a specific topic - in this case, a garden. It's made up of:

- **Markdown files** that serve as the agent's long-term memory and knowledge base
- **A CLAUDE.md file** that gives Claude its role, context, and instructions
- **A herdctl-agent.yaml** that configures how the agent runs, its schedules, permissions, and integrations

The agent can read and update its own markdown files, so its knowledge grows over time. Think of it as an expert assistant that never forgets what you've told it.

## Repository Structure

```
├── CLAUDE.md                 # Agent's role, context, and instructions
├── garden-layout.md          # Knowledge: property map and descriptions
├── plant-inventory.md        # Knowledge: plants, care schedules, notes
├── irrigation-system.md      # Knowledge: custom irrigation setup
├── seasonal-calendar.md      # Knowledge: monthly tasks and reminders
├── herdctl-agent.yaml        # Agent configuration (schedules, permissions, Discord)
├── herdctl.yaml              # Fleet configuration (how to run the agent)
└── .env.example              # Environment variables template
```

### The Knowledge Base (Markdown Files)

The `.md` files are the agent's memory. You can structure them however you want - the agent reads them to answer questions and can update them as things change. In this example:

- **CLAUDE.md** tells the agent what it is, what property it manages, and how to behave
- The other markdown files contain detailed information the agent references and maintains

You can start with just a CLAUDE.md and add more files as the knowledge base grows. The agent itself can create and organize files for you.

### CLAUDE.md

This is the most important file. It sets the agent's identity and scope. A good CLAUDE.md includes:

- **Mission**: What the agent is responsible for
- **Context**: Key facts it needs to know (location, climate zone, etc.)
- **Documentation map**: Links to other knowledge files
- **Current projects**: What's in progress
- **Behavior guidelines**: How it should interact with you

The agent reads this file at the start of every conversation, so keep it concise and well-organized.

## Agent Configuration

### herdctl-agent.yaml

This file defines how the agent behaves. Here's what each section does:

#### Basic Setup

```yaml
name: garden
description: Helps with my garden
runtime: cli        # Uses Claude Code CLI (works with Claude Max subscription)
docker:
  enabled: true     # Runs in a sandboxed Docker container
```

#### Schedules

Schedules let the agent run tasks automatically. This agent has two:

```yaml
schedules:
  weather:
    type: interval
    interval: 72h
    prompt: |
      Give me a weather report for the next 7 days...

  monthly_preview:
    type: cron
    expression: "0 9 1 * *"  # 9 AM on the 1st of each month
    prompt: |
      Give me a preview of what is in store this coming month...
```

- **Interval schedules** run at a fixed frequency (e.g. every 72 hours)
- **Cron schedules** run at specific times (e.g. first of every month at 9 AM)

Each schedule includes a prompt - this is what the agent is asked to do when the schedule fires. Write prompts that reference the agent's knowledge files so it gives tailored responses rather than generic advice.

See the [schedules guide](https://herdctl.dev/guides/schedules/) for more options.

#### Discord Integration

The agent can send notifications and participate in two-way chat via Discord:

```yaml
# Post-run hooks - notify Discord when scheduled jobs complete
hooks:
  after_run:
    - type: discord
      channel_id: "${DISCORD_CHANNEL_ID}"
      bot_token_env: GARDEN_DISCORD_BOT_TOKEN
      when: 'job.scheduleName'  # only for scheduled jobs

# Two-way chat - mention the bot or DM it to start a conversation
chat:
  discord:
    bot_token_env: GARDEN_DISCORD_BOT_TOKEN
    guilds:
      - id: "${DISCORD_GUILD_ID}"
        channels:
          - id: "${DISCORD_CHANNEL_ID}"
            name: "#garden"
            mode: mention           # responds when @mentioned
            context_messages: 10    # includes last 10 messages for context
    dm:
      enabled: true
      mode: auto                    # responds automatically to DMs
```

The `after_run` hook sends the output of scheduled jobs to Discord. The `chat` section enables two-way conversation - you can @mention the bot in a channel or DM it directly.

See the [Discord quick start guide](https://herdctl.dev/guides/discord-quick-start/) for setup instructions.

#### Permissions

Lock down what the agent can do:

```yaml
allowed_tools:
  - Read
  - Glob
  - Grep
  - Edit
  - Write
  - Bash
  - WebSearch
  - WebFetch
  - Bash(git)
  - Bash(gh)
```

This gives the agent access to file operations, web search (for weather, plant research, etc.), and git for committing its own changes. It cannot do anything outside this list.

See the [permissions guide](https://herdctl.dev/guides/permissions/) for more detail.

### herdctl.yaml (Fleet Configuration)

This file tells herdctl how to run your agent(s). It can manage multiple agents, but here we just have one:

```yaml
version: 1

fleet:
  name: home
  description: all my home agents

agents:
  - path: ./herdctl-agent.yaml
    overrides:
      docker:
        env:
          GITHUB_TOKEN: "${GARDEN_GITHUB_TOKEN}"
```

The `overrides` section injects environment variables into the container. This is where secrets go - they're defined in the fleet config (which the agent can't edit) rather than the agent config (which it can).

## Getting Started with Your Own SME Agent

### 1. Install herdctl

Follow the instructions at [herdctl.dev](https://herdctl.dev) to install herdctl.

### 2. Create your knowledge base

Start with a CLAUDE.md that describes your agent's domain:

```markdown
# My Agent - CLAUDE.md

## Mission
I am your expert on [topic]. My role is to...

## Key Information
- Fact 1
- Fact 2

## Documentation
- [Topic A](topic-a.md)
- [Topic B](topic-b.md)
```

Add additional markdown files as your knowledge base grows.

### 3. Create herdctl-agent.yaml

Copy the one from this repo and adapt it:

- Change `name` and `description`
- Modify or remove the schedules to suit your use case
- Adjust permissions as needed
- Update Discord configuration with your own bot token and channel IDs

### 4. Set up environment variables

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

You'll need:
- A GitHub personal access token (if you want the agent to push its own changes)
- A Discord bot token (if you want Discord integration)
- Your Discord server and channel IDs

### 5. Start the agent

```bash
herdctl start
```

The agent will run in a Docker container, execute its schedules, and respond to Discord messages.

## Adapting This Example

This garden agent is just one example. The same pattern works for any domain where you want a persistent, knowledgeable assistant:

- **Home maintenance**: Track appliances, warranties, maintenance schedules
- **Vehicle management**: Service history, recall tracking, maintenance reminders
- **Pet care**: Vet records, medication schedules, dietary needs
- **Cooking/recipes**: Meal planning, pantry inventory, seasonal recipes
- **Hobby tracking**: Equipment, projects, techniques, supplier info

The key ingredients are always the same: a CLAUDE.md that sets the context, markdown files that hold the knowledge, and a herdctl-agent.yaml that defines how the agent runs.
