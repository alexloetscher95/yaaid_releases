# yaaid releases

Öffentliche Ablage für den internen Tester-Launcher **Yaaid Hub**.
Enthält nur fertige Test-APKs (als GitHub-Releases, Tag `<spiel>-v<version>`), Vorschau-Clips (`media/`)
und die Versionsdatei `hub.json`. Kein Quellcode. Format: siehe `docs/GDD_DE.md` im Repo `yaaid_hub`.

`games/<spiel>.json`: Changelog aller Versionen und Roadmap je Spiel. Lädt der Hub erst, wenn die Detailseite
geöffnet wird; geschrieben von `publish_release.py` bei jedem Release.
