# Birdseye Invoices

Installierbare Web-App (PWA) für Rechnungen und Angebote.

Dieses Repository enthält **nur den App-Code** – keine Rechnungs-, Kunden- oder Bankdaten.
Alle Daten liegen in einer Supabase-Datenbank (Frankfurt) und sind nur nach Login mit Passwort **und** 2FA-Code abrufbar
(Row Level Security: nur der eigene Nutzer, nur mit `aal2`; Registrierung deaktiviert).
Der hier eingebettete Supabase-Schlüssel ist ein öffentlicher „publishable key“ und gibt ohne Login keinen Zugriff.
