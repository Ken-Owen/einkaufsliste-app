# Einkaufsliste

Eine gemeinsame Einkaufsliste fürs Handy. Wenn jemand etwas aufschreibt, sehen es die anderen sofort.

**App ausprobieren:** https://unsere-einkaufsliste-app.netlify.app

![Die Einkaufsliste auf dem Handy](bilder/app.png)

## Was die App kann

* Eine Liste mit der Familie teilen. Jede Person bekommt einen eigenen Link und gibt ihren Namen ein.
* Sachen aufschreiben, antippen oder einfach reinsprechen.
* Deutsch, Französisch, Italienisch und Englisch.
* Die Liste vorlesen lassen.
* Sich merken, was man oft braucht.
* Auch ohne Internet schreiben. Die App schickt es später nach.
* Als Symbol auf dem Handy speichern.

## So ist sie gebaut

* HTML, CSS und JavaScript ohne Framework
* Firebase Realtime Database speichert die Listen
* Netlify stellt die App ins Internet
* Das Sprechen läuft über die Spracherkennung vom Browser

| Datei | Was drin ist |
| --- | --- |
| `app/index.html` | Die ganze App |
| `app/config.js` | Die Adresse der Datenbank |
| `app/sw.js` | Damit die App auch ohne Internet startet |
| `app/manifest.webmanifest` | Name und Symbol für das Handy |
| `database.rules.json` | Die Sicherheitsregeln für Firebase |

## Selber benutzen

1. Bei Firebase ein Projekt mit einer Realtime Database erstellen.
2. Die Regeln aus `database.rules.json` dort einfügen.
3. Die Adresse der eigenen Datenbank in `app/config.js` eintragen.
4. Den Ordner `app` bei Netlify hochladen.

## Wie sie entstanden ist

Ich habe die App als Weihnachtsgeschenk für meine Familie gemacht. Die Ideen und das Testen sind von mir. Den Code habe ich zusammen mit der KI Claude geschrieben.
