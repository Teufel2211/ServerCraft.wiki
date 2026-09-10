# AutoUpdater

**ServerCraft** prüft bei jedem Server-Start automatisch auf neue Releases.

## Wie es funktioniert
1. **Event:** `ServerLifecycleEvents.SERVER_STARTED` → `AutoUpdater.checkOnStartup(server)`
2. **Version:** Liest aktuelle Version via `FabricLoader.getInstance().getModContainer("custom-server-mod").getMetadata().getVersion()`
3. **GitHub API:** `GET https://api.github.com/repos/Teufel2211/ServerCraft/releases/latest` (Header `Accept: application/vnd.github+json`, `User-Agent: ServerCraft-Updater`)
4. **Vergleich:** `isNewer(latestTag, current)` (SemVer Split bei `.`, vergleicht Major/Minor/Patch)
5. **Notify:** Wenn neuer → Log `[ServerCraft] Update verfügbar: x -> y (url)` + Broadcast an alle OPs (`Permissions.COMMANDS_OWNER`) → `§6[ServerCraft] §aUpdate verfügbar: ...`
6. **Download:** Erstes Asset (`assets[0].browser_download_url`, z.B. `ServerCraft-1.0.XX.jar`) → `HttpClient` Download nach `mods/update/<file>` (erstellt `mods/update` falls nötig, überspringt wenn schon vorhanden)
7. **Aktivierung:** Beim nächsten Neustart manuell: Datei aus `mods/update/` nach `mods/` verschieben (oder Fabric Loader lädt aus `update` beim nächsten Start, je nach Loader-Version) — Log: `Update heruntergeladen ... wird beim nächsten Neustart aktiv`

## Konfiguration
- Kein Config-File nötig, immer aktiv
- **Deaktivieren:** Entferne `AutoUpdater` Aufruf in `CustomServerModServer.java` oder baue ohne
- **Rate Limit:** GitHub API 60 req/h unauthentifiziert — Server startet 1× pro Start, also kein Problem

## Manuell
- Im Spiel: Kein `/servercraft update` Befehl (nur Auto on Start) — bei Bedarf manuell von **Releases** https://github.com/Teufel2211/ServerCraft/releases laden

## Logs
- `[ServerCraft] AutoUpdater: current version ... checking ...`
- `[ServerCraft] Up to date (...)` oder `Update verfügbar` / `Downloaded to ...` / `Update check failed: HTTP ...`
