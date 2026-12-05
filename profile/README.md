# Contexer

**An autonomous agent harness for coding agents that owns "done".**

Contexer sits on top of the coding agents you already use: Claude Code, Codex and OpenCode. It turns a goal into
checks you approve, has your agent build it, runs every check in a real browser, repairs failures in a bounded
loop, and hands you a pull request with the evidence. Every check you approve then replays on later changes, with
no model involved.

```bash
pip install contexer-agent     # or: uv tool install contexer-agent, pipx install contexer-agent
contexer demo                  # no key needed: a todo app with a bug, caught in seconds
```

- **Code, docs and issues:** [contexer-agent/contexer-agent](https://github.com/contexer-agent/contexer-agent)
- **Package:** [contexer-agent on PyPI](https://pypi.org/project/contexer-agent/)
- **Licence:** Apache-2.0

It is early: web apps in Chromium only, and the README lists what is not proven yet. Bug reports and "this did not
work on my project" are the most useful thing you can send.
