# Working on this site

This site is plain pages on [Ouro UI](https://ui.ouroboros.bot/docs/static-css/). Leave `docs/ouro/` as it is: those are Ouro UI's files, and Ouro Current updates them.

- Start a page by copying another. Put each part in `class="ouro-page"`; it gives the column and the side margins.
- Set the look in `docs/brand.css` with Ouro's tokens, and leave padding, widths and font sizes out of it. If a page needs something the classes don't give, add it to Ouro UI, so every site gets it.
- Before you open a pull request, check every page from a copy at `_site/drift`, as the workflow does, and fix what it finds: `mkdir -p _site && cp -R docs _site/drift && curl -fsSL https://ui.ouroboros.bot/check.sh | bash -s -- _site`.
- Before you change the privacy page, read [how we write privacy notices and terms](https://github.com/ourostack/.github/blob/main/agents/privacy-and-terms.md).

## Where it lives

<https://mendelow.me/drift/>, from `docs/`. [mendelow.me](https://github.com/arimendelow/mendelow.me) copies `docs/` in when it builds, and looks here every hour, so a change on main is live within about an hour. Every address inside a page starts with `/drift/`. The App Store and the app link to `/drift/privacy/` and `/drift/support/`, so keep both.

The old addresses, `ourostack.github.io/drift/`, `ouroboros.bot/drift/` and `arimendelow.github.io/drift-remote-privacy/`, forward there. GitHub Pages serves the first from the `forward` branch, and the last from [arimendelow/drift-remote-privacy](https://github.com/arimendelow/drift-remote-privacy). Older versions of the app and its App Store listing link to them, so keep both working.

The app's own source is [ourostack/drift-remote](https://github.com/ourostack/drift-remote). Say on these pages only what the version on the App Store does, without naming it, so nothing needs changing when the next one ships. `/drift/privacy/earlier/` is the policy for 1.0 and 1.1; leave its words as they are.

<!-- ouro-ui:bar -->
**The bar, for people and agents alike** ([design craft](https://ui.ouroboros.bot/docs/design-craft/#the-bar)): would the people who made the Mac and the iPhone ship it? Whenever you scope or design something a person or an agent meets (a screen, a menu, a setting, a command, an action, a tool, a line of output):

1. Start from the jobs people do, in their words. Read a reference product's items, a service's functions or an API's fields as evidence of jobs, never as the list to build.
2. Make the first cut restraint: for each thing, name the job it serves and ask what breaks if it goes; if nothing does, leave it out and say why. Give each job one way in, not one per item or function, and extend the one that exists before adding another.
3. Build what is left well, the basics people use daily among it, for the person and for agents, with a result that says what it did.
4. Write how fresh people or fresh agents doing a real job will prove it, and rerun them after each small change.
5. Before you show a scope or design, follow the [`the-bar` skill](.agents/skills/the-bar/SKILL.md): a fresh agent that didn't write it checks every item against these steps, and you fix what it finds.
6. Never write a page's own layout: start from [Ouro UI's start](https://ui.ouroboros.bot/docs/installing/#start-a-new-app), whose page brings its column, margins and type, and give it your brand through tokens. Before you open a pull request, run [Ouro check](https://ui.ouroboros.bot/docs/guardrails/#the-screen-check) on every page you touched, at a phone's sizes first, and fix what it finds instead of waiving it.

**Asked to create a new app, site or service, separate from this repository's own?** Open [what a new app starts with](https://github.com/ourostack/.github/blob/main/agents/new-app-stack.md) before you answer. In your first reply, name the choices it lists and say which of them, if any, it marks as still open, even if you also have to ask what the app does or where it goes; leave out only the parts you know it won't have. A new app doesn't take this repository's stack by default. Running, changing or splitting up what is already here isn't a new app.
<!-- /ouro-ui:bar -->
