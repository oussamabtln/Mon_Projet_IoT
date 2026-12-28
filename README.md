# Weather station — IoT prototype V2

> Academic project | Django, REST API and sensor-data visualization

This repository preserves a development stage of a weather-station supervision system. It focuses on collecting temperature and humidity measurements, storing them in a local database and presenting them through a web dashboard.

For the more developed supervision application with operator workflows and incident tracking, see [iot-dashboard-django](https://github.com/oussamabtln/iot-dashboard-django).

## Engineering scope

- Django application for sensor records and REST serialization.
- Measurement ingestion and latest-measurement JSON endpoints.
- Temperature and humidity graphs, a tabular history and CSV download.
- SQLite for local data storage; HTML and JavaScript for visualization.

```mermaid
flowchart LR
    S[Sensor measurements] --> A[REST API]
    A --> D[(SQLite)]
    D --> U[Dashboard]
    D --> C[CSV export]
```

## Repository structure

| Location | Contents |
| --- | --- |
| [Projet IoT/DHT](Projet%20IoT/DHT/) | Data models, API, serializers and views |
| [Projet IoT/projet](Projet%20IoT/projet/) | Django configuration |
| [Projet IoT/templates](Projet%20IoT/templates/) | Web pages |
| [Projet IoT/static/js](Projet%20IoT/static/js/) | Frontend scripts |
| [Projet IoT/requirements.txt](Projet%20IoT/requirements.txt) | Python dependencies |

## Local setup

Review the settings first, use an isolated environment, and use only a local test database.

```bash
git clone https://github.com/oussamabtln/Mon_Projet_IoT.git
cd Mon_Projet_IoT
cd 'Projet IoT'
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py check
python manage.py runserver
```

The setup is a development guide; installation and runtime behavior have not been re-verified here.

## Verification checklist

Use simulated or test measurements and compare the API response, database history, graph and CSV data. See [application routes](Projet%20IoT/DHT/urls.py) for endpoint paths. Test empty history and invalid input separately. Automated test coverage and dependency updates are future improvements.

## Project context

This is an academic prototype retained to illustrate the evolution of the IoT architecture, not a production-ready release.

Oussama Boutalount · ENSA Oujda · [Portfolio](https://github.com/oussamabtln)
