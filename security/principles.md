# Security

This covers how to limit the access that agents and services hold, how to keep credentials away from agents, and which access can be granted without asking a person.

## security-01

Give agents and services only the access a task needs, only while the task needs it, and have the infrastructure that grants the access enforce those limits. Keep credentials and tokens out of an agent's context wherever possible.

**Example:** An agent that needs to restart a staging service asks the deployment tool to do it. The tool uses its own short-lived credential and returns only the result.

[Sources](references/sources.md#security-01)

## security-02

Grant access automatically when infrastructure policy has already approved the action as low risk, so that ordinary agent work isn't interrupted unnecessarily. Don't automatically grant anything the policy doesn't already authorise.

[Sources](references/sources.md#security-02)
