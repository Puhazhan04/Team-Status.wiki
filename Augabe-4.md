# Aufgabe 4: Mobile App – publizieren (iOS)

## 1. Apple Developer Account

Konto erstellen: https://developer.apple.com/

Kosten: ca. 99 CHF / Jahr

Notwendig für:

* Zertifikate

* Provisioning Profile

* Upload in App Store Connect

## 2. Expo Login
npx expo login

## 3. EAS CLI installieren
npm install -g eas-cli

## 4. Projekt konfigurieren

Im Projektordner:

eas build:configure

Dies erzeugt eine Datei eas.json mit Build-Profilen.

## Schritt 2 – iOS App konfigurieren

In app.json oder app.config.js müssen Informationen ergänzt werden:

{
  "expo": {
    "name": "Team Status",
    "slug": "team-status",
    "version": "1.0.0",
    "orientation": "portrait",
    "ios": {
      "bundleIdentifier": "ch.meinname.teamstatus",
      "supportsTablet": false
    }
  }
}


Wichtig:

* bundleIdentifier identisch mit Apple Developer Portal

* Versionsnummer gepflegt halten

## Schritt 3 – Build für iOS erstellen
## Variante A: .ipa Datei für TestFlight oder interne Tests
eas build -p ios --profile preview


Ergebnis:

team-status-preview.ipa


Diese Datei kann:

* über TestFlight getestet werden

* an Betatester gesendet werden

* auf echten iPhones installiert werden (über Apple Systeme)

## Variante B: App Store Build (Production)
eas build -p ios --profile production


Dies lädt die App automatisch nach:

* App Store Connect → TestFlight / App Store

## Schritt 4 – App in App Store Connect vorbereiten

  Auf https://appstoreconnect.apple.com/
  einloggen

 „Meine Apps“ → „Neue App“

 folgende Punkte ausfüllen:

 * App-Name

*  Sprache (z. B. Deutsch)

*  Bundle-ID (muss identisch zur App sein)

*  Kategorien

*  Altersfreigabe

 Screenshots hinzufügen (iPhone 6.5" & 5.5")

 App-Beschreibung und Icon hochladen

 Datenschutzrichtlinie angeben

## Schritt 5 – App testen (TestFlight)

Unter „TestFlight“ ist der EAS-Build bereits sichtbar

Tester hinzufügen:

* interne Tester (Team)

* externe Tester (mit Apple Prüfung)

Testversion veröffentlichen

## Schritt 6 – App zur Überprüfung einreichen

Unter App Store → „Version hinzufügen“

Metadaten eintragen

EAS-Build auswählen

„App zur Überprüfung senden“

Apple überprüft die App

Nach Freigabe → Veröffentlichung im App Store

## 4b) Paketierte Datei (.ipa) – Beschreibung

Die fertige App für iOS liegt als .ipa Datei vor.

## Wie die .ipa erzeugt wurde

EAS Build ausgeführt:

eas build -p ios --profile preview


EAS generiert automatisch:

* Zertifikate

* Provisioning Profile

Die .ipa wurde über Expo heruntergeladen.

Dateiinhalt

Die .ipa enthält:

* React Native App Bundle

* JavaScript-Bundle

* Assets (Icons, Bilder, notification.mp3)

* iOS-Plist-Konfiguration

* Apple-Signaturen

Die Datei kann:

* direkt über TestFlight verteilt werden

* für die App Store Veröffentlichung genutzt werden

