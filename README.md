# MoneyHero – Handy-Prototyp 0.1

Dies ist eine erste **Web-App/PWA-Prototyp-Version** für Android. Sie enthält ein responsives Dashboard, manuelle Produkterfassung, Kategorien, Monatsübersicht und lokalen JSON-Export/Import.

## Was bereits funktioniert
- Artikel, Preis, Menge, Kategorie, Geschäft und Kaufdatum erfassen
- Summen nach Monat und Kategorie anzeigen
- Daten im Browser lokal auf dem Gerät speichern (localStorage)
- Daten als JSON exportieren und wieder importieren
- PWA-Grundgerüst mit App-Icon und Offline-Cache

## Noch nicht enthalten
- Kassenzettel-Foto-OCR
- automatische Erkennung und Korrektur von Produkten
- echte Verbrauchs-/Vorratsprognosen
- Preisvergleich und belastbare Sparhinweise
- verschlüsselte Datenbank / geräteübergreifende Synchronisierung

## Auf dem Android-Handy installieren
Eine PWA benötigt eine HTTPS-Adresse, damit Chrome sie als installierbare App anbietet. Die ZIP-Datei allein lässt sich nicht direkt als App-Icon installieren.
1. ZIP entpacken.
2. Dateien auf einen statischen HTTPS-Host hochladen (z. B. GitHub Pages).
3. Die HTTPS-Adresse in Chrome auf dem Samsung öffnen.
4. Chrome-Menü ⋮ → „App installieren“ oder „Zum Startbildschirm hinzufügen“.

Die Daten bleiben im Browserprofil auf dem Gerät. Browserdaten löschen kann sie entfernen; daher regelmäßig JSON-Backup exportieren. Für den nächsten Schritt kann ich beim Veröffentlichen auf einem HTTPS-Host helfen.

Dies ist ein Entwicklungsprototyp, noch keine fertige oder veröffentlichungsreife Finanz-App.
