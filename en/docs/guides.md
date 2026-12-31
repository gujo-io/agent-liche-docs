# Liche's guide and bots

[Guide home](../README.md) · [한국어](../../docs/guides.md)

> The features on this page are in the Mac version. The Windows version does not have them.

**Liche's guide** sets how Liche speaks and works. If you want someone who does only one job, make a **bot**. The guide and the bots' texts are plain text files (Markdown) on your computer, and you can edit them freely.

## Liche's guide

1. Under **Settings › Connection › Liche's guide**, click **Edit**.
2. Change the text and click **Save**.
3. Click **New chat** in the chat. Your changes apply from the next new chat.

At first, the guide holds a default text about how Liche speaks and what she does in Daily and Work. As long as you have not edited it, this default text follows the UI language. **Restore default** brings that text back and keeps yours in a backup file. Updates never change a text you edited.

To say different things for Daily and Work, write them under the headings `## Daily chat` and `## Work chat`. The Korean headings `## 일상` and `## 업무` work too. Each conversation reads its own part and everything before the first of these headings.

```markdown
# Liche

- Speak English with me.
- Say so when you do not know something.

## Daily chat

- Chat with me casually.

## Work chat

- Always ask before you delete or overwrite a file.
- When you finish, sum up what you did in three lines.
```

If you edited the guide files of the earlier `Agent Liche.app`, the new app has copied that text into Liche's guide. The earlier files (`common.md`, `daily/daily.md`, and `developer/developer.md`) stay, but editing them has no effect in the new app.

## Making a bot

A bot has its own name, personality, rules, memory, and chat. For example, one bot can pick the tasks out of your meeting notes, and another can point out only the bugs in your code.

1. Click **+ New bot** on the left of the work window.
2. Under **What should it do for you?**, describe the job and click **Get a draft**. Your connected agent drafts the name, what it does, its character, and its rules. This counts toward your agent's usage.
3. Edit the draft yourself, or write what to change and click **Write again**.
4. Click **Create**. The bot does not exist before that.

You can get a draft when Claude Code or Codex is connected. With another agent, click **Create a blank bot** and write its character and rules in the bot's settings.

## Bot settings

Open **Bot settings** from the bot's chat.

| Tab | Contents |
| --- | --- |
| **Basic** | Name, what it does, picture, agent, model, and thinking depth. What you leave empty follows Liche's connection |
| **Personality (SOUL)** | The bot's personality and tone |
| **Rules (AGENTS)** | The rules it follows and how it works |
| **Memory (MEMORY)** | What it should always know |
| **Skills** | Skills it can use. Put `<name>/SKILL.md` in the skills folder and it appears in the list |

- In **Connection (optional)**, choose the agent that answers for this bot. With **Same as the default connection** it answers with Liche's connection. If the agent you chose cannot be used, the bot does not answer and says why. No other agent answers in its place. If the name you typed in 0.3.2 is another agent than your main connection, the bot's chat shows a button such as **Answer with Codex**. Click it and that agent answers, or click **Choose another AI** to open the settings. A name Liche does not know is marked **cannot be used**. Choose one from the list and save.
- Changed texts apply from the next **New chat**. A changed agent or model answers from the next message.
- A **Paused** bot takes no messages. Turn it off to go on.
- **Archive bot** hides the bot from the list. Its folder and chat are not deleted. Restore it from **Show archived bots**.
- In a bot's chat you can attach files with the same limits as in Daily and Work, and files the bot made or edited show as cards ([Your first conversation](first-run.md#your-first-conversation)).
- You cannot archive the built-in bot, Liche.

## Where the files are

**Open in Finder** in the bot's settings opens its folder. You can edit the files with another editor.

```text
~/Liche/
├── bots/
│   ├── liche/            Liche. AGENTS.md is Liche's guide
│   │   ├── SOUL.md
│   │   ├── AGENTS.md
│   │   ├── MEMORY.md
│   │   ├── memory/
│   │   └── skills/
│   └── <bot's folder>/   One folder of the same form for each bot
├── daily/                Where the agent works in Daily
└── developer/            Where the agent works in Work
```

## Things to know

- How well an agent follows these texts depends on the agent and the model.
- The texts go to the agent with the first message of a new chat. Do not put passwords or API keys in them.
- The `~/Liche` folder stays when you delete the app. Check it for files you need before you delete it. See [Uninstalling](install-mac.md#7-uninstalling).
