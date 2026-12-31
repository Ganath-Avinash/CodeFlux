# CodeFlux

An early trial of running the [Digital Wellness Platform](https://github.com/Ganath-Avinash/Wellness-platform-MedTech-) in Docker. **The finished version is in that repository.**

The site itself is plain HTML, CSS and JavaScript with Firebase.

| Folder | Contents |
|---|---|
| `frontend/` | The pages, and a Dockerfile that serves them |
| `backend/` | A placeholder for Firebase tools. There is no server code |
| `infra/` | A first Docker Compose file, not finished |

```bash
cd frontend
docker build -f dockerfile -t codeflux .
docker run -p 8080:3000 codeflux     # http://localhost:8080
```

Made by [Ganath Avinash](https://github.com/Ganath-Avinash).
