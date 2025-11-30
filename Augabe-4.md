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

