# SummarizeSteps

Turns the bag keys of new's optional steps (PHP extensions, Topside, toolkit SDKs) into callout content for the success box.

## Behavior (tested)

`SummarizeSteps::run(array $shared): array` — content items for `callout()`, one block per step that ran, in this order.[^action][^action-test]

| Step | Result key → | Note key → | Neither |
|---|---|---|---|
| PHP extensions | `extension_results` → `['PHP extensions:', Element::keyValueList(...)]` | `extensions_note` → `"PHP extensions: {note}"` | nothing |
| Topside | `topside_result` → `"Topside: {result}"` | `topside_note` → `"Topside: {note}"` | nothing |
| Toolkit SDKs | `toolkit_results` → `['Toolkit SDKs:', Element::keyValueList(...)]` | `toolkits_note` → `"Toolkit SDKs: {note}"` | nothing |

[NewApplicationCommand](/docs/{{version}}/ecosystem/venusianphp-packages/installer/components/newapplicationcommand) spreads the result into the `Installation Successful!` callout, after the "Application ready at" line ([ExtensionsFlow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/extensionsflow), [Topside flow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/topsideflow)).

[^action]: SummarizeSteps::run
[^action-test]: Pest coverage for each shape
