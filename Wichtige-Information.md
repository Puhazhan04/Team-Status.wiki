# Als Erstes müssen im Projektverzeichnis alle benötigten Pakete installiert werden.
# Dazu im Terminal folgenden Befehl ausführen:
# npm install


# Wichtiger Hinweis zur Anmeldung

Um die App nutzen zu können, müssen sich die Benutzern zuerst registrieren.
Klicken Sie dazu bitte auf „Hier registrieren“.
<img width="607" height="610" alt="image" src="https://github.com/user-attachments/assets/fa66e478-bfdc-4c2a-83f8-9fa3dfacd3ed" />

Nach der erfolgreichen Registrierung kann Sie sich jederzeit mit der registrierten E-Mail-Adresse und dem Passwort einloggen.

**Ablauf:**

Registrieren → E-Mail & Passwort eingeben

Konto wird erstellt und in Firebase gespeichert

Login → Mit derselben E-Mail & Passwort anmelden

Danach wird automatisch das Dashboard geöffnet

# Hinweis zur Team-Funktion

Nachdem sich die Benutzerin registriert und eingeloggt hat, kann sie ein neues Team erstellen.
Sobald ein Team erfolgreich erstellt wurde, erscheint unter dem Menüpunkt:

## 👥 Team-Übersicht

## Team erstellen

* Benutzer kann ein neues Team erstellen.

* Es wird automatisch ein Team-Code generiert.

* Das erstellte Team erscheint direkt unter 👥 Team-Übersicht.

## Team beitreten

* Benutzer kann mit einem vorhandenen Team-Code einem Team beitreten.

* Nach dem Beitritt erscheint das Team ebenfalls unter Team-Übersicht.

<img width="314" height="152" alt="image" src="https://github.com/user-attachments/assets/6b67c76d-dd3d-4fa7-aa4a-3ebbd9b7bc0f" />

## Team-Übersicht & Mitgliederliste

* Alle Teammitglieder werden in Echtzeit angezeigt.

* Zu jedem Mitglied sieht man:

* Name

* E-Mail

* Aktueller Status

* Statusnachricht

* Tippt man auf ein Mitglied, öffnet sich die Detailansicht.

#  Status setzen

Benutzer können ihren Status ändern:

* 🟢 Verfügbar

* 🔴 Beschäftigt

* 🟡 Abwesend

* 🔵 Im Meeting

Zusätzlich kann eingetragen werden:

* eine Statusnachricht

* ein Timer (z. B. „bis 14:30“)

## ⏱ Timer-Funktion

* Stellt der Benutzer z. B. „bis 14:30“, wird der Status automatisch zurück auf verfügbar gesetzt aber der Timer kann ma nur mit dem Handy einstellen mit dem Web geht nicht.

![WhatsApp Bild 2025-11-30 um 23 51 46_90904814](https://github.com/user-attachments/assets/f8560896-85ca-4f58-a52e-bb61d8499b5f)



## Benachrichtigungen

## Status anfragen

* Ein Benutzer kann bei einem anderen eine Status-Anfrage schicken.

* Der Empfänger bekommt:

* 🔔 Push-Benachrichtigung

* 🔴 Badge-Icon mit Anzahl ungelesener Nachrichten

## Notification lesen

* Sobald die Nachricht geöffnet wird, wird sie als „gelesen“ markiert.

* Die Badge-Zahl wird reduziert.

# Mitarbeiter-Detailansicht

* Zeigt alle Informationen des Mitarbeiters:

* Name

* E-Mail

* Status

* Statusnachricht

* Timer („bis …“)

* Die Daten aktualisieren sich in Echtzeit über Firebase.

# Profil

* Benutzer kann im Profil seine E-Mail einsehen.

* Logout-Button führt zurück zum Login.

# Logout

* Benutzer wird abgemeldet und zur Login-Seite zurückgeführt.
