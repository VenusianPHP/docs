# Topside flow

The steps of venusian new after the PHP extensions — offer venusian/topside, ask the entry script's and main application's names and kernel, require it and run its install:topside, then offer the toolkit SDKs (extension through PIE, then the jovian/venusian- adapter).

## What it is

Six nodes of [NewApplicationFlow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/node-orchestration), after `ExtensionsFlow` returns `offer-topside`.[^nodes]

```
TopsideOfferNode ── not interactive / declined: stop
        |  "name-topside"
        v
TopsideNamesNode
        |  "install-topside"
        v
TopsideInstallNode ── composer require failed: stop
        |  "offer-toolkits"
        v
ToolkitOfferNode ── not interactive / declined: stop
        |  "select-toolkits"
        v
ToolkitSelectNode ── none selected: stop (a valid answer)
        |  "install-toolkits"
        v
ToolkitInstallNode
```

## Nodes

| Node | Does | Writes |
|---|---|---|
| `TopsideOfferNode` | `confirm('Install venusian/topside?')` | `topside_note` on a stop |
| `TopsideNamesNode` | `text()` for the entry script (default `main`) and the main application (default `MainApplication`), each checked as `install:topside` checks it: a name the app already has is refused through `Host::exists()`; `select()` of the `MainKernel` cases (default `ToolkitApplication`) | `topside_names` (`entry`, `application`, `kernel`) |
| `TopsideInstallNode` | `[...composer, 'require', 'venusian/topside:^0.11', '--no-interaction']` in the app directory, then `[php, 'computer', 'install:topside', '--entry=…', '--application=…', '--kernel=…', '--no-interaction']` there | `topside_result`: `installed, {entry} runs App\{application} ({kernel})` or `installed, but install:topside failed (exit code N)`; `topside_note` when the require fails |
| `ToolkitOfferNode` | `confirm('Install toolkit SDKs?')` | `toolkits_note` on a stop |
| `ToolkitSelectNode` | [ChecklistPrompt](/docs/{{version}}/ecosystem/venusianphp-packages/installer/components/checklistprompt) of the four `Toolkit` cases, nothing selected; a row the OS cannot have is disabled with its reason (appkit: `macOS only`; gtk, qt, raven: `Linux and macOS only`) | `toolkits_selected`, or `toolkits_note = 'None selected.'` |
| `ToolkitInstallNode` | Runs `ExtensionsFlow(catalog: the selection's extensions, ask: false, pick: false)` on a bag of its own, which offers gstreamer with gtk or raven ([ExtensionsFlow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/extensionsflow)); then per toolkit, `[php, '--ri', ext]` for each extension it needs; all load → `[...composer, 'require', 'jovian/venusian-{key}:^0.11', '--no-interaction']`. Then per `VideoPackage`: a toolkit it plays for installed and `[php, '--ri', 'gstreamer']` answers → `[...composer, 'require', 'jovian/venusian-gstreamer:^0.11.0', '--no-interaction']` | `toolkit_results` (toolkit or video package key → outcome) |

`install:topside` copies `routes/navigation.php`, creates `resources`, `app/Main/Controllers` and `app/Main/Middleware`, publishes `config/toolkits.php` and `config/main.presentation.php` (the `surface-config` tag), renames the entry script and main application, and adds the `toolkit` shell mode; it changes nothing when a step fails. It is not in `venusian/topside` 0.11.3, the release on Packagist.[^install-surface]

## Rules

* **Extensions first, adapter second.** Each adapter's composer.json requires its `ext-*`, so Composer refuses it until the extension loads. An adapter is required only once `php --ri` answers for every extension it needs.
* **GTK on macOS** needs ext-appkit too (`Toolkit::extensionsOn('Darwin')`): its adapter throws `GTK on macOS requires ext-appkit` otherwise.[^gtk-adapter]
* **Already loaded** extensions are left alone: the extension flow marks them `installed` and selects only the rest.
* **One require per toolkit**, so one adapter Composer cannot resolve does not stop the others.
* **Names before the require.** The names are asked, and checked, before `composer require`, so the run after it has nothing left to refuse in a fresh skeleton.
* **Video after toolkits.** jovian/venusian-gstreamer is required once ext-gstreamer loads, whether this run built it or PHP already loaded it, and only when the gtk or raven adapter went in; their `gstreamer` video driver needs it.[^video]
* **Own bag for the extensions**: the toolkit step's extension run never overwrites the `extension_results` the summary shows for epoll/kqueue/multicurl.

## Outcomes (`toolkit_results`)

`installed` · `not installed: ext-{name} ({extension outcome or the extension flow's note})` · `not installed: composer require jovian/venusian-{key} failed (exit code N)`. The `gstreamer` row says the same; it is there only when its package was required or its extension's build was tried in this run.

Every path above has an `it()` in `NewApplicationCommandTest`.[^command-test]

## Packagist, 2026-11-24

`venusian/topside` 0.11.3 and `jovian/venusian-appkit|gtk|qt` 0.11.2 are published. `jovian/venusian-raven` is not: its require fails until it is, and the toolkit's outcome says so.

## Related

- [Node orchestration](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/node-orchestration)
- [ExtensionsFlow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/extensionsflow)
- [Enums](/docs/{{version}}/ecosystem/venusianphp-packages/installer/components/enums) — `Toolkit`, `TopsidePackage`, `MainKernel`

[^nodes]: The six nodes
[^toolkit]: Toolkit enum
[^topside]: TopsidePackage enum
[^command-test]: Pest coverage for every path through the step
[^kernel]: MainKernel enum
[^video]: VideoPackage enum
[^install-surface]: Topside's install:topside, which sets the skeleton up for toolkit windows
[^gtk-adapter]: The GTK adapter refuses to start on macOS without ext-appkit
