# Überblick

[Handbuch](DE-Handbuch) · [English](EN-Overview)

TalkOps ist eine selbst gehostete Telefonanlage für Homelabs und kleine
Unternehmen. Ziel sind Installationen mit ungefähr 50 Nebenstellen. Die
Kapazität hängt von Gesprächen, Aufzeichnung, Transkription und Host ab.
Das ist keine gemessene Kapazitätsgrenze.

## Komponenten

| Komponente | Aufgabe |
| --- | --- |
| FreeSWITCH | SIP-Registrierung, Gespräche, Audio, Video und Fax-Medien. |
| TalkOps-Server | Weboberfläche, API, Routing, Provisionierung und Zugriffsprüfung. |
| PostgreSQL | Einstellungen, Benutzer, Anrufdatensätze und Warteschlange für Hintergrundaufträge. |
| Media-Worker | Lokale Spracherzeugung und Transkriptionsaufträge. |
| Caddy und coturn, optional | HTTPS und Vermittlung der Browser-Medien. |

Die [Architektur](https://github.com/itsh-neumeier/talkops/blob/901054536a74d5af8b8a79f0d55f8c2b4eecd5dd/docs/architecture.md) und [ADRs](https://github.com/itsh-neumeier/talkops/blob/901054536a74d5af8b8a79f0d55f8c2b4eecd5dd/docs/adr/README.md) erklären
Implementierungsentscheidungen. Das Handbuch beschreibt den Betrieb.
Alte Phasenangaben in Entwurfsdokumenten beschreiben die Entwicklungsgeschichte,
nicht den aktuellen Funktionsstand.

## Einstieg für Administratoren

Du benötigst Zugang zu einem Linux-Docker-Host und das erste Administratorkonto.

1. Lies [Installation](DE-Installation) oder [Portainer](DE-Portainer).
2. Führe die [ersten Schritte](DE-Erste-Schritte) aus und prüfe einen internen Anruf.
3. Richte [Trunks und Rufnummern](DE-Trunks-und-Rufnummern) ein und prüfe beide Anrufrichtungen.
4. Verbinde [Telefone](DE-Provisionierung) oder das [Browser-Softphone](DE-Softphone).
5. Richte [Rollen](DE-Benutzer-und-Rollen), [Backups](DE-Datensicherung) und [Monitoring](DE-Monitoring) ein.

Erwartetes Ergebnis: Benutzer können sich anmelden, mit ihrer zugewiesenen
Identität telefonieren und Nachrichten abrufen. Ein geprüftes Backup für die
Wiederherstellung liegt außerhalb des Hosts.

## Einstieg für Benutzer

Lass dein Benutzerkonto erstellen und eine Nebenstelle zuweisen.
Unter **Einstellungen → Meine Telefone** findest du Geräte, Nicht stören und
Weiterleitung. Nutze je nach Berechtigung [Softphone](DE-Softphone),
[Telefonbuch](DE-Telefonbuch), [Anrufliste](DE-Anrufliste),
[Voicemail](DE-Voicemail) und [Fax](DE-Fax).
Funktionen außerhalb deiner Rolle können ausgeblendet sein. Eine leere persönliche
Seite kann bedeuten, dass dir noch keine Nebenstelle oder kein Ziel zugewiesen ist.

## Unterstützung und Testgrenzen

Provider-Vorlagen und konvertierte Provisionierungsvorlagen liefern
Konfigurationen. Sie belegen keine Tests für jeden Provider, jedes Gerätemodell
oder jede Firmware. Beachte den angezeigten Prüfstatus und die Geräte- oder
Provider-Anleitung. Spectralink- und Grandstream-Wave-Profile bleiben gesperrt,
wenn ihre Quellvorlagen leer sind. Firmware-Dateien sind nicht enthalten.

Automatisierte Tests prüfen Anwendung und simuliertes SIP-/Browser-Verhalten.
Prüfe reale Telefone, Provider, Faxübertragung und Wiederherstellung auf deiner
Installation. Beginne bei Problemen mit der [Fehlerbehebung](DE-Fehlerbehebung).

Der [Handbuchindex](DE-Handbuch) enthält alle Themen. Das [Glossar](DE-Referenz)
erklärt die Begriffe der Anleitungen.

---

[Handbuch](DE-Handbuch) · [English](EN-Overview) · [Source](https://github.com/itsh-neumeier/talkops/blob/901054536a74d5af8b8a79f0d55f8c2b4eecd5dd/docs/de/ueberblick.md)

Source commit: `901054536a74d5af8b8a79f0d55f8c2b4eecd5dd`. Generated from repository sources.
