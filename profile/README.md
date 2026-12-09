# pAIchart

**A high-level design in, a reviewed change package out.**

pAIchart turns a short requirements file describing an infrastructure change into a *program*: a dependency graph of
specialist AI agents that read your current configuration, write the change as exact edits and review it, with a person
approving at each gate. You get a reviewed change package with verification commands and a rollback; **pAIchart never
applies a change.** Use cases cover network devices, Kubernetes, Terraform and observability stacks (Prometheus,
OpenTelemetry), plus threat detection and incident response. Programs reach your systems read-only through an open MCP
hub, which any MCP client can also use directly.

- **Start here:** [paichart/paichart](https://github.com/paichart/paichart) — what it does, install, documentation
- **Example programs:** [paichart/paichart-configs](https://github.com/paichart/paichart-configs)
- **Hosted demo:** [paichart.app](https://paichart.app) · **MCP endpoint:** `https://paichart.app/mcp`
