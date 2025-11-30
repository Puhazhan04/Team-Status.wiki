# ** Aufgabe 3: Mobile App – programmieren**

## 3a) Mobile App – Funktionalität und Mockups

Die geplante App ist eine Team-Status-App, mit der Mitarbeiter*innen ihren aktuellen Arbeitsstatus („verfügbar“, „beschäftigt“, „im Meeting“ usw.) für das Team sichtbar machen können.
Die Umsetzung erfolgte mit React Native im Expo.

Verwendete Technologien

Framework: React Native mit Expo

Navigation: expo-router (Stack Navigation)

Backend / Datenbank: Firebase

Firebase Authentication (E-Mail/Passwort)

Firebase Realtime Database

Benachrichtigung/Sensorik: Vibration + Sound via expo-av

## Codeverwaltung

Projekt lokal in IntelliJ IDEA entwickelt

Plattformen: Android (APK),IOS, zusätzlich Web-Preview über Expo

# Umgesetzter Screen-Flow (Mockups → Umsetzung)
## [0] Splash / Loading

**Datei: app/index.tsx**

**Funktionen:**

App-Logo („TS“ Kreislogo) und App-Name „TEAM STATUS“ werden angezeigt.

Es wird mit onAuthStateChanged geprüft, ob ein Firebase-User eingeloggt ist.

Wenn ja → Weiterleitung auf /dashboard

Wenn nein → Weiterleitung auf /login

Entspricht dem geplanten Splash-Screen im Mockup.

## [1] Login / Registrierung

## Login-Screen

Datei: app/login.tsx + components/LoginBildschirm.tsx

Eingaben:

E-Mail

Passwort

Buttons:

„Login“ → signInWithEmailAndPassword

Link „Passwort vergessen?“ → Navigiert zu /reset

Link „Noch kein Konto? Hier registrieren“ → Navigiert zu /register

Validierung:

Leere Felder werden abgefangen und mit einer Fehlermeldung angezeigt.

Firebase-Fehler (z. B. auth/invalid-credential) werden im UI angezeigt.

## Registrierung

Datei: app/register.tsx + components/RegisterBildschirm.tsx

Eingaben:

E-Mail

Passwort

Funktion:

createUserWithEmailAndPassword

Nach erfolgreicher Registrierung wird in der Realtime Database unter users/{uid} ein User-Eintrag erstellt mit:

email

name (Teil vor dem „@“)

currentStatus: "available"

statusMessage: ""

statusUntil: null

createdAt (Timestamp)

Bei bereits registrierter E-Mail erscheint eine passende Fehlermeldung.

## [1a] Passwort zurücksetzen

Datei: app/reset.tsx + components/ResetPasswortBildschirm.tsx

Funktion:

Eingabe der E-Mail

Button „Reset-Link senden“ → sendPasswordResetEmail

Erfolgs-/Fehlermeldung via Alert

Link „Zurück zum Login“ → Navigation zurück zu /login

Entspricht dem Mockup „Passwort zurücksetzen“.

## [2] Team-Auswahl / Beitritt

Datei: app/join.tsx + components/TeamSetupBildschirm.tsx

## Modus „select“:

Auswahl zwischen:

„Team beitreten“ (wenn man einen Team-Code hat)

„Neues Team erstellen“

## Team beitreten:

Eingabe eines bestehenden Team-Codes

Überprüfung, ob teams/{code} existiert

User-Eintrag wird mit teamCode aktualisiert

## Neues Team erstellen:

Eingabe des Teamnamens

Generierung eines Codes wie TEAM-ABC123

Anlage von teams/{code} in der Realtime Database

User erhält teamCode: code

Nach erfolgreicher Aktion → Navigation zurück auf /dashboard.

## [3] Home / Status (Dashboard)

Datei: app/dashboard.tsx + components/DashboardBildschirm.tsx

Funktionen:

Begrüßung mit Usernamen

Anzeige „Aktueller Status“ mit:

Status-Label (Verfügbar/Beschäftigt/Im Meeting/Abwesend)

farbiger Punkt

optional „bis HH:MM“

optionale Status-Nachricht (Kommentar)

Status-Umschalter:

Buttons für available, busy, meeting, away

Klick speichert den Status in users/{uid} (currentStatus)

Kommentar-Feld:

TextInput für eine optionale Statusnachricht

Speichern beim Verlassen des Feldes (onBlur)

Timer „Status bis …“:

DateTimePicker (nur Uhrzeit)

Speichern als Timestamp statusUntil in der DB

Auto-Reset: Wenn statusUntil in der Vergangenheit liegt, setzt die App den Status automatisch auf „Verfügbar“ zurück.

Team-Bereich:

Wenn teamCode gesetzt:

Button „👥 Team-Übersicht“ → /team

Anzeige „Team-Code: …“

Sonst: Button „👥 Team beitreten/erstellen“ → /join

Navigation rechts oben:

🔔 Icon → /notifications (Benachrichtigungen)

👤 Icon → /profile (Profil)

Beide Icons entsprechen der Planung „Navigation unten/oben“.

## [4] Team-Übersicht

Datei: app/team.tsx + components/TeamListeBildschirm.tsx

Funktion:

Echtzeitliste aller User aus users/

Eigener User wird aus der Liste gefiltert

Suche nach Name per Textfeld

Für jedes Teammitglied:

Avatar mit Initialen

E-Mail

Status-Farbe (Punkt)

Status-Label (Verfügbar/Beschäftigt/Im Meeting/Abwesend)

optionale Statusnachricht

optionale Endzeit bis HH:MM

Interaktionen:

Tap auf einen Eintrag → Detailansicht /mitarbeiter/[id]

Button „Status anfragen“:

Erzeugt in notifications/{memberId} eine neue Notification vom Typ status_request

Vibration + Meldung „Anfrage an X wurde gesendet“

## [4a] Detailansicht Mitglied

Datei: app/mitarbeiter/[id].tsx + components/MitarbeiterBildschirm.tsx

Funktion:

Lädt users/{id} aus der Realtime Database

Zeigt Avatar, Name, E-Mail und Status inkl. Nachricht an

Button „← Zurück“ zur Teamliste

## [x] Benachrichtigungen

Datei: app/notifications.tsx

Datenquelle: notifications/{uid} aus der Realtime Database

Typen: status_request, team_invite, status_change, reminder

Darstellung:

Icon je Typ (❓, 👥, 🔄, ⏰)

Titel, Nachricht, optional „Von: …“

relative Zeit („vor 3 Min.“)

Funktionen:

Tappen auf eine Notification → read: true

Einzeln löschen (✕)

„Alle als gelesen“ / „Alle löschen“

Badge:

Auf dem 🔔-Icon im Dashboard wird die Anzahl ungelesener Benachrichtigungen angezeigt (1, 2, …, „9+“).

## Profil

Datei: app/profile.tsx

Anzeigen:

E-Mail des eingeloggten Users

Funktion:

Logout-Button → signOut(auth) und Navigation zurück auf /.