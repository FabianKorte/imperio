# Datenschutz – Imperio

*English version below.*

Stand: 26. Dezember 2026

Imperio ist ein kostenloser Minecraft-Launcher mit eigenem Client. Imperio sammelt keine Daten über dich, hat keine eigene Analyse, keine Werbung und kein Tracking. Was Imperio speichert, bleibt auf deinem PC. Ein eigener Server nimmt Meldungen über Cheater und deine Fehlerberichte an und liefert die Sperrliste (siehe unten).

## Was auf deinem PC gespeichert wird

Im Ordner `%APPDATA%\Imperio`:

- deine Profile, Mods, Einstellungen, Server-Liste und Spielstände,
- Protokolldateien (Logs), damit Fehler gefunden werden können,
- wenn du dich direkt in Imperio anmeldest: je angemeldetem Konto ein Anmelde-Schlüssel von Microsoft (Refresh-Token), **verschlüsselt mit Windows**. Dein Passwort sieht Imperio nie – du gibst es nur auf der Microsoft-Seite ein.

## Mit wem Imperio Verbindung aufnimmt

Imperio verbindet sich nur mit den Diensten, die zum Spielen nötig sind. Dabei sieht der jeweilige Dienst technisch deine IP-Adresse. Es gelten die Datenschutzbestimmungen dieser Anbieter:

| Dienst | Wofür |
| --- | --- |
| Microsoft / Xbox Live (login.microsoftonline.com, xboxlive.com) | Anmeldung mit deinem Microsoft-Konto |
| Mojang / Minecraft (minecraftservices.com, mojang.com, minecraft.net) | Spielbesitz prüfen, Profil und Skin, Spieldateien laden |
| Modrinth (modrinth.com) | Mods suchen und herunterladen, Bilder anzeigen |
| Fabric, Quilt, NeoForge | Mod-Loader herunterladen |
| GitHub (raw.githubusercontent.com) | Nur bis Version 0.34.0: im Spiel die Plugin-Liste und Plugins laden, wenn du die Seite „Plugins“ öffnest. Neuere Versionen laden sie von imperio.fabiankorte.net |
| imperio.fabiankorte.net | Offizielle Seite mit Download, nach Updates für Imperio suchen und sie laden, Sperrliste laden. Downloads werden nur gezählt, ohne IP-Adresse oder andere Angaben. Es wird immer die ganze Liste geladen, dein Name oder Konto wird dabei **nicht** übertragen. Fehlerberichte nur, wenn du auf „Absenden“ klickst |
| Minecraft-Server | nur die Server, die du selbst betrittst. Für die Spielerzahl auf der Startseite fragt Imperio die Server, die du für den Schnellbeitritt gespeichert hast (abschaltbar unter „Server verwalten“) |
| imperio.fabiankorte.net | nur wenn du im Client „Discord › Dein Kopf“ einschaltest (Standard: aus): Discord lädt dort das Bild deines Minecraft-Kopfes. Übertragen wird nur die öffentliche Kennung deines Skins, kein Name |

## Im Spiel

- Die Minecraft-Telemetrie (Nutzungsdaten an Mojang) blockiert der Imperio-Client standardmäßig. Du kannst das in den Client-Einstellungen ändern.
- Imperio schickt aus dem Spiel von sich aus keine Daten an eigene Server. Geladen wird nur die Sperrliste. Einen Fehlerbericht sendest nur du selbst.
- **Discord-Status** (abschaltbar): Läuft die Discord-App auf deinem PC, zeigt der Client dort, dass du Imperio spielst. Die Daten gehen nur an die Discord-App auf deinem PC und von dort an Discord. Was Freunde sehen (Welt, Spielerzahl, Server-Adresse, Kopf, eigener Knopf), stellst du einzeln ein. Der Streamer-Modus verbirgt Adresse und Kopf immer.
- **„Läuft gerade“** (Standard: aus): Der Client liest Titel, Künstler, Fortschritt und Cover der Musik, die auf deinem PC spielt, aus der Medienanzeige von Windows (unter Linux über playerctl). Das bleibt auf deinem PC; nichts davon geht ins Internet.
- **Eigene Texturen** speichert der Client nur auf deinem PC im Spielordner unter `imperio-textures`.

## Meldungen und Sperren

Server-Betreiber können Spieler melden, die Imperio zum Cheaten benutzen. Gespeichert werden dann: Minecraft-Name und Konto-Kennung (UUID) des gemeldeten Spielers, Server-Adresse, Beschreibung, ein Link zu Beweisen und ein Kontakt des Meldenden. Nur der Urheber kann das lesen und entscheidet von Hand. Zweck ist der Schutz vor Missbrauch (berechtigtes Interesse).

- Die öffentliche Sperrliste enthält eine Prüfsumme der Konto-Kennung, den Grund und das Ende der Sperre, keinen Namen.
- Abgelehnte Meldungen werden nach 90 Tagen gelöscht, bestätigte 90 Tage nach Ende der Sperre. Ein Verlauf der Entscheidungen bleibt ein Jahr.
- IP-Adressen liegen nur kurz im Arbeitsspeicher, um Spam zu begrenzen. Der Server steht hinter Cloudflare.
- Auskunft, Widerspruch oder Löschung: über die Adresse unter „Kontakt“.

## Fehlerberichte

Über „Fehler melden“ im Launcher oder im Spiel kannst du einen Fehler schildern. Gesendet wird erst, wenn du auf „Absenden“ klickst:

