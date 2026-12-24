# OwnMCP registry

This repository holds the integration recipes that the [OwnMCP](https://github.com/ownmcp/ownmcp) desktop app will install. A recipe declares the tools of one site and the requests behind them. It contains no code.

No recipe is published yet.

## Install a recipe

You need no file from here. OwnMCP 0.1 will read the signed registry at `registry.ownmcp.dev` and install the recipes by itself.

## What is in `main`

| Path | Content |
| --- | --- |
| `registry.json` | the version of each recipe, its source commit and the withdrawn versions |
| `recipes/<id>/recipe.json` | the recipe |
| `recipes/<id>/icon.svg` | the logo |
| `recipes/<id>/cases.json` | recorded examples for its tests |

The branch `served` holds the signed files for the app. The workflows write it.

## Report a problem

Open an issue in [ownmcp/ownmcp](https://github.com/ownmcp/ownmcp/issues). Report a security problem [in private](https://github.com/ownmcp-integrations/registry/security/advisories/new).

## Licence

`recipes/` is under the Elastic License 2.0. All other files are under the Apache License 2.0.
