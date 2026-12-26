# Ticket to Ride puntenteller

Puntenteller voor alle versies van Ticket to Ride: basisspellen, stadsspellen, kaartcollecties en First Journey.

## Android-app downloaden

Ga naar **Releases** (rechts op de repo-pagina), download `ttr-puntenteller.apk` op je telefoon en open het. Sta "installeren uit onbekende bronnen" toe als Android daarom vraagt. Een nieuwe versie installeer je over de oude heen; je spellen blijven bewaard.

Bij elke push naar `main` bouwt GitHub Actions automatisch een nieuwe ondertekende APK (`.github/workflows/android.yml`). De ondertekensleutel staat in de repo-secrets `ANDROID_KEYSTORE` en `ANDROID_KEY_PASSWORD`; verwijder die niet, anders kan een nieuwe versie niet over de oude heen worden geïnstalleerd.

## Wat erin zit

- Europa: volledig bord (47 steden, 90 verbindingen, 46 kaartjes). Routes aantikken; kaartjes (ook via stations) en Europese Express worden automatisch berekend.
- Andere versies: telling per routelengte, bonussen en speciale punten per versie.
- Versiekeuze bij de start, regels per versie, tab Vragen met zoekfilter, uitslag met analyse, historie, licht/donker, live scorebord.
- Alleen in de claude.ai-versie: foto-herkenning van versie en bord, camera die meekijkt voor een geschatte tussenstand, live meekijken op een tweede telefoon.

## Bijwerken

Pas `index.html` aan, verhoog `APP` en vul `LOG` aan, commit en push. De APK wordt dan vanzelf opnieuw gebouwd.

Routes en kaartjes van Europa: gebaseerd op de crate `ticket2ride` 0.3.1 (Apache-2.0).
Onofficiële fan-tool, niet verbonden aan de uitgever van het spel.
