# wp-plugins-releases

Signierte Releases der eigenen WordPress-Plugins der Hürlimann Digitalagentur. Hier liegen nur die installierbaren ZIP-Dateien, der Quellcode ist nicht öffentlich.

## Installation

Auf jeder Website, die eines dieser Plugins nutzt, gehört das Plugin **HH Updater** dazu. Es zeigt neue Versionen im WordPress-Backend an und installiert sie nach einem Klick.

Erstinstallation eines Plugins: unter Releases die ZIP-Datei herunterladen und in WordPress unter Plugins › Installieren › Plugin hochladen einspielen.

## Signatur

Jede ZIP-Datei hat eine Ed25519-Signatur (`.zip.sig`). HH Updater installiert nur ZIP-Dateien, deren Signatur zum öffentlichen Schlüssel passt:

```
K191eRvfYn9n/0iDlo4PtYxxHvhqy9Prrk1uGPnshsc=
```

`plugins.json` listet die neueste Version jedes Plugins mit Download-Adresse und Signatur. Die Datei wird beim Veröffentlichen eines Releases automatisch nachgeführt.
