# CLAUDE.md

Notes for Claude Code working in this repository. See `docs/testing.md` and
`docs/ci.md` for the full testing and CI setup.

## Running Storybook tests in a Claude Code cloud session

The Claude Code cloud container ships a preinstalled Chromium under
`/opt/pw-browsers`, but its build is usually older than the one the pinned
Playwright expects, so `npm run test:storybook` fails with
`browserType.launch: Executable doesn't exist at /opt/pw-browsers/...`.

Do not run `playwright install`. Instead point `CHROME_PATH` (read by
`frontend/vitest.config.ts`) at the installed Chromium. Don't hard-code a
versioned path such as `chromium-<build>/chrome-linux*/chrome`: the build number
and directory layout change between container images. Use what the container
itself provides:

- `CHROME_PATH` is often already exported, pointing at `/usr/bin/google-chrome`,
  a small wrapper that runs the installed Chromium (adding `--no-sandbox` as
  root). When it is set, `npm run test:storybook` works with no override.
- `PLAYWRIGHT_BROWSERS_PATH` (normally `/opt/pw-browsers`) is always set, and
  `$PLAYWRIGHT_BROWSERS_PATH/chromium` is an unversioned symlink to the current
  build's executable.

This covers both cases:

```sh
cd frontend
CHROME_PATH="${CHROME_PATH:-${PLAYWRIGHT_BROWSERS_PATH:-/opt/pw-browsers}/chromium}" npm run test:storybook
```

Unit tests (`npm test`) and `npm run lint` need no browser.
