# Energie Dashboard op de Synology NAS

Het eindwerk draait als container **dot11-energie** op de NAS, net zoals de boodschappen- en todo-app.
Adres: **http://192.168.1.170:8012** – het keukenscherm opent het via de tegel ⚡ Energie.

Toegevoegd voor de NAS (de eindwerkcode zelf is niet gewijzigd):

| Bestand | Waarvoor |
|---|---|
| `Dockerfile` | Python 3.12 + bibliotheken + Gunicorn (1 worker, zodat de APScheduler maar één keer per minuut opslaat) |
| `docker-compose.yml` | poort 8012, tijdzone Brussel, map `data/` en `.env` van de NAS |
| `.dockerignore` | `.venv`, `.git`, `data/` en `.env` niet in het image |

## Eerste keer

1. **Map maken** op de NAS: `\\192.168.1.170\docker\energie`
2. **Kopiëren** (Opdrachtprompt) – `data\` gaat WEL mee (je metingen en de Fluvius-historiek), `.env` ook:
   ```bat
   robocopy C:\code\Odisee\LLL-BartBrondeel-2526\LLL-BartBrondeel-Eindwerk-2526 \\192.168.1.170\docker\energie /E /R:2 /W:2 /XD .venv .git .idea __pycache__ /XF *.pyc
   ```
3. **Container Manager** → **Project** → **Maken**
   - Projectnaam: `energie`
   - Pad: `/docker/energie`
   - Bron: *Bestaand docker-compose.yml gebruiken* → **Volgende** → **Klaar**. Het bouwen duurt een paar minuten (pandas, numpy).
4. **Testen**: http://192.168.1.170:8012

## Bijwerken na een wijziging

Robocopy opnieuw, dan in Container Manager: project **energie** → **Stoppen** → **Opruimen** →
bij *Image* `dot11-energie` verwijderen → **Bouwen**. De map `data/` blijft staan.

## Problemen

| Probleem | Oplossing |
|---|---|
| Dashboard toont "simulatie" | De NAS bereikt de HomeWizard niet. Klopt `HOMEWIZARD_IP` in `\\192.168.1.170\docker\energie\.env`? Staat de meter op het IoT-netwerk, dan moet UniFi verkeer van de NAS naar dat IP toelaten. |
| Container stopt meteen | Container Manager → Container → `dot11-energie` → **Logboek** |
| Geen prijzen voor morgen | Normaal vóór ±13:00: ENTSO-E publiceert de DAY AHEAD-prijzen pas dan. |
