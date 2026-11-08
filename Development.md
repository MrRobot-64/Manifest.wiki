# Development

- Private registries are not supported (unknown with reason).
- A login is required (see [Login and Security](Login-and-Security)).
- Tests: `pip install pytest && pytest tests`
- Dev run: `PORTAINER_URL=... PORTAINER_API_TOKEN=... uvicorn app.main:app --port 8080`
