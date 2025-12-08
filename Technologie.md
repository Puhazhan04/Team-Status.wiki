# Lösungskonzept
a) Technologie-Auswahl & Architektur

Die App wird mit React Native + Expo entwickelt und ist somit eine Hybrid-App, die auf iOS, Android und im Web funktioniert.

# Bereich | Technologie

* Frontend               ------>     React Native (Expo)   

* Navigation        ------>          expo-router


* Authentifizierung ------>          Firebase Authentication


* Echtzeit-Daten    ------>          Firebase Realtime Database




* State Management ------>           React Hooks

# App-Aufbau

1. Screens / Komponenten
1. Splash – prüft Login-Status via Firebase
1. Login / Registrierung / Passwort zurücksetzen
1. Team erstellen oder Team beitreten
1. Dashboard (Status setzen)
1. Teamübersicht
1. Mitarbeiter-Detailansicht
1. Benachrichtigungen
1. Profil & Logout

# Mobile App programmieren

Umsetzung der geplanten Funktionen

Splash Screen
* Prüft via onAuthStateChanged, ob ein Benutzer angemeldet ist
* Leitet zu Dashboard oder Login weiter

Login & Registrierung

Login
* Eingabe E-Mail & Passwort
* Fehler werden angezeigt (z. B. falsches Passwort)
* Weiterleitung → /dashboard
* Registrierung:
* Firebase erstellt neuen Benutzer
* Eintrag in /users/{uid}
* Startstatus wird gesetzt

Passwort zurücksetzen

* Eingabe der E-Mail-Adresse
* sendPasswordResetEmail()
* Rückmeldung per Alert

Team-Funktionen

Team beitreten

* Eingabe eines Teamcodes
* Überprüfung ob teams/{code} existiert
* user.teamCode wird gesetzt

Neues Team erstellen

* Eingabe Teamname
* Automatische Codegenerierung: TEAM-ABC123
* Eintrag in Firebase
* User wird automatisch Team zugeordnet

Team erscheint danach im Menüpunkt:
➡️ 👥 Team-Übersicht

# Dashboard – Status setzen

Status wählen:
* 🟢 verfügbar
* 🔴 beschäftigt
* 🔵 meeting
* 🟡 abwesend

Statusnachricht eingeben

Timer setzen („bis 14:30“)
Timer-Auswahl funktioniert nur auf dem Handy, nicht im Web

# Auto-Reset Funktion

Wenn statusUntil < Jetzt, ändert die App den Status automatisch auf Verfügbar.

# Team-Übersicht

Echtzeitliste aller Team-Mitglieder:

* Name
* E-Mail
* Status
* Nachricht
* Endzeit

Tap → zeigt Detailansicht

# Status anfragen (Benachrichtigungen)

Beim Tippen auf „Status anfragen“:

* Neuer Eintrag in /notifications/{userId}
* Badge-Zähler aktualisiert

# Benachrichtigungen

* Liste aller ungelesenen Meldungen
* Beim Öffnen → read = true
* Badge aktualisiert
* Einzeln löschen oder „Alle löschen“

# Profil & Logout

* Zeigt E-Mail
* Button: Logout → zurück zu Login


