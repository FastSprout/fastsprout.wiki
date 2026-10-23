<a id="fastsprout"></a>

# FastSprout

![](https://raw.githubusercontent.com/wiki/FastSprout/fastsprout/dev/assets/fastsprout-mark.svg)
FastSprout

Typed building blocks for Python backends.

[![Pipeline](https://gitlab.3dcra.eu/opensource/fastsprout/fastsprout/badges/development/pipeline.svg)](https://gitlab.3dcra.eu/opensource/fastsprout/fastsprout/-/pipelines?ref=development)
[![Test coverage](https://gitlab.3dcra.eu/opensource/fastsprout/fastsprout/badges/development/coverage.svg?job=pytest%3A%20%5B3.12%5D&key_text=test%20coverage&key_width=92&min_good=100)](https://gitlab.3dcra.eu/opensource/fastsprout/fastsprout/-/pipelines?ref=development)
[![Type coverage](https://gitlab.3dcra.eu/opensource/fastsprout/fastsprout/badges/development/coverage.svg?job=type-coverage%3A%20%5B3.12%5D&key_text=type%20coverage&key_width=96&min_good=100)](https://gitlab.3dcra.eu/opensource/fastsprout/fastsprout/-/pipelines?ref=development)

[![Version](https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fgitlab.3dcra.eu%2Fopensource%2Ffastsprout%2Ffastsprout%2F-%2Fraw%2Fdevelopment%2Fpyproject.toml&query=%24.project.version&label=version)](https://github.com/FastSprout/fastsprout/blob/development/pyproject.toml)
[![Python](https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fgitlab.3dcra.eu%2Fopensource%2Ffastsprout%2Ffastsprout%2F-%2Fraw%2Fdevelopment%2Fpyproject.toml&query=%24.project.requires-python&label=python)](https://github.com/FastSprout/fastsprout/blob/development/pyproject.toml)
[![License](https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fgitlab.3dcra.eu%2Fopensource%2Ffastsprout%2Ffastsprout%2F-%2Fraw%2Fdevelopment%2Fpyproject.toml&query=%24.project.license&label=license)](https://github.com/FastSprout/fastsprout/blob/development/LICENSE)
[![PyPI downloads](https://api.pepy.tech/badge/fastsprout)](https://pypi.org/project/fastsprout/)

FastSprout provides typed building blocks for Python backends: schemas, fields,
actions, DTO visibility, data routing, and events. Start with the core layer and
add the data or events extras when your application needs them.

[Documentation](https://github.com/FastSprout/fastsprout/tree/development/docs) ·
[Getting started](https://github.com/FastSprout/fastsprout/blob/development/docs/getting-started.md) ·
[Runnable examples](https://github.com/FastSprout/fastsprout/tree/development/examples) ·
[API reference](https://github.com/FastSprout/fastsprout/tree/development/src/fastsprout) ·
[Source](https://github.com/FastSprout/fastsprout) ·
[Contributing](https://github.com/FastSprout/fastsprout/blob/development/CONTRIBUTING.txt) ·
[Changelog](https://github.com/FastSprout/fastsprout/blob/development/CHANGELOG.txt) ·
[GitHub wiki](https://github.com/FastSprout/fastsprout/wiki) ·
[GitLab wiki](https://gitlab.3dcra.eu/opensource/fastsprout/fastsprout/-/wikis/home)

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
* **Events:** EventBus with Bubus, asyncio.Queue, RabbitMQ, NATS, and Kafka adapters.
* **Testing:** typed pytest phases and database/broker test contexts.

The [features guide](https://github.com/FastSprout/fastsprout/blob/development/docs/features.md) describes each
layer. The [API reference](https://github.com/FastSprout/fastsprout/tree/development/src/fastsprout) is generated from
the Python source in this repository.

<a id="security-and-license"></a>

## Security and license

Report vulnerabilities privately as described in the
[security policy](https://github.com/FastSprout/fastsprout/blob/development/SECURITY.md). FastSprout is licensed
under Apache-2.0; see [LICENSE](https://github.com/FastSprout/fastsprout/blob/development/LICENSE).
