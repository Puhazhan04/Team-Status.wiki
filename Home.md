# **1 Aufgabe 1: Mobile App – Anforderungen und Planung**
## a)
## Erstellen Sie die Planung einer mobile App nach einer eigenen Idee, dazu erstellen sie geeignete Screen Skizzen ihrer Idee auf Papier in einer Art Storyboard in welchem Sie den Ablauf der Screen-Folgen darstellen. Sie listen alle Funktionalitäten auf!Erstellen Sie die Planung einer mobile App nach einer eigenen Idee, dazu erstellen sie geeignete Screen Skizzen ihrer Idee auf Papier in einer Art Storyboard in welchem Sie den Ablauf der Screen-Folgen darstellen. Sie listen alle Funktionalitäten auf!

## Projektplanung – Mobile App „Team Status“
1. Idee & Ziel

In einer Firma sollen Mitarbeitende ihren Verfügbarkeitsstatus für Meetings mit einem Tipp setzen: Verfügbar, Beschäftigt (z. B. in Sitzung) oder Abwesend. Kollegen oder Kolleginnen sehen den Status in Echtzeit.

Lokale/Push-Benachrichtigungen (Ton/Banner)

Haptisches Feedback/Vibration beim Statuswechsel

## Storyboard
<img width="1600" height="2400" alt="team_status_storyboard_text" src="https://github.com/user-attachments/assets/5b61984e-c044-4bfa-8ba6-e623119a4f49" />

# c)
# Erstellen Sie hier einen Testplan (Anwendungsfälle als Testfälle) in dem ersichtlich ist wie Sie die App am Ende testen werden!
<img width="1600" height="727" alt="testplan_kurz" src="https://github.com/user-attachments/assets/b37273e8-c9fa-4f4d-a867-6d4905c2d582" />

# 2 Aufgabe 2: Mobile App – Lösungskonzept erarbeiten
## a)
## Beschreiben Sie kurz wie sie die Mobile App entwickeln werden, mit welchem Framework und was für ein Typ der Mobilen App es sein wird (native App, Hybrid, WebApp). Der aufbau und die wichtigsten Komponenten werden hier beschrieben.

Framework: React Native (Expo)

Wichtige Komponenten:

* Screens
* Splash (Session check)
* Login/Registrierung (Passwort zurücksetzen)
* Team wählen/beitreten (Team-Code, Team erstellen)
* Home/Status (Toggle Verfügbar/Beschäftigt/Meeting, Kommentar, „bis…“-Timer)
* Team-Übersicht (Echtzeitliste, Tippen → Detail)
* Benachrichtigungen (eingehend/gesendet)
* Profil/Einstellungen (Name/Avatar, Push an/aus, Sound an/aus, Vibration an/aus, Logout)
* Vibration/Haptics (bei eingehender Status-Anfrage)
* Kurzer Sound (Benachrichtigungston)

Auth & Storage
* Firebase Auth (Email/Passwort)
* Cloud Firestore (Status in Subcollection; Realtime-Listener für Team-Übersicht)

## b)
## Beschreiben Sie genau welche Elemente und wie Sie die Aktoren/Sensoren, die persistente speicherung, die Authentifizierung oder das Lokal Storage benutzen werden!

Vibration (Haptik)
* Wird ausgelöst, wenn ein Benutzer eine Status-Anfrage von einem Teammitglied erhält.
→ Dadurch bekommt der Nutzer ein taktiles Feedback.

Benachrichtigungston (Sound)
* Beim Empfangen einer Team-Benachrichtigung wird ein kurzer Ton abgespielt.
→ Dadurch wird der Nutzer akustisch informiert.

Persistente Speicherung: Firebase Firestore
* Der aktuelle Status jedes Benutzers (z. B. „Verfügbar“ oder „Beschäftigt“) sowie Kommentare und Teamdaten werden in Firestore gespeichert.
→ So können alle Teammitglieder den Status in Echtzeit sehen.

Authentifizierung: Firebase Authentication
* Die Anmeldung erfolgt über E-Mail und Passwort.
* Der Nutzer erhält nach der Anmeldung eine eindeutige UID, die zur Zuordnung seiner Daten in Firestore verwendet wird.
