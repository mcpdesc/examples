# MCP Description examples

Examples of [MCP Description](https://mcpdesc.org) (`mcpdesc`), a
machine-readable format for describing Model Context Protocol servers.

This repository collects examples that can be shared across the specification,
mcpdesc.org, the core and validator libraries, the editor, and the mcpcontract
CLI. It includes examples from the mcptoolkit-editor for MCP Description 0.7,
0.8, and the latest 0.9 draft.

## Versions

Examples are organized by MCP Description format version, independently of
MCP protocol versions and repository releases:

| Directory | Status |
| --- | --- |
| [`0.7.0/`](0.7.0/) | MCP Description 0.7.0 examples. |
| [`0.8.0/`](0.8.0/) | MCP Description 0.8.0 examples. |
| [`draft/`](draft/) | Latest 0.9.0 draft examples; feature schemas currently reference release candidate 3. |

The examples in [`draft/features/`](draft/features/) declare
`mcpdesc: 0.9.0` and reference the `0.9.0-rc.3` schema. The descriptions in
[`draft/vendors/`](draft/vendors/) also declare `mcpdesc: 0.9.0`. The
[`0.8.0/features/stdio-migrated.yaml`](0.8.0/features/stdio-migrated.yaml)
file is a 0.9.0 migration example despite its location. Check each file's
`mcpdesc` and `$schema` fields when choosing a validator or schema. The draft
and its examples may change as the specification evolves.

For reproducible use across projects, reference a specific repository commit
or release tag rather than relying on the moving default branch.

## Browse the examples

[`0.7.0/features/`](0.7.0/features/) contains minimal, full-featured, HTTP,
stdio, and multiple-transport examples.

[`0.8.0/features/`](0.8.0/features/) adds [reusable
components](0.8.0/features/reusable-components.yaml),
[elicitation with multi-round interactions](0.8.0/features/elicitation-MRTR.yaml),
and examples for [multiple MCP protocol versions](0.8.0/features/multi-version-MRTR.yaml)
and [tasks](0.8.0/features/multi-version-tasks.yaml). It also includes the
[0.9.0 stdio migration example](0.8.0/features/stdio-migrated.yaml).

[`draft/features/`](draft/features/) contains the latest 0.9 draft examples:
[minimal](draft/features/minimal.yaml),
[full-featured](draft/features/full-featured.yaml),
[HTTP](draft/features/http-server.yaml), [stdio](draft/features/stdio-server.yaml),
[multiple transports](draft/features/multi-transport.yaml),
[output schemas](draft/features/output-schema.yaml),
[reusable components](draft/features/reusable-components.yaml),
[elicitation with multi-round interactions](draft/features/elicitation-MRTR.yaml),
and examples for [multiple MCP protocol versions](draft/features/multi-version-MRTR.yaml)
and [tasks](draft/features/multi-version-tasks.yaml).

[`draft/vendors/`](draft/vendors/) contains imported descriptions of
[Cisco DevNet](draft/vendors/devnet.mcpdesc.yaml),
[Miro](draft/vendors/miro.mcpdesc.yaml), and
[Microsoft Learn](draft/vendors/mslearn.mcpdesc.yaml) MCP servers, with their
corresponding 0.8.0 examples in [`0.8.0/vendors/`](0.8.0/vendors/). These
descriptions are examples, not guarantees of the servers' current behavior.

## Related projects

- [MCP Description website](https://mcpdesc.org)
- [MCP Description specification](https://github.com/mcpdesc/mcpdesc-specification)
- [Core and validator libraries](https://github.com/mcpdesc/core):
  [`@mcpdesc/core`](https://www.npmjs.com/package/@mcpdesc/core) and
  [`@mcpdesc/validator`](https://www.npmjs.com/package/@mcpdesc/validator)
