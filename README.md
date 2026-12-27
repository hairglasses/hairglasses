# Mitch

Agent infrastructure engineer: harnesses, coordination primitives, isolation, and developer platforms for long-running AI agents.

## Start here

Three larger systems:

- [fleet-control-rpc](https://github.com/hairglasses-oss/fleet-control-rpc) - a typed Go control plane for a fleet of agent hosts: controller RPC service, mesh discovery, relay and a probe suite. The test suite is larger than the code.
- [agent-eval-bench](https://github.com/hairglasses-oss/agent-eval-bench) - scores a change to an agent harness against a fixed task set with exact paired statistics and red controls that fail closed. The shipped agents are scripted, so it measures the harness and not a model.
- [agent-sdk-harness](https://github.com/hairglasses-oss/agent-sdk-harness) - a small planner, workers and reviewer harness on the Claude Agent SDK in TypeScript, with a default-deny tool gate, a budget guard and tests that run offline.

One isolation tool:

- [sandbox-run](https://github.com/hairglasses-oss/sandbox-run) - a rootless Linux sandbox runner for untrusted commands: namespaces, seccomp and fail-closed profiles, with an escape test suite.

Four small primitives:

- [agent-consensus](https://github.com/hairglasses-studio/agent-consensus) - quorum before a consequential action; one proposer proceeds, dissent or a timeout escalates.
- [durable-recovery](https://github.com/hairglasses-studio/durable-recovery) - crash recovery split into a pure planner and a bounded executor, with a hash-chained decision journal and replay.
- [leasequeue](https://github.com/hairglasses-studio/leasequeue) - expiring leases in an append-only ledger, with a persisted monotonic fence that a downstream write can check.
- [hook-runner](https://github.com/hairglasses-studio/hook-runner) - runs the hooks an agent config declares, sync or async with timeouts and a budget gate; a hook can block a tool call.

## Everything else

**Agent coordination:** [agent-consensus](https://github.com/hairglasses-studio/agent-consensus), [leasequeue](https://github.com/hairglasses-studio/leasequeue), [durable-recovery](https://github.com/hairglasses-studio/durable-recovery), [agentloop](https://github.com/hairglasses-studio/agentloop), [fleet-control-rpc](https://github.com/hairglasses-oss/fleet-control-rpc)

**Isolation and safety:** [worktree-isolate](https://github.com/hairglasses-studio/worktree-isolate), [hook-runner](https://github.com/hairglasses-studio/hook-runner), [sandbox-run](https://github.com/hairglasses-oss/sandbox-run)

**Evaluation and reliability:** [agent-eval-bench](https://github.com/hairglasses-oss/agent-eval-bench), [agent-resilience-go](https://github.com/hairglasses-oss/agent-resilience-go), [agent-latency-go](https://github.com/hairglasses-oss/agent-latency-go)

**Platform and developer experience:** [mcp-gateway](https://github.com/hairglasses-studio/mcp-gateway) (archived), [browserctl](https://github.com/hairglasses-studio/browserctl), [provider-shim](https://github.com/hairglasses-studio/provider-shim), [provider-quota](https://github.com/hairglasses-studio/provider-quota)

**Reference servers and infrastructure:** [open-ralphglasses](https://github.com/hairglasses/open-ralphglasses) (archived), [open-mcpkit](https://github.com/hairglasses/open-mcpkit) (superseded), [open-career-mcp](https://github.com/hairglasses/open-career-mcp), [open-workstation-mcp](https://github.com/hairglasses/open-workstation-mcp), [platform-skills](https://github.com/hairglasses-oss/platform-skills), [tofu-modules](https://github.com/hairglasses-oss/tofu-modules)

## How I build

Every check gets a test that fails on bad input first, checks fail closed when they cannot run, and in the code repositories changes after the first commit land through pull requests. Agents do much of the typing, under guards I design.
