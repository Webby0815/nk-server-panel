# fivem-panel: Server-Ressource für die App "RSMM - Roleplay Server Manager"

Ohne diese Ressource auf deinem FiveM-Server kann sich die App nicht verbinden.

## Installation
1. Den Ordner `fivem-panel` in den Ordner `resources` deines Servers kopieren. Der Ordnername muss `fivem-panel` bleiben.
2. In die `server.cfg` eintragen (eigenes, langes Token wählen, mindestens 16 Zeichen):

```
set panel_token "HIER-DEIN-LANGES-ZUFALLS-TOKEN"
ensure fivem-panel
add_ace resource.fivem-panel command.ensure allow
add_ace resource.fivem-panel command.quit allow
```

3. Server neu starten.
4. In der App als Adresse `SERVER-IP:30120` und dein Token eingeben, dann "Verbindung testen".

## Optional
Funktioniert mit jedem FiveM-Server, ein Framework ist nicht nötig. Fehlt ein Zusatz, ist die Funktion in der App ausgegraut.

- **Eigenes Logo:** eine `logo.png` in den Ordner `fivem-panel` legen und neu starten.
- **Bildschirm ansehen:** braucht die Ressource `screencapture`.
- **Admin-Bereich und Notfall-Schalter:** brauchen eine zusätzliche Admin-Ressource, die nicht im Download enthalten ist.

## Sicherheit
- Wer das Token kennt, kann Spieler kicken und bannen, Ressourcen und den Server neu starten und Spielbildschirme ansehen. Gib es niemandem.
- Die Verbindung ist unverschlüsselt (HTTP). Nutze die App nicht in fremden WLANs, oder setze einen HTTPS-Proxy davor.
- Informiere deine Spieler in den Serverregeln, dass Admins den Spielbildschirm ansehen können.
