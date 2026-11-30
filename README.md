# Manhunt

Monorepo for Manhunt:

- [`android/`](android/) – Android app (Kotlin)
- [`server/`](server/) – Node.js server

Details on building and running are in each folder's README.

## Releases und Updates

Pushes auf `claude/…`-Branches (Claude Code) werden automatisch nach `main` übernommen (Workflow `auto-merge.yml`, kein Pull Request nötig; bei Konflikten schlägt er fehl und `main` bleibt unverändert).

Jeder Push auf `main`, der App oder Server ändert, bekommt automatisch einen Versions-Tag (`v2.3.0`, `v2.3.1`, …).
Forgejo baut daraus die APK und veröffentlicht sie unter https://git.nebendahl.eu/Mrcoolgamer-Inc/manhunt/releases –
installiert und aktualisiert wird die App über **Bytedroide** (die App selbst sucht nicht mehr nach Updates). Einrichtung: siehe [`android/README.md`](android/README.md#automatische-updates-issue-5).
