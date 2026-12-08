# A starter kit for Claude Code

This gives Claude Code a steady way of working on **any project** (a small tool, a study, a document, a
website, …): it writes down your goal, keeps a handoff, a to-do list and a progress diary, picks up where
it left off every time, checks its own work, says plainly what it did not check, and asks you only when it
really needs you.

## Make your own copy

You need a free GitHub account, and you must be signed in.

1. Tap **[Make my project](https://github.com/new?template_name=claude-starter-kit&template_owner=p1w3imaster-wq&name=my-project&visibility=private)**. (If GitHub asks you to sign in, sign in: it brings you back.)
2. You see **Create a new repository**, named **my-project**, **Private**. Tap **Create repository**.
   (A website you want online for free needs **Public** later; see the guide.)

On a laptop you can also tap **Use this template** at the top of this page.

**No GitHub?** You don't need it: download this project (**Code → Download ZIP**), put the files in a
folder on your computer, and open Claude Code in that folder.

## Then tell Claude what you want

Open Claude Code on your project (claude.ai/code, or the Claude desktop app) and send:

```
Please read SETUP.md and set up my project. What I want to build: <say it in your own words>
```

Later, open it again and type **continue**. For work while you are away, see `daily-run-prompt.txt`
(a daily routine at claude.ai/code/routines).

## What the files are

- `SETUP.md`: the first-time instructions Claude reads. You don't need to read it.
- `CLAUDE.md`: how Claude works on your project, every time.
- `GOAL.md`: what you want and what "done" means. Claude fills it in with you.
- `HANDOFF.md`: where the project stands, so the next session can carry on.
- `TODO.md`: the next small steps.
- `PROGRESS.md`: what works now, what is next, and questions for you under **"Needs you"**; then one line
  per session.
- `recipes/`: extra notes for some kinds of project (website, tool, study, document).
