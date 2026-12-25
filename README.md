# Nexus Infinity Builder

Scheletro Python 3.11+ per studiare la costruzione di agenti AI con policy, approvazioni, audit e persistenza. Include una skill di progettazione e un'implementazione dimostrativa; non è lo stesso progetto di `nexus-infinity-real`.

## Cosa contiene

- [SKILL.md](SKILL.md) — obiettivi e metodo di lavoro.
- [nexus_infinity/core.py](nexus_infinity/core.py) — orchestratore, policy, repository in memoria e provider mock deterministico.
- [nexus_infinity/api.py](nexus_infinity/api.py) — API FastAPI dimostrativa.
- [nexus_infinity/postgres.py](nexus_infinity/postgres.py) e [migrations/](migrations/) — adapter PostgreSQL e schema iniziale.
- [tests/](tests/) — test del core e dell'adapter PostgreSQL.
- [references/methodology.md](references/methodology.md), [scripts/](scripts/) e [templates/](templates/) — materiale di riferimento e scaffolding.

## Avvio in un ambiente locale di prova

```bash
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell, in alternativa:
# .venv\Scripts\Activate.ps1

python -m pip install -e ".[dev]"
python -m uvicorn nexus_infinity.api:app --host 127.0.0.1 --port 8000
```

L'API dimostrativa risponde su `http://127.0.0.1:8000/docs` (documentazione OpenAPI). Usa un ambiente isolato e dati sintetici. Il provider dell'orchestratore è mock: non esegue inferenza Groq; il servizio predefinito usa il repository in memoria, non PostgreSQL.

## Verifica

```bash
python -m pytest -m "not integration"
```

Il test di integrazione PostgreSQL richiede un database locale di prova separato, configurato tramite `NEXUS_TEST_DATABASE_URL`, e modifica i dati al suo interno:

```bash
python -m pytest -m integration
```

I due comandi sono derivati da [pyproject.toml](pyproject.toml) e dai test presenti; non sono stati eseguiti durante questa revisione.

## Limiti

La persistenza dell'API tramite PostgreSQL, gli adapter per inferenza reale, i controlli estesi di concorrenza e il recupero dopo errori sono ancora da validare come sistema integrato. La configurazione dimostrativa di sicurezza non è adeguata per un servizio esposto in rete. Non pubblicare l'API o affidarle dati reali prima di una revisione e dei relativi test. Non inserire chiavi e credenziali reali nei file del repository.
