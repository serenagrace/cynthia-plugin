# Cynthia sample plugin

[![Tests](https://github.com/serenagrace/cynthia-plugin/actions/workflows/tests.yml/badge.svg)](https://github.com/serenagrace/cynthia-plugin/actions/workflows/tests.yml)
[![Cynthia release](https://img.shields.io/github/v/release/serenagrace/cynthia?label=Cynthia)](https://github.com/serenagrace/cynthia/releases/latest)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-blue)](https://www.python.org/downloads/)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-orange)](LICENSE)

A minimal working example: one daemon, one cog, and an owner-only
`/sample_echo text` command. No formatter dependencies or lifecycle hooks.

`SampleDaemon` handles bounded IPC echo requests in its own process.
`SampleCog` defers the Discord interaction, requests the daemon, and sends
an ephemeral reply without mentions. Cynthia supplies daemon startup, the idle
service loop, and shutdown; the sample does not duplicate them.

## Enable in Cynthia

Add this to Cynthia's working-directory `plugins.toml`:

```toml
[[plugins]]
name = "sample"
repository = "serenagrace/cynthia-plugin"
ref = "master"
```

The explicit name is required because the manifest calls this plugin `sample`,
not `cynthia-plugin`. This short repository form requires Cynthia 2.0.3 or later.
On older hosts, set `repository` to
`"https://github.com/serenagrace/cynthia-plugin"` instead. If you already use a
`plugins = [...]` array, add this entry as an inline table rather than combining
the array with `[[plugins]]` sections.

Restart Cynthia to install and load it, then use `/sample_echo`.
Only install plugins you trust: plugins are not sandboxed. Plugin installation
requires a non-root Python 3.11 virtual environment.

## Develop

Clone this repository and use a non-root virtual environment:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install "cynthia @ git+https://github.com/serenagrace/cynthia.git@v2.0.0"
python -m pip install -e ".[dev]"
python -m pytest -q
```

`v2.0.0` is an existing published release. This sample uses interfaces available
in Cynthia 2.0.0 and later; the newly extracted official plugin set separately
requires Cynthia 2.0.1.

CI resolves the latest published Cynthia release, verifies that release exists,
and installs its **tag**, not a development branch. Set the repository variable
`CYNTHIA_RELEASE_TAG` to pin a particular published release instead.

## Adapt

Rename the project, Python package, plugin name, daemon class, and command to
unique names, and update their manifest references. Put subsystem work in the
daemon; keep Discord adaptation in the cog. Add configuration, permissions,
dependencies, or hooks only when your plugin actually needs them.
