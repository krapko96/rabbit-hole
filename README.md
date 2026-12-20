# Rabbit Hole

Rabbit Hole was built around two ideas. When you're new to a subject, you don't know what you don't know. And to really learn it, you have to come up with your own answers, put them into your own words, and give yourself a chance to be wrong. Learning in an AI chat window can feel like learning but often amounts to ingestion without recall. 

How it works:
- It asks what you're curious about, researches the field, and puts together a problem for you to work through in Notion or a plain text file. You write down your questions and take a first guess before you see what it picked out for you to read or watch.


## What we believe about learning

- **Curiosity needs a concrete problem.** A sample decision or build problem gives you something to anchor your learning.
- **Generating questions is part of the work.** Write yours before seeing an expert's checklist. The difference between the two can be the most useful thing you discover.
- **Make a guess you could be wrong about.** Give a reason and say how confident you are. Getting it wrong is useful when you can trace the mistake. A lucky guess deserves scrutiny too.
- **Good sources age at different speeds.** A decades-old university lecture may be the clearest route into financial accounting. For an agent harness, last week's engineering post or a practitioner's Substack might explain a failure the textbook hasn't caught up with. Look for evidence in both.
- **Create something in your own words.** Close the source and reconstruct the idea. Write a decision memo, draw a system, explain a trade-off, or predict what an experiment will show. A build can fit on one page.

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
