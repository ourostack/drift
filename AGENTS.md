# Working on this site

This site is plain pages on [Ouro UI](https://ui.ouroboros.bot/docs/static-css/). Leave `docs/ouro/` as it is: those are Ouro UI's files, and Ouro Current updates them.

- Start a page by copying another. Put each part in `class="ouro-page"`; it gives the column and the side margins.
- Set the look in `docs/brand.css` with Ouro's tokens, and leave padding, widths and font sizes out of it. If a page needs something the classes don't give, add it to Ouro UI, so every site gets it.
- Before you open a pull request, check every page from a copy at `_site/drift`, as the workflow does, and fix what it finds: `mkdir -p _site && cp -R docs _site/drift && curl -fsSL https://ui.ouroboros.bot/check.sh | bash -s -- _site`.

## Where it lives

GitHub Pages serves `docs/` at <https://ourostack.github.io/drift/>, and `ouroboros.bot/drift/` forwards there, so every address inside a page starts with `/drift/`. Give people the `ouroboros.bot/drift/` address: it can survive a rename. The app's listing and the App Store link to `/drift/privacy/` and `/drift/support/`, so keep both.

The app's own source is in a private repository, `ourostack/drift-remote`. Say on these pages only what the version on the App Store does, or name the version that will.
