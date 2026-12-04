# govee2mqtt für den Homeserver

Fork von [wez/govee2mqtt](https://github.com/wez/govee2mqtt) mit einem einzigen Fix: die Einstellung
`GOVEE_PREFER_LAN_SCENES=true`. Mit ihr gehen Szenen aus dem Szenenkatalog zuerst über die LAN-API, solange das
Gerät im Heimnetz antwortet (Statusabfrage in den letzten 90 Sekunden). Die Govee-Cloud (Platform API) nimmt
nur, was die LAN-API nicht kann (DIY-Szenen, Momentaufnahmen, Musikmodi), oder springt ein, wenn das Gerät
länger nicht im Heimnetz antwortet. Ist eine Szene per LAN gesendet, geht sie nie zusätzlich an die Cloud, auch
wenn die Kette danach nicht sofort antwortet (seit PATCH-STAND 2): Die Cloud führte sie sonst Sekunden später
aus und überschrieb eine inzwischen gewählte Szene. Upstream geht mit einem API-Schlüssel jede Szene über
die Cloud ([wez/govee2mqtt#753](https://github.com/wez/govee2mqtt/issues/753)). Ohne die Einstellung verhält
sich das Image wie Upstream; sie ist Pflicht, weil manche Modelle Szenen per LAN falsch abspielen (#353, #354).

- **Branch `lan-first`:** nur der Fix, auf `main` von Upstream; daraus der Pull-Request an den Entwickler
  (wez/govee2mqtt#754). Branch `lan-ohne-nachsenden` = `lan-first` plus „kein Cloud-Nachsenden“; er wird nach
  Christians Test in `lan-first` übernommen.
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
