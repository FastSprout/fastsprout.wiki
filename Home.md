<a id="fastsprout"></a>

# FastSprout

![](https://raw.githubusercontent.com/wiki/FastSprout/fastsprout/0.1.1/assets/fastsprout-mark.svg)
FastSprout

Typed building blocks for Python backends.

[![Pipeline](https://gitlab.3dcra.eu/opensource/fastsprout/fastsprout/badges/development/pipeline.svg)](https://gitlab.3dcra.eu/opensource/fastsprout/fastsprout/-/pipelines?ref=development)
[![Coverage](https://gitlab.3dcra.eu/opensource/fastsprout/fastsprout/badges/development/coverage.svg)](https://gitlab.3dcra.eu/opensource/fastsprout/fastsprout/-/pipelines?ref=development)
[![Version](https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fraw.githubusercontent.com%2FFastSprout%2Ffastsprout%2Fdevelopment%2Fpyproject.toml&query=%24.project.version&label=version)](https://github.com/FastSprout/fastsprout/blob/development/pyproject.toml)
[![Python](https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fraw.githubusercontent.com%2FFastSprout%2Ffastsprout%2Fdevelopment%2Fpyproject.toml&query=%24.project.requires-python&label=python)](https://github.com/FastSprout/fastsprout/blob/development/pyproject.toml)
[![Typing](https://img.shields.io/badge/typing-typed-blue)](https://github.com/FastSprout/fastsprout/blob/development/src/fastsprout/py.typed)
[![License](https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fraw.githubusercontent.com%2FFastSprout%2Ffastsprout%2Fdevelopment%2Fpyproject.toml&query=%24.project.license&label=license)](https://github.com/FastSprout/fastsprout/blob/development/LICENSE)

FastSprout provides typed building blocks for Python backends: schemas, fields,
actions, DTO visibility, data routing, and events. Start with the core layer and
add the data or events extras when your application needs them.

[Documentation](https://github.com/FastSprout/fastsprout/wiki/Home) ·
[Getting started](https://github.com/FastSprout/fastsprout/wiki/0.1.1-getting-started) ·
[Runnable examples](https://github.com/FastSprout/fastsprout/wiki/0.1.1-learn-examples-index) ·
[API reference](https://github.com/FastSprout/fastsprout/wiki/0.1.1-api-index) ·
[Source](https://github.com/FastSprout/fastsprout)

<a id="install"></a>

## Install

FastSprout supports Python 3.12-3.14.

```bash
pip install "fastsprout[standard]"
```

<a id="explore"></a>

## Explore

* **Core:** typed schemas, fields, actions, and DTO visibility.
* **Data:** routing entities to persistence backends, streams, and joins.
* **Events:** in-memory publishing and subscription through `EventBus`.

The [features guide](https://github.com/FastSprout/fastsprout/wiki/0.1.1-features) describes each
layer. The [API reference](https://github.com/FastSprout/fastsprout/wiki/0.1.1-api-index) is generated from
the Python source in this repository.

<a id="security-and-license"></a>

## Security and license

Report vulnerabilities privately as described in the
[security policy](https://github.com/FastSprout/fastsprout/wiki/0.1.1-security). FastSprout is licensed
under Apache-2.0; see [LICENSE](https://github.com/FastSprout/fastsprout/blob/development/LICENSE).
