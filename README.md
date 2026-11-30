# demo-mode

A [Claude Code](https://claude.com/claude-code) skill for adding a superadmin **demo mode** to a
web app. Demo mode serves the same UI and API from a separate, made-up, in-memory dataset. You can
show the product or train staff with it, and no real data is exposed.

The skill describes:

- an in-memory "demo world": a second server instance over an in-memory store
- per-request dispatch, decided by a flag on the session
- a stale-tab guard using the `X-Demo-Mode` and `X-Demo-Expect` headers
- fail-closed security rules
- deterministic seeding through the product's own domain logic
- the UI pieces and the tests to write

## Install

Personal (all projects):

```sh
git clone https://github.com/altafino/demo-mode.git
mkdir -p ~/.claude/skills
cp -r demo-mode/skills/demo-mode ~/.claude/skills/
```

Single project: copy `skills/demo-mode` into `<project>/.claude/skills/`.

## Use

In Claude Code, ask for it ("add a demo mode for superadmins") or invoke `/demo-mode`. Claude
reads your codebase, asks for the specifics (demo units, configurations, states), and then
designs, plans and builds the feature with tests.

## License

MIT
