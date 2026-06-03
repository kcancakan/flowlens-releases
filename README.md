# FlowLens Releases

Public preview releases for FlowLens.

FlowLens is a read-only visual workflow review extension for UiPath projects in Cursor and VS Code.

Instead of inspecting raw `.xaml` files, FlowLens provides a human-readable workflow view with activity navigation, references, invoke relationships and Git-aware change review.

## Key Features

* Visual workflow tree
* Variable and argument references
* Invoke workflow navigation
* Inline workflow expansion
* Git-aware workflow review
* REFramework awareness
* Cursor and VS Code support

## Installation

1. Download the latest `.vsix` file from the Releases section.
2. Open Cursor or VS Code.
3. Install the extension from VSIX.
4. Open any UiPath workflow (`.xaml`) using FlowLens.

## Troubleshooting

### Extension cannot be installed because it is not in the allowed list

Some Cursor installations may use an extension allow list.

Add the following extension ID to your allowed extensions:

`kcancakan.flowlens`

Example:

```json
{
  "extensions.allowed": {
    "kcancakan.flowlens": true,
    "git": true,
    ...
  }
}
```
## Notes

* Read-only visualizer
* Not a workflow designer
* No telemetry
* No network calls

The source repository is currently private while the project is in preview.

Feedback, bug reports and feature suggestions are always welcome.
