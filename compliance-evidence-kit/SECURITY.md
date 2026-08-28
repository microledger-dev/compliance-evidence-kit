# Security

## Posture

This plugin contains **no executable code**. It ships:

- four `SKILL.md` files,
- three markdown references,
- five markdown examples,
- three manifest and metadata files.

There are no hooks, no shell or Node scripts, no install or postinstall steps, no MCP server
definitions, no network calls, no telemetry, no credential access, and no filesystem writes performed
by the plugin itself. Nothing here executes — the model reads it.

The whole kit can therefore be reviewed by reading it, which is the intended property.

## Reporting

Open a public issue for anything that looks wrong. Because nothing here executes, there is no class of
finding that requires private disclosure. If a `SKILL.md` contains language that could steer a model
toward unsafe or dishonest output, that is the security-relevant defect for this kind of package, and
it should be reported that way.

## For reviewers

The categories worth checking in any markdown-only skill package are:

- instructions that would cause the model to exfiltrate, transmit, or persist user content;
- instructions that override or weaken the host's permission behavior;
- imperative or authority-framed blocks intended to suppress user oversight;
- obfuscated content — base64, Unicode smuggling, zero-width characters;
- claims of capability the package does not implement.

This package is written to be clean on all five. Verify rather than trust.
