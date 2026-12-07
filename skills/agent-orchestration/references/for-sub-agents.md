# For Sub-Agents

## Sub-Agent Rules

- **Never push-and-poll** (or push-and-block). An agent that pushes to a remote build to find out whether its change is good, watches, and pushes again is polling, whether that build is shared CI or a branch's pipeline. The agent runs the relevant committed local tests/gates, commits, pushes, and moves on. CI runs everything after the push.
