# Python API Pipeline Challenge

Deze repository bevat een eenvoudige FastAPI-applicatie met een Dockerfile en een GitHub Actions pipeline.

## Bestanden

- `main.py`: FastAPI app die een willekeurig percentage retourneert.
- `requirements.txt`: Python-afhankelijkheden voor de app.
- `Dockerfile`: bouwt een Docker-image op basis van `python:3.10.0-alpine`.
- `.github/workflows/workflow.yml`: CI/CD workflow met linting en Docker Hub deployment.

## Gebruik

1. Bouw de container lokaal:
   ```powershell
   docker build -t python-api-devops .
   ```
2. Run de container:
   ```powershell
   docker run -p 8000:8000 python-api-devops
   ```
3. Open in de browser:
   `http://localhost:8000`

## GitHub Actions

Workflow `CI/CD Pipeline` voert uit op `push` naar `main` of `master`.

- `test`: installeert `flake8` en controleert `main.py`.
- `delivery`: bouwt & pusht de Docker-image naar Docker Hub als `test` slaagt.

### Vereiste GitHub Secrets

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

Gebruik je eigen Docker Hub accountnaam voor `DOCKERHUB_USERNAME`.
