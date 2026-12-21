# Laadkosten rapportage voor Home Assistant

Een Home Assistant-integratie die de laadsessies van thuisladen uit
[evcc](https://evcc.io) leest en ze doorstuurt naar de rapportage-app. Daar
worden ze per vennootschap doorgerekend aan het geldende maximumtarief, met
een PDF en een Excel om de terugbetaling te staven.

De integratie zelf rekent niets uit. Ze doet twee dingen:

- **Lezen.** Ze vraagt evcc op je eigen netwerk naar alle laadsessies, ook die
  van vóór de installatie, en naar de meterstanden van elke laadpaal.
- **Doorsturen.** Ze stuurt nieuwe en gewijzigde sessies naar de app, beveiligd
  met een API-sleutel. Er gaat niets anders naar buiten.

## Installeren

### Via de Marketplace (Home Assistant 2026.11 en later)

1. Open **Instellingen → Marketplace**, kies **Add from link** en plak:
   `https://github.com/Make-IT-So-Agency/ha-laadkosten`
   (De Marketplace vraagt de eerste keer om je GitHub-account te koppelen.)
2. Installeer **Laadkosten rapportage** en herstart Home Assistant.

Nieuwe versies verschijnen daarna vanzelf onder **Instellingen → Updates**.

### Via HACS (oudere versies van Home Assistant)

HACS → drie puntjes rechtsboven → **Custom repositories** → plak dezelfde link,
type **Integration** → *Add*. Zoek **Laadkosten rapportage**, klik
**Download** en herstart Home Assistant.

### Instellen

**Instellingen → Apparaten en diensten → Integratie toevoegen → Laadkosten
rapportage**, en vul in:

| Veld | Wat je invult |
| --- | --- |
| Adres van evcc | Bijvoorbeeld `http://homeassistant.local:7070`. Draait evcc als add-on, dan meestal `http://a0d7b954-evcc:7070` of het IP-adres van Home Assistant met poort 7070 |
| Adres van de rapportage-app | Het webadres van de app |
| API-sleutel | De sleutel die de app verwacht voor het inlezen van sessies |

De integratie test meteen beide verbindingen en zegt het als er iets niet
klopt. Druk daarna één keer op **Nu synchroniseren**.

## Wat je in Home Assistant krijgt

- Sensoren voor de laatste synchronisatie, het aantal verstuurde en afgeronde
  sessies, en de sessies die nu lopen.
- Een knop **Nu synchroniseren** voor wie niet op de volgende ronde wil wachten.
- Diagnose-informatie zonder de API-sleutel erin.

## Een nieuwe versie uitbrengen

1. Verhoog `version` in `custom_components/laadkosten/manifest.json`
   (bijvoorbeeld van `1.1.0` naar `1.2.0`).
2. Voeg de wijziging samen in `main`.
3. De workflow **Release maken** draait de tests en maakt de release `v1.2.0`.
   Home Assistant ziet die bij de volgende controle (om de 48 uur) en biedt
   de update aan.

## Testen

```bash
python3 -m pytest tests/
```

De tests laden enkel de omzetting van evcc-sessies, dus Home Assistant hoeft
daarvoor niet geïnstalleerd te zijn. De workflow **Validatie** controleert
daarnaast of de integratie voldoet aan de regels van Home Assistant (hassfest)
en of `hacs.json` in orde is.

## Licentie

MIT, zie [LICENSE](LICENSE).
