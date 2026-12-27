# Mitch

Agent infrastructure engineer: harnesses, coordination primitives, isolation, and developer platforms for long-running AI agents.

## Start here

- [agent-consensus](https://github.com/hairglasses-studio/agent-consensus) - quorum before a consequential action; one proposer proceeds, dissent or a timeout escalates.
- [durable-recovery](https://github.com/hairglasses-studio/durable-recovery) - crash recovery split into a pure planner and a bounded executor, with a hash-chained decision journal and replay.
- [leasequeue](https://github.com/hairglasses-studio/leasequeue) - expiring leases in an append-only ledger, with a persisted monotonic fence that a downstream write can check.
- [worktree-isolate](https://github.com/hairglasses-studio/worktree-isolate) - one git worktree per agent, hashed ports and database names, merge-back with a conflict report and an approval hook.
- [hook-runner](https://github.com/hairglasses-studio/hook-runner) - runs the hooks an agent config declares, sync or async with timeouts and a budget gate; a hook can block a tool call.
- [agentloop](https://github.com/hairglasses-studio/agentloop) - a guarded plan, execute, evaluate, improve state machine with a budget enforcer that forces a cooldown.

## Everything else

**Agent coordination:** [agent-consensus](https://github.com/hairglasses-studio/agent-consensus), [leasequeue](https://github.com/hairglasses-studio/leasequeue), [durable-recovery](https://github.com/hairglasses-studio/durable-recovery), [agentloop](https://github.com/hairglasses-studio/agentloop)

**Isolation and safety:** [worktree-isolate](https://github.com/hairglasses-studio/worktree-isolate), [hook-runner](https://github.com/hairglasses-studio/hook-runner), [sandbox-run](https://github.com/hairglasses-oss/sandbox-run)

**Platform and developer experience:** [mcp-gateway](https://github.com/hairglasses-studio/mcp-gateway) (archived), [browserctl](https://github.com/hairglasses-studio/browserctl), [provider-shim](https://github.com/hairglasses-studio/provider-shim), [provider-quota](https://github.com/hairglasses-studio/provider-quota)

**Reference servers and infrastructure:** [open-ralphglasses](https://github.com/hairglasses/open-ralphglasses) (archived), [open-mcpkit](https://github.com/hairglasses/open-mcpkit) (superseded), [open-career-mcp](https://github.com/hairglasses/open-career-mcp), [open-workstation-mcp](https://github.com/hairglasses/open-workstation-mcp), [platform-skills](https://github.com/hairglasses-oss/platform-skills), [tofu-modules](https://github.com/hairglasses-oss/tofu-modules)

## How I build

Every check gets a test that fails on bad input first, checks fail closed when they cannot run, and changes land only through pull requests. Agents do much of the typing, under guards I design.
