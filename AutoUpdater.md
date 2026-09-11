# AutoUpdater

**ServerCraft prüft bei jedem Server-Start automatisch auf neue Releases.**

## Wie es funktioniert

1. **Event:** `ServerLifecycleEvents.SERVER_STARTED` → `AutoUpdater.checkOnStartup(server)` in `CustomServerModServer.java`
2. **Version:** Liest aktuelle Version via `FabricLoader.getInstance().getModContainer("custom-server-mod").getMetadata().getVersion()`
3. **GitHub API:** `GET https://api.github.com/repos/Teufel2211/ServerCraft/releases/latest` (Header `Accept: application/vnd.github+json`, `User-Agent: ServerCraft-Updater`)
4. **Vergleich:** `isNewer(latestTag, current)` — SemVer Split bei `.`, vergleicht Major/Minor/Patch (ohne `v` Prefix bei `tag_name`)
5. **Notify:** Wenn neuer → Log `[ServerCraft] Update verfügbar: x -> y (url)` + Broadcast an alle OPs (`Permissions.COMMANDS_OWNER`) → `§6[ServerCraft] §aUpdate verfügbar: ...`
6. **Download:** Erstes Asset (`assets[0].browser_download_url`, z.B. `ServerCraft-1.4.x.jar`) → `HttpClient` Download nach `mods/update/<file>` (erstellt `mods/update` falls nötig, überspringt wenn schon vorhanden)
7. **Aktivierung:** Beim **nächsten Neustart**: Fabric Loader übernimmt aus `mods/update/` nach `mods/` oder man verschiebt manuell → Log: `Update heruntergeladen ... wird beim nächsten Neustart aktiv`

## Konfiguration

- Kein Config-File nötig, immer aktiv seit 1.4.9 (Wire via `SERVER_STARTED`)
- **Deaktivieren:** Aufruf in `CustomServerModServer.java` entfernen oder auskommentieren
- **Rate Limit:** GitHub API 60 req/h unauthentifiziert — 1 Check pro Start unkritisch
- **Fehler:** `Update check failed: HTTP x` / `Download failed: HTTP x` / `Update check error: ...` im Log

## Manuell

- Kein `/servercraft update` Befehl — nur Auto on Start
- Bei Bedarf manuell von **Releases** https://github.com/Teufel2211/ServerCraft/releases laden und auf **Client + Server** in `mods/` legen (gleiche Version!)

## Logs

- `[ServerCraft] AutoUpdater: current version ... checking ...`
- `[ServerCraft] Up to date (...)` oder `Update verfügbar` / `Already downloaded` / `Downloading update ... -> ...`
- `[ServerCraft] Update downloaded to ... — wird beim nächsten Neustart aktiv.` + Broadcast `Update heruntergeladen: ... — Neustart zum Aktivieren.`

## Troubleshooting

- Kein Download trotz neuer Release? → `mods/update/` prüfen, Release hat Asset? API Rate Limit?
- Client nicht geupdated? → Client muss manuell updaten, Server-AutoUpdater lädt nur server-seitig nach `mods/update/`
