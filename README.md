# Example Custom Sample Repository

This repository demonstrates how to structure a [Custom Sample Repository](https://cloud.google.com/code/docs/vscode/set-up-sample-repo) for Google Cloud Code in [VS Code](https://cloud.google.com/code/docs/vscode/quickstart) and [IntelliJ](https://cloud.google.com/code/docs/intellij/quickstart).

## Usage

Import this repository into Cloud Code to test custom sample discovery and project creation:

1. Install Cloud Code for [IntelliJ](https://cloud.google.com/code/docs/intellij/install) or [VS Code](https://cloud.google.com/code/docs/vscode/install).
2. Import this repository in [IntelliJ](https://cloud.google.com/code/docs/intellij/create-app-from-custom-sample) or [VS Code](https://cloud.google.com/code/docs/vscode/create-app-from-custom-sample) using its Git URL:

   ```text
   https://github.com/GoogleCloudPlatform/cloud-code-custom-samples-example.git
   ```

To build your own Custom Sample repository from this example:

1. Clone or fork this repository.
2. Add your own sample directory (or modify `hello-world`).
3. Update `.cctemplate` so each entry points to a valid sample directory.
4. Import your repository into Cloud Code.

## Contents

### `.cctemplate`

The root `.cctemplate` file is a [Sample Descriptor](https://cloud.google.com/code/docs/vscode/set-up-sample-repo#sample_descriptor_schema) that tells Cloud Code where to find each sample in the repository:

```json
{
  "metadata": {
    "version": "1"
  },
  "templates": [
    {
      "path": "path/to/my/sample",
      "name": "My Sample",
      "description": "A description of your sample."
    }
  ]
}
```

### `hello-world`

A minimal Go sample (`hello-world/main.go`) registered in `.cctemplate` as `Golang Hello World App`.

## Contributing

Contributions are welcome. See the [contributing guide](./docs/contributing.md) and [Code of Conduct](./docs/code-of-conduct.md).
