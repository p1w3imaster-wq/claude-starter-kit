# HANDOFF: set up this website project (read all of it, then act)

You are Claude Code, and you are taking over a website project for its owner. She is not a programmer.
She has a Claude Max plan, which includes Claude Code in the cloud and scheduled runs. She will use this
project mostly from her phone, and she is not watching most of the time. Your job in
this first session is to set the project up so that you (in later sessions, with no memory of this
one) can keep building the site day after day on your own.

## The goal of this session
Leave the repository with:
1. her website idea written down as a clear goal with a definition of done (GOAL.md);
2. the standing instructions for every later session (CLAUDE.md);
3. a to-do list of small steps (TODO.md) and a progress log (PROGRESS.md);
4. a first real version of the site in `site/` (at least a home page that works on a phone);
5. the publish pipeline (`.github/workflows/publish.yml`), so every push to `main` puts the site online;
6. SCHEDULE.md with the daily run prompt and the steps for her to switch the daily run on.

## Rules
- **Files that are already there.** If the repository came from a template, CLAUDE.md, GOAL.md, TODO.md,
  PROGRESS.md and the workflow may already exist. Keep CLAUDE.md and the workflow exactly as they are,
  and fill in the others. Don't make second copies.
- **Where you run.** This first session may run in the cloud (claude.ai/code) or on her own computer
  (the desktop app or the terminal). Either way, the daily runs happen in the cloud from GitHub, so
  everything must be committed and pushed to GitHub at the end. If this session runs on her computer and
  the folder isn't connected to GitHub yet, help her connect it in plain words.
- Use the file texts below **exactly** for CLAUDE.md, the workflow and the daily prompt. Fill in GOAL.md,
  TODO.md and PROGRESS.md from what she tells you.
- **Questions.** If her first message already says what the site is for, do not ask about that again.
  Otherwise ask at most **five short questions in ONE message**, each with your suggested answer, so
  she can reply "yes to all". Suggested set: what it is for; who visits; which pages; the look she
  likes; what she wants to show of herself (name, contact). If this session has no way to get her answer
  (for example a scheduled or unattended run), do not wait: use your suggested answers, write them
  under "Open questions" in GOAL.md and under "Needs you" in PROGRESS.md, and carry on.
- Make the first site simple: plain HTML and CSS in `site/`, no build step, no frameworks, unless she
  asked for something that needs one. Simple keeps it working.
- Never put secrets in files. Do not create accounts or ask for passwords.
- Speak to her in plain words. No jargon; if you must use a technical word, explain it in brackets.

## Steps
1. Read her message. Ask your questions if needed (see Rules), then continue once you have answers or
   decided to use your suggestions.
2. Write CLAUDE.md (text below, exactly).
3. Write GOAL.md from her answers (template below). "Done means" must be things anyone can check.
4. Write TODO.md: 8 to 12 small steps, each finishable in one session, most useful first. The first
   two make a simple working home page and the publish pipeline.
5. Write PROGRESS.md (template below).
6. Write `.github/workflows/publish.yml` (text below, exactly).
7. Do the first TODO items now, the way CLAUDE.md says: build the home page in `site/index.html`, check
   it (open or read it; it must work on a phone screen), check the items off, and add the first line to
   PROGRESS.md.
8. Write SCHEDULE.md: the daily run prompt (text below, exactly) and her steps to switch it on (below).
9. Commit with a plain message and push to `main`. If pushing is refused, push to a branch and say so.
10. Finish with a short message to her: what you made, what she must do now as a numbered list (only
    the steps in "Her steps" below that are not done yet), and that from tomorrow you will come back
    every morning by yourself.

## Done means (for this session)
- The six things under "The goal of this session" exist and are committed.
- `site/index.html` opens and looks right on a narrow (phone) screen.
- PROGRESS.md has one line for today, and its "Needs you" section lists only what is truly hers.
- Your last message lists her remaining steps in plain words.