- Titel, Beschreibung und, wenn du willst, ein Kontakt für Rückfragen,
- Version von Imperio, Minecraft, Mod-Loader, Java und Windows, Arbeitsspeicher, Sprache und die Liste deiner Mods,
- das letzte Protokoll des Spiels. Das kannst du abwählen. Minecraft-Name, Konto-Kennung, Windows-Name, Chat, Server-Adressen, IP- und E-Mail-Adressen und Anmelde-Schlüssel entfernt Imperio vorher auf deinem PC.

Vor dem Absenden kannst du dir alles ansehen. Lesen kann es nur der Urheber, Zweck ist die Behebung des Fehlers (berechtigtes Interesse). Erledigte Berichte werden nach 90 Tagen gelöscht, Protokolle spätestens nach 180 Tagen.

## Löschen

- Abmelden: in Imperio unter Einstellungen → „Abmelden“. Der gespeicherte Anmelde-Schlüssel wird dann gelöscht.
- Alles löschen: Imperio deinstallieren und den Ordner `%APPDATA%\Imperio` löschen.
- Den Zugriff von Imperio auf dein Microsoft-Konto kannst du jederzeit unter account.microsoft.com → Datenschutz → „Apps und Dienste“ entfernen.

## Kontakt

Fragen zum Datenschutz bitte an die Adresse im Impressum: https://fabiankorte.net/impressum

Imperio ist kein offizielles Minecraft-Produkt und nicht von Mojang oder Microsoft genehmigt oder mit ihnen verbunden.

---

# Privacy – Imperio

Last updated: December 26, 2026

Imperio is a free Minecraft launcher with its own client. Imperio does not collect data about you and has no analytics, no ads and no tracking. What Imperio stores stays on your PC. A server of its own receives reports about cheaters and your bug reports, and provides the block list (see below).

## Stored on your PC

In the folder `%APPDATA%\Imperio`:

- your profiles, mods, settings, server list and worlds,
- log files, so problems can be found,
- if you sign in directly in Imperio: one Microsoft sign-in key (refresh token) per signed-in account, **encrypted by Windows**. Imperio never sees your password – you only enter it on Microsoft's page.

## Services Imperio connects to

Imperio only connects to the services needed to play. Each service technically sees your IP address. Their own privacy policies apply:

| Service | Purpose |
| --- | --- |
| Microsoft / Xbox Live (login.microsoftonline.com, xboxlive.com) | Signing in with your Microsoft account |
| Mojang / Minecraft (minecraftservices.com, mojang.com, minecraft.net) | Checking game ownership, profile and skin, downloading game files |
| Modrinth (modrinth.com) | Searching and downloading mods, showing images |
| Fabric, Quilt, NeoForge | Downloading mod loaders |
| GitHub (raw.githubusercontent.com) | Only up to version 0.34.0: loading the plugin list and plugins in game when you open the "Plugins" page. Newer versions load them from imperio.fabiankorte.net |
| imperio.fabiankorte.net | Official site with the download, checking for and loading Imperio updates, loading the block list. Downloads are only counted, without IP address or other details. The whole list is always loaded, your name or account is **not** sent. Bug reports only when you click "Send" |
| Minecraft servers | only the servers you join yourself. For the player count on the start page Imperio asks the servers you saved for quick join (can be turned off under “Manage servers”) |
| imperio.fabiankorte.net | only if you turn on "Discord › Your head" in the client (default: off): Discord loads the picture of your Minecraft head from there. Only the public ID of your skin is sent, no name |

## In game

- The Imperio client blocks Minecraft telemetry (usage data sent to Mojang) by default. You can change this in the client settings.
- Imperio sends no data from the game to servers of its own by itself. It only loads the block list. Only you can send a bug report.
- **Discord status** (can be turned off): If the Discord app runs on your PC, the client shows there that you play Imperio. The data only goes to the Discord app on your PC and from there to Discord. You choose what friends see (world, player count, server address, head, custom button). Streamer mode always hides address and head.
- **"Now playing"** (default: off): The client reads title, artist, progress and cover of the music playing on your PC from the Windows media controls (on Linux via playerctl). It stays on your PC; nothing of it goes to the internet.
- **Custom textures** are only stored on your PC in the game folder under `imperio-textures`.

## Reports and blocks

Server owners can report players who use Imperio to cheat. The following is then stored: Minecraft name and account ID (UUID) of the reported player, server address, description, a link to evidence and a contact of the reporter. Only the author can read this and decides by hand. The purpose is protection against abuse (legitimate interest).

- The public block list contains a checksum of the account ID, the reason and the end of the block, no name.
- Rejected reports are deleted after 90 days, confirmed ones 90 days after the block ends. A history of decisions is kept for one year.
- IP addresses are only kept briefly in memory to limit spam. The server is behind Cloudflare.
- Access, objection or deletion: via the address under "Contact".

## Bug reports

With "Report a bug" in the launcher or in game you can describe a bug. Nothing is sent until you click "Send":

- title, description and, if you like, a contact for questions,
- version of Imperio, Minecraft, mod loader, Java and Windows, memory, language and the list of your mods,
- the latest game log. You can leave it out. Imperio first removes your Minecraft name, account ID, Windows name, chat, server addresses, IP and email addresses and sign-in keys on your PC.

You can look at everything before sending. Only the author can read it, and the purpose is fixing the bug (legitimate interest). Closed reports are deleted after 90 days, logs after 180 days at the latest.

## Deleting

- Sign out: in Imperio under Settings → "Abmelden" (sign out). The stored sign-in key is deleted.
- Delete everything: uninstall Imperio and delete the folder `%APPDATA%\Imperio`.
- You can remove Imperio's access to your Microsoft account at any time at account.microsoft.com → Privacy → "Apps and services".

## Contact

Privacy questions via the address in the legal notice: https://fabiankorte.net/impressum

Imperio is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft.
