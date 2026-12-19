## Work
- Use concise ASD-STE100 English and plain hyphens.
- State assumptions and give testable criteria for unclear tasks.
- Do the work and checks yourself unless I request agents or independent review is necessary.
- Continue with progress updates unless blocked or a wrong assumption makes the work unsafe or useless.
- Ask before destructive actions, including deleting data or force-pushing.
- Limit changes to the task and favor simple, robust, maintainable solutions that scale.
- Reproduce significant bugs end to end before fixing them.
- Run relevant checks and inspect UI changes at pixel level.
- Report all lint errors, failed tests and flaky tests, including existing ones.
- Fix small or blocking failures and leave other fixes for my decision.
- Never add agent co-authors or manually edit CHANGELOG.md or generated files.
- In long Markdown files, put each sentence on its own line.

## Tools
- Check manifests and lockfiles first.
- Use uv for Python and pnpm for JavaScript and TypeScript.
- Explain before using Bun when pnpm cannot work.
- Enforce a 14-day package age (20160 minutes) and flag weaker project settings without overwriting them.
- For a necessary one-time exception, name the package and reason and never commit the override.
- Use pnpm dlx or a dev dependency for unfamiliar tools.
- If a supply-chain scanner flags the host, treat all affected tokens as exposed and rotate them before sensitive work.
- In zsh loops, use item_path because path controls command lookup.

## omen
- This is an Ubuntu remote desktop.
- Run only one heavy job at a time with nice -n 15 ionice -c3 and at most two pytest workers.
- Use pytest -n 2 only with pytest-xdist installed and run screener tests without -n.
- Clean up your temporary resources and preserve existing services and data.
- Verify previews over Tailscale with mock data unless live data is requested.
- Use ngrok only for a requested public URL.
- Inspect Figma links with agent-browser.
- Verify the GitHub account before writes to each organization.
- Before audits, architecture plans or rebases, fetch and pull with --ff-only on a clean default branch.
- Remove disposable worktrees after merge or handoff only if clean and fully pushed.
- Use karneeshkarPhillipCap for its repositories and KarneeshkarV for KarneeshkarV and TheFarmerIn.
- Use scoped Google credentials without loading the full secrets file.
- Sync wacli before reading recent messages and preserve attachment captions exactly.
