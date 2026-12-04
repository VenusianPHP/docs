# NewApplicationCommand

Symfony Console command `new` that scaffolds a Venusian app via PocketFlow, then offers the PHP extensions, Topside and the toolkit SDKs.

## Surface

`#[AsCommand(name: 'new', description: 'Create a new Venusian PHP application')]`.[^command]

| Piece | Value |
|-------|-------|
| Name | `new` |
| Argument | `name` — `InputArgument::REQUIRED` — "The name (or path) of the application" |

`execute()` passes `rtrim((string) $input->getArgument('name'), '/\\')` (trailing only) into [ResolveDirectory](/docs/{{version}}/ecosystem/venusianphp-packages/installer/components/resolvedirectory), so an absolute path keeps its leading slash. [PrepareSharedBag](/docs/{{version}}/ecosystem/venusianphp-packages/installer/components/preparesharedbag) stores the same value as `$shared['name']`.[^command][^resolve-test][^command-test]

It then [PrepareSharedBag](/docs/{{version}}/ecosystem/venusianphp-packages/installer/components/preparesharedbag) and runs `NewApplicationFlow($directory, $host, $runner)` ([node orchestration](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/node-orchestration)). The constructor takes an optional `Host` and `ProcessRunner`, which tests replace with `FakeHost` and `FakeProcessRunner`.[^command][^flow-test]

## Callout outcomes

After the flow, the command inspects `$shared['success']`:[^command]

| `$shared['success']` | Callout |
|----------------------|---------|
| `true` | `Installation Successful!` — "Application ready at {$directory}", then [SummarizeSteps](/docs/{{version}}/ecosystem/venusianphp-packages/installer/components/summarizesteps) (PHP extensions, Topside, toolkit SDKs: outcomes, or why each step ended) |
| `false` | `Installation Failed` (type `error`) — key/value list of `$shared['errors']` (fallback `"Unknown" => "No Message Provided"`) |
| other (including initial `null`) | `Installation Incomplete` (type `warning`) |
| key missing | `Installation Returned Malformed Response` (type `warning`) |

`execute()` returns `0` after `Installation Successful!`, whatever became of the optional steps, and `1` after every other callout.

`NewApplicationCommandTest` runs `execute()` whole. Four cases put a stand-in `composer` (or nothing) on a private `PATH`: composer missing, create-project succeeds, a PHP composer run under `PHP_BINARY`, create-project fails. The rest describe the machine with `FakeHost` and answer commands with `FakeProcessRunner`, and cover every path of the [Topside flow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/topsideflow). Extension-step paths: [ExtensionsFlow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/extensionsflow).[^command-test]

## Related

- [Node orchestration](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/node-orchestration)
- [ExtensionsFlow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/extensionsflow)
- [ResolveDirectory](/docs/{{version}}/ecosystem/venusianphp-packages/installer/components/resolvedirectory)
- [PrepareSharedBag](/docs/{{version}}/ecosystem/venusianphp-packages/installer/components/preparesharedbag)
- [Playbook: new application](/docs/{{version}}/ecosystem/venusianphp-packages/installer/playbooks/new-application)

[^command]: NewApplicationCommand
[^flow-test]: Pest coverage for the nodes the command wires
[^resolve-test]: Pest coverage for the name → directory step
[^command-test]: Pest coverage for execute(), end to end
