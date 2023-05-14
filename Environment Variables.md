This page covers everything you need to know about environment variables used in order to configure and operate FluxChat.

## Overview

The word 'Setup' used in this page references to the `./bin/setup.sh` script used for setting up FluxChat, while 'App' references to the running FluxChat application.

| Name | Usage | Description |
|---|---|---|
| `FLUXCHAT_CONFIG` | Setup | Path to the configuration file. |

## In detail

### `FLUXCHAT_CONFIG` variable

| | |
|---|---|
| Used in | Setup |
| Type | String |
| Default | `./var/config1.json` |

Path to the configuration file. The number (`1`) means that there could be more than only one client running at the same time. So each client can have its own configuration file.
