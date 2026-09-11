# Commands

## /msgspy, /socialspy

- **Nur OP Stufe 4** (`Permissions.COMMANDS_OWNER` via `permissions().hasPermission`)
- Toggelt Spy, sieht alle `/msg`, `/tell`, `/w` als `[Spy] sender -> target: msg`
- Via `MsgCommandMixin` auf `MsgCommand.sendMessage` (TAIL), `MsgSpyManager` (ConcurrentHashMap)

```
/msgspy
/socialspy
```

Benötigt `custom-server-mod` auf Server (Client egal, aber environment:* → beide haben Mod). Nur OPs mit aktivem Spy sehen Nachrichten.

## Test- & Debug-Befehle

```
/enchant @p custom-server-mod:lumberjack 3
/enchant @p custom-server-mod:telekinesis 1
/enchant @p custom-server-mod:excavation 1
/enchant @p custom-server-mod:auto_smelting 1
/give @p minecraft:totem_of_undying[custom_data={InfiniteTotem:1b}] 1
/give @p custom-server-mod:pizza 1
/give @p custom-server-mod:pizza_oven 1
/give @p custom-server-mod:tomato 5
/give @p custom-server-mod:cheese 5

/servercraft debug      # zeigt Version, geladene Enchants, Counts
/servercraft version    # zeigt Server-Version (VersionChecker)
/msgspy                 # toggle
```

## VersionCheck-Kick

Bei `custom-server-mod:version_check` Mismatch → Kick:
- `Client braucht ServerCraft Mod! Lade gleiche Version wie Server (x) von https://github.com/Teufel2211/ServerCraft/releases`
- `Version Mismatch! Server: x Client: y ... gleiche Version auf beiden Seiten nutzen!`

Siehe `VersionChecker.java` / `VersionCheckerClient.java`.
