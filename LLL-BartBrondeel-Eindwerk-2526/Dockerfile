# =============================================================================
# Dockerfile – het Energie Dashboard (eindwerk) als container op de Synology NAS
#
# De eindwerkcode zelf blijft ongewijzigd. Enkel dit bestand, docker-compose.yml
# en .dockerignore zijn erbij gekomen (zie NAS.md).
# =============================================================================

# Python 3.12: pandas 3 en numpy 2.4 vragen minstens 3.11.
FROM python:3.12-slim

# Belgische tijd: belangrijk voor piek/dal, "vandaag" en de DAY AHEAD-prijzen.
ENV TZ=Europe/Brussels \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

WORKDIR /app

# Eerst enkel de bibliotheken: zo hergebruikt Docker deze laag als enkel je code wijzigt.
# Gunicorn = de productie-webserver (in plaats van 'python app.py', dat enkel voor je pc is).
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt gunicorn

# Daarna de code (data/ en .env komen NIET in het image: zie .dockerignore en docker-compose.yml)
COPY . .

# data/ moet bestaan vóór app.py start: de logging schrijft naar data/dashboard.log
RUN mkdir -p data

EXPOSE 5000

# --workers 1: BELANGRIJK. Elke worker start zijn eigen APScheduler; met 2 workers
#              zou elke meting dubbel in measurements.csv komen.
# --threads 4: wel meerdere verzoeken tegelijk (de grafieken laden parallel).
# --timeout 120: de ENTSO-E API probeert opnieuw bij een fout; geef hem de tijd.
CMD ["gunicorn", "--workers", "1", "--threads", "4", "--timeout", "120", \
     "--bind", "0.0.0.0:5000", "--access-logfile", "-", "app:app"]
