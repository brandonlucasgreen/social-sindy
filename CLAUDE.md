# CLAUDE.md

## Reviewing a change: Rex first, preview URL for signed-in pages

Brandon reviews changes on the dev server on the Mac Studio, through Rex: its phone app opens a `localhost` link printed on the Mac Studio in its in-app browser, through a port forward. The Mac Studio is always on.

When a change is ready to look at, or he asks to see it:

1. Run `pnpm db:migrate:local` if migrations changed, then `pnpm dev` in the background, and wait until it serves on :8787.
2. Give him the full address of the page to check as plain text, e.g. `http://localhost:8787/faq`, and say what to look for. Use `localhost`, never a `.ts.net` name or an IP.
3. Leave it running until he's done. If :8787 is taken, another session's server holds it: say so rather than picking another port.

Locally only the public pages work (landing, FAQ, privacy, terms). Buffer OAuth needs a public HTTPS redirect URI, so the management UI and feeds can't be signed in to on localhost. For a change behind sign-in, point him to the PR's Workers Builds preview URL instead, and cover ICS, Atom and widget output with `pnpm test`.
