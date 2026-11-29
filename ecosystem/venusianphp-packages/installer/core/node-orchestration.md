# Node orchestration

PocketFlow wiring for venusian new — Start → ComposerFinder → ProjectCreation → ExtensionsFlow → Topside → toolkit SDKs over a shared bag; named actions, null stops.

## What it is

`new` runs `NewApplicationFlow($directory, Host, ProcessRunner)`, a PocketFlow `Flow`, over the shared bag.[^flow]

```
NewApplicationStartNode
        |  "find-composer"
        v
ComposerFinderNode ── miss: null, flow stops
        |  "create-project"
        v
ProjectCreationNode ── non-zero exit: null, flow stops
        |  "offer-extensions"
        v
ExtensionsFlow   (a Flow run as one node; always returns "offer-topside")
        |  "offer-topside"
        v
TopsideOfferNode → TopsideNamesNode → TopsideInstallNode → ToolkitOfferNode → ToolkitSelectNode → ToolkitInstallNode
```

[ExtensionsFlow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/extensionsflow) = the extension step. [Topside flow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/topsideflow) = Topside and the toolkit SDKs. Everything after `ProjectCreationNode` is optional: each step ends with a note in the bag and the application stays.

## One PHP binary

Every process `new` starts runs under the PHP binary running the installer (`Host::phpBinary()` = `PHP_BINARY`):

* Composer: `ComposerFinderNode` turns the `composer` found on `PATH` into `Host::phpCommand($path)` = `[PHP_BINARY, $path]` for a PHP script or phar, so its `#!/usr/bin/env php` shebang never picks another PHP. Composer then resolves `php` / `ext-*` platform packages, and runs the skeleton's `@php` scripts, for that PHP. `it runs a PHP composer under the PHP binary running the installer, not the one its shebang finds` holds it.[^finder][^command-test]
* PIE, `php --ri`, the skeleton's `computer`: run as `[PHP_BINARY, …]`.

## Rule: named actions, null stops

PocketFlow `Flow::get_next_node`: a `post()` return that is not a string is looked up as `'default'`. So:

* Every transition gets its own action name.
* A node stops the flow by returning `null`.
* No node has a `'default'` successor.
* A nested `Flow` returns its last node's action, which is `null` at every stop. `ExtensionsFlow` takes `then:` and returns it however it ends, so `new` goes on to Topside.

## Shared bag

[PrepareSharedBag](/docs/{{version}}/ecosystem/venusianphp-packages/installer/components/preparesharedbag) seeds the bag.[^bag][^bag-test]

| Key | Initial | Who writes later |
|-----|---------|------------------|
| `success` | `null` | Finder miss → `false`. Creation `post` → `exit === 0`. No optional step writes it. |
| `name` | `name` argument, trailing `/` `\` trimmed | — |
| `actions` | `[]` | No node writes it. |
| `interactive` | `$input->isInteractive()` | Read by the offer nodes. |
| `output_callback` | writes process buffer to `$output` | Passed to every process that does not take the terminal. |
| `directory` | unset | Start `post`. |
| `composer_command` | unset | Finder on hit: the command that runs composer. |
| `errors` | unset | Finder miss or creation failure. |
| `extension_*`, `extensions_*`, `php_config`, `pie_binary` | unset | [ExtensionsFlow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/extensionsflow). |
| `topside_*`, `toolkit*` | unset | [Topside flow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/topsideflow). |

## Node contracts (tested)

### NewApplicationStartNode::post

Sets `$shared['directory']`, returns `'find-composer'`.[^start][^flow-test]

### ComposerFinderNode

- Hit: `Host::find('composer')`, sets `$shared['composer_command'] = Host::phpCommand($path)`, returns `'create-project'`.[^finder][^flow-test]
- Miss: `$shared['success'] = false`, `$shared['errors'] = ['composer' => 'Could not find the composer executable.']`, returns `null`.[^finder][^flow-test][^command-test]

### ProjectCreationNode

Runs through `ProcessRunner`:[^create][^flow-test]

```
[...composer_command, 'create-project', 'venusian/venusian:^0.11.4', directory, '--remove-vcs', '--prefer-dist']
```

with `output_callback`. `$shared['success'] = ($exit === 0)`.

- Success: returns `'offer-extensions'`.
- Failure: `$shared['errors'] = ['message' => Process::$exitCodes[$exit] ?? 'Unknown error', 'code' => $exit]`, returns `null`. The extension step does not run (`exits 1 and does not reach the extension step when create-project fails`).[^command-test]

## Related

- [ExtensionsFlow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/extensionsflow)
- [Topside flow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/topsideflow)
- [NewApplicationCommand](/docs/{{version}}/ecosystem/venusianphp-packages/installer/components/newapplicationcommand)
- [PrepareSharedBag](/docs/{{version}}/ecosystem/venusianphp-packages/installer/components/preparesharedbag)

[^flow]: NewApplicationFlow wiring
[^bag]: Initial shared bag keys
[^start]: Start node post()
[^finder]: ComposerFinderNode
[^create]: ProjectCreationNode
[^flow-test]: Pest coverage for start / finder / creation nodes
[^command-test]: Pest coverage for the wired flow, end to end
[^bag-test]: Pest coverage for shared bag keys
