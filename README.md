# Rabbit Hole

Rabbit Hole is a skill that turns something you're curious about into a short, self-guided workbook in Notion or a plain text file.

[Install Rabbit Hole](#installation) · [Make your first workbook](#make-your-first-workbook)

## Why it works this way

When you're new to a subject, you often know enough to be curious and too little to ask a good question. “I want to understand earnings reports” is a perfectly good place to start. You shouldn't have to know which parts of a report matter before you can learn how to read one.

There's another problem with learning in a chat window. You can follow every sentence of a good explanation, close the window, and find you can't explain it yourself.

**Rabbit Hole gives the AI the job of planning the investigation and leaves the explaining to you.** It finds a useful question and points you to specific passages, lectures, demonstrations and original material. Then you can close the chat.

## From a topic to a question

If you bring a broad topic, Rabbit Hole proposes one starting point. For example, if you ask about earnings reports, it might say this.

> **If you had a company's quarterly earnings report in front of you, how would you tell how the business is doing?**
>
> You'll look at sales, profits, cash flow and what management says about the quarter. Is that what you had in mind, or did something specific spark your curiosity?

Maybe what caught your attention was a stock price falling after record profits. Say so and the workbook will follow that thread. If you already have a question, start there.

## Inside the workbook

1. **Write your first answer.** Give your best guess, explain why you think it makes sense and mark where you're unsure. Keep this version. It captures what you thought before you knew how the sources would explain it.
2. **Read and watch.** Go straight to a short selection of passages or video segments. Each has a link, a place to start and an estimate of how long it'll take.
3. **Explain it again.** Close the sources and answer the same question in your own words. A few follow-up questions help you connect the big ideas. Compare the two answers yourself. What can you explain now that you could only guess at before?

The goal is to get the ideas right and explain how they fit together. It's fine to forget a technical term if you can describe what's happening and why.

The workbook stands on its own. If you'd like feedback, share both answers. Rabbit Hole will flag a point worth revisiting, point you back to the relevant source and leave the rewrite to you.

## Installation

Choose the app you already use. You can make your first workbook as a text file without setting up Notion.

- [Claude app](#claude-app) and [ChatGPT](#chatgpt) use a ZIP upload if your account or workspace allows it.
- [Codex](#codex), [Cursor](#cursor) and [Claude Code](#claude-code) can load the skill from a folder on your computer.

### Claude app

Use Claude on the web or the desktop app for these steps. Claude needs the folder inside the ZIP to be named `rabbit-hole`, so you'll rename it first.

1. [Download Rabbit Hole as a ZIP](https://github.com/krapko96/rabbit-hole/archive/refs/heads/main.zip) and extract it.
2. Find the extracted `rabbit-hole-main` folder that directly contains `SKILL.md`. Rename that folder to `rabbit-hole`.
3. Compress the renamed folder itself, not the files inside it. On macOS, right-click it and choose **Compress**. On Windows, right-click it and choose **Send to → Compressed (zipped) folder** or **Compress to ZIP file**.
4. Open [Plugins](https://claude.ai/plugins) in Claude, select **Add → Upload plugin** and choose your new `rabbit-hole.zip`. If your sidebar shows **Customize** instead, go to **Customize → Skills → + → Create skill → Upload a skill**. If you can't find an upload option, check [availability and settings](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
5. Start a new chat, type `/` and select `rabbit-hole`. Add the [first workbook prompt](#make-your-first-workbook) and send it.

### ChatGPT

1. Sign in and open [Skills](https://chatgpt.com/skills). If **Add → Upload from your computer** is missing, check [availability and workspace permissions](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) before downloading.
2. [Download Rabbit Hole as a ZIP](https://github.com/krapko96/rabbit-hole/archive/refs/heads/main.zip). Keep the ZIP intact for upload.
3. In **Skills**, select **Add → Upload from your computer** and choose `rabbit-hole-main.zip` from your Downloads folder.
4. Wait for the scan to finish. If the skill shows **Needs Review**, open it and review the details.
5. Start a new chat, type `@` and select `rabbit-hole`. Add the [first workbook prompt](#make-your-first-workbook) and send it.

### Check Git

1. Open **Terminal** on macOS or Linux, or **PowerShell** on Windows. In Cursor, you can also use **Terminal → New Terminal**.
2. Type `git --version` and press Enter. If you see a version number, you're ready. If the command isn't found, [install Git](https://git-scm.com/downloads), reopen the terminal and try again.
3. Pick your app below. Copy its entire `git clone` line into the terminal and press Enter. This downloads the skill and its supporting files into your personal skills folder. Wait for the terminal prompt to return.

### Codex

[Check Git](#check-git) first if you haven't already.

1. Install Rabbit Hole in your [personal skills folder](https://developers.openai.com/codex/skills/). This also works for local Cursor Agent sessions.

   ```sh
   git clone https://github.com/krapko96/rabbit-hole.git "$HOME/.agents/skills/rabbit-hole"
   ```

2. Start a new Codex session. In the CLI or IDE extension, type `$` and look for `rabbit-hole`.
3. Select `$rabbit-hole` and add the [first workbook prompt](#make-your-first-workbook) in the same message.

### Cursor

1. If you installed Rabbit Hole using the Codex steps above, skip to step 2. [Cursor Agent](https://cursor.com/docs/context/skills) also reads that folder. For a Cursor-only installation, [check Git](#check-git) and run this command.

   ```sh
   git clone https://github.com/krapko96/rabbit-hole.git "$HOME/.cursor/skills/rabbit-hole"
   ```

2. Restart Cursor and open the folder where you want to save your workbook.
3. Open Agent chat, type `/` and select `rabbit-hole`. Add the [first workbook prompt](#make-your-first-workbook) in the same message.

### Claude Code

[Check Git](#check-git) first if you haven't already.

1. Install Rabbit Hole in your [personal Claude Code skills folder](https://code.claude.com/docs/en/skills).

   ```sh
   git clone https://github.com/krapko96/rabbit-hole.git "$HOME/.claude/skills/rabbit-hole"
   ```

2. Start a new Claude Code session in the folder where you want to save your workbook.
3. Type `/rabbit-hole` and add the [first workbook prompt](#make-your-first-workbook) in the same message.

## Make your first workbook

After selecting the skill, try this prompt.

> I want to understand earnings reports. I have 45 minutes. Make me a plain text workbook.

Rabbit Hole should propose a starting question. Tell it whether that matches your curiosity or what you'd like to change.

You also choose where the workbook goes. Rabbit Hole asks before writing unless you've already said. In a coding app, tell it which folder to use. In a chat app, a text file arrives as a download.

Once it creates the workbook, open the downloaded `.txt` file or the path it gives you. Write your first answer before scrolling to the sources.

### Use Notion instead

1. Find Notion in your assistant's apps or connectors and sign in to the workspace where you want to write. For apps that use MCP, follow [Notion's connection guide](https://developers.notion.com/guides/mcp/get-started-with-mcp). The connection needs permission to create pages.
2. Open a Notion page you can edit, choose **Share → Copy link** and paste the link into your request.
3. Select Rabbit Hole in your app and send a prompt like this one, replacing the bracketed text.

   > I want to understand how a robot turns a spoken instruction into movement. I have an hour. Create the workbook under this Notion page [paste link here].

Open the page link Rabbit Hole returns and write directly in the answer spaces. If the assistant can't create the page, Rabbit Hole will ask where you'd like the workbook instead.

## Troubleshooting

- **Git says the destination already exists.** You may already have the skill. Check the folder named in the message for `SKILL.md` and the `references` folder before trying another install.
- **The skill doesn't appear in your coding app.** Restart the app and open a fresh session. Check that the folder is named `rabbit-hole` and contains [SKILL.md](SKILL.md) and [references](references/) directly. If you extracted the ZIP manually, rename `rabbit-hole-main` to `rabbit-hole` and place it in the skills folder shown for your app.
- **The workbook has no verified sources.** Check that your assistant can search the web and open links, then ask it to verify the assigned passages or video segments.
