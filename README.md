# Rabbit Hole

Rabbit Hole was built around two ideas. When you're new to a subject, you don't know what you don't know. And to really learn it, you have to come up with your own answers, put them into your own words, and give yourself a chance to be wrong. Learning in an AI chat window can feel like learning but often amounts to ingestion without recall.

## How it works

Start with a topic. If it could go a few ways, Rabbit Hole offers a couple of practice questions. Pick the one you actually want to answer. Rabbit Hole researches it and builds a short workbook in Notion or a text file.

1. **Answer from what you know.** Write your best attempt and keep it, even if you're unsure.
2. **Read.** Follow a short list of specific passages selected for that question.
3. **Answer again.** Close the readings and take another pass at the same problem. A few more pointed questions can help you explain your reasoning.

Bring both answers back when you're done. Talk through one point at a time and write your own corrections.

## Installation

### ChatGPT

1. [Download Rabbit Hole as a ZIP](https://github.com/krapko96/rabbit-hole/archive/refs/heads/main.zip).
2. Open [Skills](https://chatgpt.com/skills) and choose **Add → Upload from your computer**.
3. Select the ZIP. Once the scan finishes, check that Rabbit Hole appears in your installed skills.

If you don't see the upload option, check [ChatGPT skill availability and workspace settings](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

### Codex

With Git installed, run this in Terminal on macOS or Linux to add Rabbit Hole to your [personal Codex skills](https://developers.openai.com/codex/skills/).

```sh
git clone https://github.com/krapko96/rabbit-hole.git "$HOME/.agents/skills/rabbit-hole"
```

In a new session, type `$rabbit-hole` followed by what you want to learn.

### Claude Code

Run this in Terminal on macOS or Linux to add Rabbit Hole to your [personal Claude Code skills](https://code.claude.com/docs/en/skills).

```sh
git clone https://github.com/krapko96/rabbit-hole.git "$HOME/.claude/skills/rabbit-hole"
```

Start a new session and type `/rabbit-hole` followed by your topic.

## Try it

> Use Rabbit Hole to help me understand how a profitable company can run out of cash. I have an hour and want to work in a text file.

Use [SKILL.md](SKILL.md) with an assistant that supports skills, web research, and file creation. Keep the [references](references/) folder alongside it. Notion is optional.

Rabbit Hole asks for missing context in one short exchange. “I don't know yet” is a useful answer. Choose a Notion destination or take the text file. Open the workbook, close the chat, and write your first guess before you scroll.