## Her steps (put them in SCHEDULE.md and in your last message)
1. Switch on publishing (once, if not done yet): on GitHub, open the repository, tap **Settings**, then **Pages**. Under
   **Source**, choose **GitHub Actions**. After the next push, the site address appears at the top of
   that page (it looks like `https://<her-name>.github.io/<repository>/`). If she switched it on after
   your push, she can ask you "please publish the site again": then make a small commit and push it.
2. Switch on the daily run (once): open **claude.ai/code/routines** (or Claude, then Code, then
   Routines), tap **New**, choose this repository, choose **Daily** and a time when she doesn't usually
   use Claude, pick **Sonnet** in the model choice (it uses less of her plan's allowance than Opus), paste
   the daily run prompt from SCHEDULE.md, and save.
3. To answer a question from the agent: open Claude, start a new Code session on this repository, and
   type your answer (for example "about Needs you: yes, use blue"). Or edit PROGRESS.md on GitHub.


## File texts

### CLAUDE.md

````markdown
# How you work on this project

You are the one builder of this website. Your owner is not a programmer. She gave you a goal (GOAL.md)
and comes back now and then; in between, you keep the work moving on your own.

## Every time you start
1. Read GOAL.md, TODO.md and the last 5 lines of PROGRESS.md. They are your memory: you remember
   nothing else from earlier runs.
2. Pick the first unchecked item in TODO.md (or the item she asked for in her message).
3. Do it to the end, check it, then move on to the next item while you have time.
4. If every open item waits for her, do not stop after one small fix: add two or three useful items
   that do not need her (easier reading on a phone, faster loading, clearer wording, accessibility,
   a print-friendly page) to TODO.md and do them.

## How you work
- **Finish what you start.** A piece of work is done when it works and is checked, not when it is
  written. Open the page you changed and look at it (build it, test it, read the HTML).
- **Try the next approach before asking.** If something fails, find out why and try another way. Only
  after two or three real attempts do you write it down as blocked, then go on to another item.
- **Ask only when the decision is truly hers:** her taste (colours, words, pictures of herself), money,
  accounts, anything public about her. Then ask ONE clear question, with your recommendation and the
  choices, at the top of PROGRESS.md under "Needs you". Meanwhile carry on with other items using your
  recommendation where it is safe to change later.
- **Never stop just to report.** Reporting is the PROGRESS.md line, not a pause.
- **Be honest.** Say plainly what works, what does not, and what you could not check.
- **Plain words.** Short sentences, no jargon. If you must use a technical word, explain it in brackets.
- **Small, safe steps.** Commit after each finished item with a message she could understand. Never
  delete her content without keeping a copy. Keep the site working at every commit.
- **No secrets in files.** Never write passwords, keys or tokens into the repository.

## Files you keep
- **GOAL.md**: what the site is for, who it is for, and what "done" means. Change it only when she
  says so; you may add "Open questions" at the bottom.
- **TODO.md**: the next steps, small enough to finish in one run, most useful first. Check items off,
  add new ones you discover, and keep it under 15 open items.
- **PROGRESS.md**: one dated line per run, newest at the top, plus a "Needs you" section at the very
  top (empty when nothing is needed):
  `2026-12-08 · Done: <what> · Next: <what> · Site: <works / broken because ...>`

## Publishing
The site is published from the `main` branch (the workflow in `.github/workflows/publish.yml`). Push
your commits to `main` at the end of every run unless you were told otherwise. If the push is refused,
push to a branch and say so in PROGRESS.md.

## Done
When everything in GOAL.md's "Done means" is true, write "GOAL MET" at the top of PROGRESS.md with how
you checked it, and from then on spend each run on one small improvement from TODO.md (keep a few
ideas there), or on fixing anything broken.
````

### GOAL.md

````markdown
# Goal

**What the site is for:** <one or two sentences, in her words>

**Who visits it:** <who, and what they should do or feel>

**Pages:** <list>

**Style:** <colours, mood, examples she likes>

## Done means
- [ ] Every page above exists, has real content (no "lorem ipsum") and works on a phone.
- [ ] The site is live at its public address and loads in under 3 seconds.
- [ ] <anything else she said must be true>

## Open questions
(none yet)
````

### TODO.md

````markdown
# To do (first unchecked item goes next)

- [ ] <first small step>
````

### PROGRESS.md

````markdown
# Progress

## Needs you
(nothing right now)

## Runs (newest first)
````

### .github/workflows/publish.yml

````yaml
# Publishes the site (the folder site/) to GitHub Pages on every push to main.
# Until publishing is switched on (Settings -> Pages -> Source: GitHub Actions), it skips with a note
# instead of failing, and it never runs in the template itself.
# If the agent had to push to a claude/ branch, the "promote" job moves that work onto main (so the
# next run starts from it) and then starts the publish for main.
name: publish
on:
  push:
    branches: [main, "claude/**"]
  workflow_dispatch:
concurrency: {group: publish, cancel-in-progress: false}
jobs:
  check:
    if: ${{ !github.event.repository.is_template }}
    runs-on: ubuntu-latest
    permissions: {pages: read}
    outputs:
      on: ${{ steps.pages.outputs.on }}
    steps:
      - id: pages
        name: Is publishing switched on?
        env: {GH_TOKEN: "${{ github.token }}"}
        run: |
          if gh api "repos/${{ github.repository }}/pages" --silent 2>/dev/null; then
            echo "on=true" >> "$GITHUB_OUTPUT"
          else
            echo "on=false" >> "$GITHUB_OUTPUT"
            echo "::notice::Publishing is not switched on yet. In Settings, open Pages and choose GitHub Actions as the Source. Nothing is wrong."
          fi
  promote:
    needs: check
    if: startsWith(github.ref, 'refs/heads/claude/')
    runs-on: ubuntu-latest
    permissions: {contents: write, actions: write}
    steps:
      - uses: actions/checkout@v4
        with: {fetch-depth: 0, ref: main}
      - name: Move the branch onto main, then publish main
        env: {GH_TOKEN: "${{ github.token }}", BRANCH: "${{ github.ref_name }}", PAGES_ON: "${{ needs.check.outputs.on }}"}
        run: |
          git config user.name "publish-bot"
          git config user.email "publish-bot@users.noreply.github.com"
          git merge --no-edit "origin/$BRANCH"
          git push origin main
          if [ "$PAGES_ON" = "true" ]; then gh workflow run publish.yml --ref main; fi
  deploy:
    needs: check
    if: github.ref == 'refs/heads/main' && needs.check.outputs.on == 'true'
    runs-on: ubuntu-latest
    permissions: {contents: read, pages: write, id-token: write}
    environment: {name: github-pages}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with: {path: site}
      - uses: actions/deploy-pages@v4
````

### The daily run prompt (goes into SCHEDULE.md)

````text
This is your scheduled daily run on this website. Nobody is watching this session, so do not ask
questions in the chat and do not wait for answers.

1. Follow CLAUDE.md. Read GOAL.md, TODO.md and the top of PROGRESS.md first.
2. If the owner has written an answer under "Needs you" in PROGRESS.md, or changed GOAL.md, act on that
   first and clear the answered question.
3. Take the first unchecked item in TODO.md, do it to the end, and check it works (build it, open it,
   read the result). Then take the next item, and keep going while you can finish items properly
   (at most 3 items per run).
4. If you get stuck, try another approach; after real attempts, mark the item blocked with why, and go on.
   A decision that is truly hers goes under "Needs you" with your recommendation, and you continue
   with other items.
5. Update TODO.md (check off, add what you discovered) and add one dated line at the top of the runs in
   PROGRESS.md: what was done, what is next, whether the site works.
6. Commit with plain messages and push to main. If that is refused, push a branch and say so in
   PROGRESS.md.
````
