# govee2mqtt für den Homeserver

Fork von [wez/govee2mqtt](https://github.com/wez/govee2mqtt) mit einem einzigen Fix: die Einstellung
`GOVEE_PREFER_LAN_SCENES=true`. Mit ihr gehen Szenen aus dem LAN-Szenenkatalog nur über die LAN-API, nie über die
Govee-Cloud (seit PATCH-STAND 3, Christians Entscheidung 4.12.2026 „nur lokal“): Ein Cloud-Rückfall kam Sekunden
später an, überschrieb beim schnellen Umschalten die neue Wahl und hielt alle folgenden Befehle auf. Klappt das Senden
per LAN nicht, gibt es einen Fehler. Die Cloud (Platform API) nimmt nur, was es lokal nicht gibt: DIY-Szenen,
Momentaufnahmen, Musikmodi. Sunrise (Code 0) geht seit Stand 3 ebenfalls lokal. Seit Stand 4 (14.12.2026, Christians Wunsch „echtes angekommen“ für Online-Szenen) meldet govee2mqtt eine gesetzte Szene sofort an Home Assistant: Lichtzustand und das Ereignis `gv2mqtt/<id>/scene-applied` (`{"scene", "via": "lan"|"platform"}`); Quelle Branch `szene-melden` (auf `lan-first`, nicht Teil von #754). Upstream geht mit einem API-Schlüssel jede Szene über
die Cloud ([wez/govee2mqtt#753](https://github.com/wez/govee2mqtt/issues/753)). Ohne die Einstellung verhält
sich das Image wie Upstream; sie ist Pflicht, weil manche Modelle Szenen per LAN falsch abspielen (#353, #354).

- **Branch `lan-first`:** nur der Fix, auf `main` von Upstream; daraus der Pull-Request an den Entwickler
  (wez/govee2mqtt#754). Branch `lan-ohne-nachsenden` = `lan-first` plus „nur lokal“, Sunrise und Review-Befunde;
  Quelle von PATCH-STAND 3. Ob und wie er in #754 eingeht, entscheidet Christian nach seinem Test.
- **Branch `homeserver`:** diese Datei, `lan-first.patch` (nur `src/`), `PATCH-STAND` und der Workflow
  `.github/workflows/homeserver.yml`. Er baut wöchentlich (sonntags 3:17 UTC) aus der neuesten Upstream-Version
  plus Patch das Image `ghcr.io/smint86/govee2mqtt:<Datum der Upstream-Version>.<PATCH-STAND>` (nur
  linux/amd64), wenn es das Tag noch nicht gibt. Im Repo smint86/homeserver schlägt Dependabot neue Tags vor.
- **`main`:** unverändert wie Upstream.

## Einrichtung (einmalig)

1. `homeserver` als Standard-Branch des Forks setzen (nur vom Standard-Branch laufen Zeitpläne).
2. Actions im Fork einschalten; die Upstream-Workflows `build.yml`, `pr.yml`, `no-response.yml` abschalten
   („Disable workflow“), nur „Homeserver-Image“ läuft.
3. Nach dem ersten Bau das Paket `govee2mqtt` (github.com/smint86 → Packages) auf öffentlich stellen, damit der
   Server es ohne Anmeldung holen kann.

## Patch ändern

Fix auf `lan-first` committen. Den Patch gegen die **neueste** Upstream-Version machen (die, die der
fehlgeschlagene Lauf nennt):

```sh
git fetch https://github.com/wez/govee2mqtt.git tag <Upstream-Tag, z. B. 2026.03.25-ab9deb66> --no-tags
git worktree add --detach ../tag FETCH_HEAD
git -C ../tag apply -3 <(git diff "$(git merge-base main lan-first)" lan-first -- src)
git checkout homeserver
git -C ../tag diff --cached HEAD > homeserver/lan-first.patch
git worktree remove --force ../tag
```

Danach `PATCH-STAND` um 1 erhöhen und beides committen; der Workflow baut dann ein neues Tag. Ohne Erhöhung
bricht er ab, weil es das Tag schon mit anderem Patch gibt.

## Fertig

Sobald Upstream den Fix übernimmt, meldet der Workflow das. Dann im Repo homeserver auf
`ghcr.io/wez/govee2mqtt` zurückstellen (die Einstellung `GOVEE_PREFER_LAN_SCENES=true` bleibt), diesen Fork und
das Paket löschen.
