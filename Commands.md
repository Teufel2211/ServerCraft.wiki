# Commands

## /msgspy, /socialspy
- **Nur OP 4** (`Permissions.COMMANDS_OWNER`)
- Toggelt Spy, sieht alle `/msg`, `/tell`, `/w` als `[Spy] sender -> target: msg`
- Via `MsgCommandMixin` auf `MsgCommand.sendMessage`

```
/msgspy
/socialspy
```

## Test Commands
```
/enchant @p custom-server-mod:lumberjack 3
/enchant @p custom-server-mod:telekinesis 1
/enchant @p custom-server-mod:excavation 1
/enchant @p custom-server-mod:auto_smelting 1
```
