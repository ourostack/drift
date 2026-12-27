# Drift Remote

The website for [Drift Remote](https://mendelow.me/drift/), an app that turns the phone in your hand into a remote for the iPad on the TV.

- Home: <https://mendelow.me/drift/>
- Privacy: <https://mendelow.me/drift/privacy/>
- Support: <https://mendelow.me/drift/support/>

The pages are plain HTML in `site/`, built on [Ouro UI](https://ui.ouroboros.bot/docs/static-css/). `site/ouro/` holds its files, which Ouro Current updates.

mendelow.me copies `site/` in when it builds, and looks for changes every hour. `docs/` is the old address, which GitHub Pages still serves.
