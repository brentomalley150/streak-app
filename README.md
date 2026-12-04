# Beat the Slide — public site

**https://beattheslide.com**

| Path | What it is |
|---|---|
| `/` | Landing page — `index.html` |
| `/app/` | **The live app** — a built copy of `streak-v2` |
| `/story.html` | "How I vibe-coded a reading app for my 10-year-old" |

Everything here is **public**. Nothing founder-facing or internal belongs in
this repo — that lives in `beat-the-slide-hub` (private).

## Updating the app

`/app` is build output, not source. Never edit it by hand, and don't copy a build in yourself.

It's published from streak-v2 by its publish script, which builds exactly a merged `main` commit
whose checks passed, replaces `/app`, writes `app/build.json` naming that commit, and commits here.
The steps, including the phone check and the rules, are in streak-v2's `docs/RELEASE-CHECKLIST.md`.

```bash
cd ~/dev/streak-v2
npm run publish:app -- --check     # the gates; changes nothing
npm run publish:app                # build and commit here (doesn't push)
git -C ~/dev/streak-app push origin main     # this publishes beattheslide.com
npm run publish:app -- --verify    # is the live app that commit?
```

Which streak-v2 commit is live: <https://beattheslide.com/app/build.json>.

Source maps are never built for production: `vite.config.ts` sets
`sourcemap: command === 'serve'`, so dev keeps them and the public bundle has
none. They would otherwise expose the full TypeScript source. (This used to be a
manual `rm` after the build, which left a dangling `sourceMappingURL` pointing at
a 404.) The Firebase web API key in the bundle is public by design — it
identifies the project and authorises nothing. Security comes from the
Realtime Database rules, which live in `streak-v2/firebase.rules.json`.

## Where everything else lives

| What | Repo | URL |
|---|---|---|
| **App source** | `streak-v2` | — |
| **Founders hub** | `beat-the-slide-hub` (private) | https://beat-the-slide-hub.pages.dev (founders sign in with their email) |
| **v1 app** — the live original | `declansummerlearning` (private) | https://beatthesummerslide.com |

## Before you add a page here

Would you be comfortable with a competitor, an investor, or a journalist
reading it? If not, it belongs in the hub repo.
