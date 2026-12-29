# yaaid releases

Öffentliche Ablage für den internen Tester-Launcher **Yaaid Hub**.
Enthält nur fertige Test-APKs (als GitHub-Releases, Tag `<spiel>-v<version>`), Vorschau-Clips (`media/`)
und die Versionsdatei `hub.json`. Kein Quellcode. Format: siehe `docs/GDD_DE.md` im Repo `yaaid_hub`.

`games/<spiel>.json`: Changelog aller Versionen und Roadmap je Spiel. Lädt der Hub erst, wenn die Detailseite
geöffnet wird; geschrieben von `publish_release.py` bei jedem Release.

`hub.json` «archived»: Spiele, die nicht mehr im Hub stehen (ganzer Eintrag, nichts gelöscht). Werkzeug: `tools/publish/archive_game.py` im Repo `yaaid_hub`.

`news.json`: Nachrichten «Neues von Alex» oben im Hub. Der Hub lädt sie bei jedem Start; eine Änderung auf `main`
ist nach wenigen Minuten bei allen Testern, ohne neuen Build. Format: `docs/GDD_DE.md` («News») im Repo `yaaid_hub`.
