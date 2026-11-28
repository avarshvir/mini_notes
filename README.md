# Mini Notes

A simple notes application built with Python, Flask, SQLite and Docker.

## Features

- Create notes
- View notes
- Delete notes
- Persistent storage using Docker volumes

## Tech Stack

- Python
- Flask
- SQLite
- Docker

## Run with Docker

Pull the image:

```bash
docker pull arshvir/mini-notes:latest
```

Run the application:

```bash
docker run -d \
  --name mini-notes \
  -p 5000:5000 \
  -v mini-notes-data:/data \
  arshvir/mini-notes:latest
```

Open http://localhost:5000

## Stop the application

```bash
docker stop mini-notes
```

## Remove the container

```bash
docker rm mini-notes
```

Your notes remain in the Docker volume.

## License

MIT
