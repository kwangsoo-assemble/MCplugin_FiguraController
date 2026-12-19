# MCplugin_FiguraController

A server plugin for server-owned states and signals in a custom-forked Figura setup on Paper and Purpur.
The server holds player, mob and global "states" and sends only what changed to the clients that need to see them.
The forked Figura client receives them and gives them to avatar Lua as `server_data`.

## At a glance

| | 26.4.1 (`main`) | 1.21.8 ([`1.21.8`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/tree/1.21.8) branch) |
|---|---|---|
| Version | `0.2.3+26.4.1` | `0.2.1` |
| Server | Paper / Purpur 26.4.1 | Paper / Purpur 1.21.8 |
| Java | 25 | 21 |
| Required plugin | [FiguraFSB](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork) `main` | [FiguraFSB](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork) `1.21.8` branch |
| Companion client | [MCmod_Figura_quadaFork](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork) `main` | [MCmod_Figura_quadaFork](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork) `1.21.8` branch |

The official Figura client cannot receive states.
Both builds use the same protocol, the FSB custom packet `figuracontroller:v1`.
Downloads are on the [Releases](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/releases) page.
Source comments and the full documentation ([`API.md`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/blob/main/API.md)) are in Korean.

## What it does

- Keeps persistent states (JSON) per player, per mob and globally, with saving, expiry and private values.
- Sends one-shot signals to trackers, the player, everyone or a list of players.
- Sends player and mob states only to clients that track the subject.
- Lets a host avatar send a signal to the server with `server_data:send(name, data)`.
- Restores the values of each moment in Flashback replays.
- Offers the `/fc` command with tab completion from `completions/*.yml`.
- Gives other plugins a Java API and Bukkit events.

## More

The [wiki](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/wiki) has the details.

- [How it works](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/wiki/How-it-works): states, signals and receivers
- [Commands](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/wiki/Commands): `/fc`
- [Java API](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/wiki/Java-API): use it from another plugin
- [Lua API](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/wiki/Lua-API): use it from an avatar
- [Storage and config](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/wiki/Storage-and-config)
- [Protocol](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/wiki/Protocol): the codec and its tests
- [Builds](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/wiki/Builds): the two builds and how to build them
- [History](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/wiki/History)

## License

[MIT](LICENSE)
