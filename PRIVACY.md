# Datenschutz – Imperio

*English version below.*

Stand: 13. Dezember 2026

Imperio ist ein kostenloser Minecraft-Launcher mit eigenem Client. Es gibt **keinen Imperio-Server**: Imperio sammelt keine Daten, hat keine eigene Analyse, keine Werbung und kein Tracking. Alles, was Imperio speichert, bleibt auf deinem PC.

## Was auf deinem PC gespeichert wird

Im Ordner `%APPDATA%\Imperio`:

- deine Profile, Mods, Einstellungen, Server-Liste und Spielstände,
- Protokolldateien (Logs), damit Fehler gefunden werden können,
- wenn du dich direkt in Imperio anmeldest: ein Anmelde-Schlüssel von Microsoft (Refresh-Token), **verschlüsselt mit Windows**. Dein Passwort sieht Imperio nie – du gibst es nur auf der Microsoft-Seite ein.

Meldest du dich über Prism Launcher an, speichert Prism deine Anmeldung in seinem eigenen Ordner.

## Mit wem Imperio Verbindung aufnimmt

Imperio verbindet sich nur mit den Diensten, die zum Spielen nötig sind. Dabei sieht der jeweilige Dienst technisch deine IP-Adresse. Es gelten die Datenschutzbestimmungen dieser Anbieter:

| Dienst | Wofür |
| --- | --- |
| Microsoft / Xbox Live (login.microsoftonline.com, xboxlive.com) | Anmeldung mit deinem Microsoft-Konto |
| Mojang / Minecraft (minecraftservices.com, mojang.com, minecraft.net) | Spielbesitz prüfen, Profil und Skin, Spieldateien laden |
| Modrinth (modrinth.com) | Mods suchen und herunterladen, Bilder anzeigen |
| Fabric, Quilt, NeoForge | Mod-Loader herunterladen |
| GitHub (github.com) | Nach Updates für Imperio suchen |
| Prism Launcher (prismlauncher.org) | nur, wenn du Prism nutzt |
| Minecraft-Server | nur die Server, die du selbst betrittst |
| mc-heads.net | nur wenn du im Client „Discord › Dein Kopf“ einschaltest (Standard: aus): Discord lädt dort das Bild deines Minecraft-Kopfes; der Dienst erfährt dafür deinen Spielernamen |

## Im Spiel

- Die Minecraft-Telemetrie (Nutzungsdaten an Mojang) blockiert der Imperio-Client standardmäßig. Du kannst das in den Client-Einstellungen ändern.
- Imperio schickt aus dem Spiel nichts an eigene Server – es gibt keine.
- **Discord-Status** (abschaltbar): Läuft die Discord-App auf deinem PC, zeigt der Client dort, dass du Imperio spielst. Die Daten gehen nur an die Discord-App auf deinem PC und von dort an Discord. Was Freunde sehen (Welt, Spielerzahl, Server-Adresse, Kopf, eigener Knopf), stellst du einzeln ein. Der Streamer-Modus verbirgt Adresse und Kopf immer.
- **„Läuft gerade“** (Standard: aus): Der Client liest Titel, Künstler, Fortschritt und Cover der Musik, die auf deinem PC spielt, aus der Medienanzeige von Windows (unter Linux über playerctl). Das bleibt auf deinem PC; nichts davon geht ins Internet.
- **Eigene Texturen** speichert der Client nur auf deinem PC im Spielordner unter `imperio-textures`.

## Löschen

- Abmelden: in Imperio unter Einstellungen → „Abmelden“. Der gespeicherte Anmelde-Schlüssel wird dann gelöscht.
- Alles löschen: Imperio deinstallieren und den Ordner `%APPDATA%\Imperio` löschen.
- Den Zugriff von Imperio auf dein Microsoft-Konto kannst du jederzeit unter account.microsoft.com → Datenschutz → „Apps und Dienste“ entfernen.

## Kontakt

Fragen zum Datenschutz bitte über die Projektseite: https://github.com/FabianKorte/imperio

Imperio ist kein offizielles Minecraft-Produkt und nicht von Mojang oder Microsoft genehmigt oder mit ihnen verbunden.

---

# Privacy – Imperio

Last updated: December 13, 2026

Imperio is a free Minecraft launcher with its own client. There is **no Imperio server**: Imperio does not collect any data and has no analytics, no ads and no tracking. Everything Imperio stores stays on your PC.

## Stored on your PC

In the folder `%APPDATA%\Imperio`:

- your profiles, mods, settings, server list and worlds,
- log files, so problems can be found,
- if you sign in directly in Imperio: a Microsoft sign-in key (refresh token), **encrypted by Windows**. Imperio never sees your password – you only enter it on Microsoft's page.

If you sign in through Prism Launcher, Prism stores your sign-in in its own folder.

## Services Imperio connects to

Imperio only connects to the services needed to play. Each service technically sees your IP address. Their own privacy policies apply:

| Service | Purpose |
| --- | --- |
| Microsoft / Xbox Live (login.microsoftonline.com, xboxlive.com) | Signing in with your Microsoft account |
| Mojang / Minecraft (minecraftservices.com, mojang.com, minecraft.net) | Checking game ownership, profile and skin, downloading game files |
| Modrinth (modrinth.com) | Searching and downloading mods, showing images |
| Fabric, Quilt, NeoForge | Downloading mod loaders |
| GitHub (github.com) | Checking for Imperio updates |
| Prism Launcher (prismlauncher.org) | only if you use Prism |
| Minecraft servers | only the servers you join yourself |
| mc-heads.net | only if you turn on "Discord › Your head" in the client (default: off): Discord loads the picture of your Minecraft head from there; the service learns your player name for that |

## In game

- The Imperio client blocks Minecraft telemetry (usage data sent to Mojang) by default. You can change this in the client settings.
- Imperio sends nothing from the game to servers of its own – there are none.
- **Discord status** (can be turned off): If the Discord app runs on your PC, the client shows there that you play Imperio. The data only goes to the Discord app on your PC and from there to Discord. You choose what friends see (world, player count, server address, head, custom button). Streamer mode always hides address and head.
- **"Now playing"** (default: off): The client reads title, artist, progress and cover of the music playing on your PC from the Windows media controls (on Linux via playerctl). It stays on your PC; nothing of it goes to the internet.
- **Custom textures** are only stored on your PC in the game folder under `imperio-textures`.

## Deleting

- Sign out: in Imperio under Settings → "Abmelden" (sign out). The stored sign-in key is deleted.
- Delete everything: uninstall Imperio and delete the folder `%APPDATA%\Imperio`.
- You can remove Imperio's access to your Microsoft account at any time at account.microsoft.com → Privacy → "Apps and services".

## Contact

Privacy questions via the project page: https://github.com/FabianKorte/imperio

Imperio is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft.
