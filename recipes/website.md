# Recipe: a website

Use this when the goal is a website (a shop window, a portfolio, a club page, a small blog).

**Shape:** plain HTML and CSS in `site/`, no build step and no frameworks unless the goal needs them.
Simple keeps it working. The home page is `site/index.html`.

**How to check:** open every page you changed (or read the HTML carefully if you cannot open it), at a
narrow phone width as well as a wide one. Links work, pictures load, text is readable, nothing overflows.

**Good "Done means" items:** every page in GOAL.md exists with real content (no "lorem ipsum") and works
on a phone; the site is live at its public address (if it is published); it loads quickly.

**First TODO items:** a simple working home page; then one item per page; then publishing (if wanted).

**Publishing (optional, needs GitHub):** the site can go online for free with GitHub Pages.
1. Copy `recipes/website-publish.yml` to `.github/workflows/publish.yml` (exactly as it is). Every push
   to `main` then publishes `site/`. A push to a `claude/...` branch is merged into `main` first, but only
   once the workflow file itself is on `main`: GitHub does not let a workflow add or change workflow files.
   So the workflow file must reach `main` directly (your own push to `main`, or the owner merging your
   branch once on GitHub). After pushing, check the result on GitHub's **Actions** tab if you can, and
   say in PROGRESS.md what it showed.
2. The owner switches it on once: on GitHub, open the project, **Settings**, then **Pages**, and under
   **Source** choose **GitHub Actions**. Until then, the workflow shows the note "Publishing is not
   switched on yet": that is expected, not an error.
3. GitHub Pages is free only for a **public** project: everyone can read the project's files. Say this
   to the owner before they put anything private in it.
4. After the next push the address appears at the top of **Settings → Pages** (it looks like
   `https://<user>.github.io/<project>/`). Write it into HANDOFF.md and GOAL.md.

Without GitHub, the site still works: the owner opens `site/index.html` from the folder in a browser.
