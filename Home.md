# **1 Aufgabe 1: Mobile App – Anforderungen und Planung**
## a)
## Erstellen Sie die Planung einer mobile App nach einer eigenen Idee, dazu erstellen sie geeignete Screen Skizzen ihrer Idee auf Papier in einer Art Storyboard in welchem Sie den Ablauf der Screen-Folgen darstellen. Sie listen alle Funktionalitäten auf!Erstellen Sie die Planung einer mobile App nach einer eigenen Idee, dazu erstellen sie geeignete Screen Skizzen ihrer Idee auf Papier in einer Art Storyboard in welchem Sie den Ablauf der Screen-Folgen darstellen. Sie listen alle Funktionalitäten auf!

## Projektplanung – Mobile App „Team Status“
1. Idee & Ziel

In einer Firma sollen Mitarbeitende ihren Verfügbarkeitsstatus für Meetings mit einem Tipp setzen: Verfügbar, Beschäftigt (z. B. in Sitzung) oder Abwesend. Kolleen oder Kolleginnen sehen den Status in Echtzeit.

Lokale/Push-Benachrichtigungen (Ton/Banner)

Haptisches Feedback/Vibration beim Statuswechsel

## Storyboard

[0] Splash/Loading
      |
      v
[1] Login/Registrierung  -->  [1a] Passwort zurücksetzen
      |
      v
[2] Team-Auswahl/Beitritt (Team-Code eingeben oder Team erstellen)
      |
      v
[3] Home/Status
   ├─ Toggle: Verfügbar ↔ Beschäftigt
   ├─ „Fokus bis…“ (optional Timer)
   ├─ Kurzer Kommentar: „Im Daily“, „Telefonat“, …
   └─ Navigation → [4] Team-Übersicht / [5] Benachrichtigungen / [6] Profil

[4] Team-Übersicht (Liste aller Mitglieder + Status in Echtzeit)
   ├─ Mitglied antippen → [4a] Detail (letzter Wechsel, Notizen)
   └─ „Status anfragen“ (schickt Push, triggert Sound + Vibration beim Empfänger)

[5] Benachrichtigungen (Eingehende/gesendete Anfragen & Antworten)

[6] Profil/Einstellungen
   ├─ Name, Avatar
   ├─ Standard-Status beim Start
   ├─ Push an/aus, Sound an/aus, Vibration an/aus
   └─ Abmelden
