# AMP template: SPT 5.0 + Fika Server 3

Based on the `tarkov-fika-4-1` template in CubeCoders/AMPTemplates.

## Install

1. In AMP's main panel, open Configuration > Instance Deployment > Configuration Repositories. Add `Yamagatchi/amp-tarkov-fika-5-0:main`, then press Fetch Latest.
2. Create a new instance from "Tarkov (Fika Mod) 5.0.0+". Do not reuse an SPT 4.x instance.
3. Open the instance and press Update. It installs everything, then starts and stops the server once to create the config files.
4. Press Start.

## Connect

- Open the server port (TCP, 6969 by default). The UDP port is only needed if you turn on NAT punching.
- Players need SPT 5.0.0 and the Fika 3.0.0 client mod. They set the launcher's server address to `https://SERVER-IP:6969`.

## Changes from the 4.1 template

- Installs the newest SPT 5.0.x and the newest Fika Server 3.x by default, so a later major version is not picked up by accident.
- Detects startup from the websocket line. SPT 5.0 replaces the "Server has started" message on some dates (New Year, Christmas and others).
- Writes the instance's own ports before the first start, so it does not clash with another server on 6969.
- Adds the newer Fika settings and removes two that Fika Server 3.0.0 no longer reads.
- Blocks the default web admin login (spt / spt) from other machines unless you allow it.
