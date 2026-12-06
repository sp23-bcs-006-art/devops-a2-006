# Hammad Khan — Student Portfolio

A personal portfolio for Assignment 2 in the DevOps for Cloud Computing Lab course. The page introduces Hammad Khan (SP23-BCS-006), a Computer Science student.

## Open locally

Open `index.html` in a browser. Keep `style.css` in the same directory so the page can load its styles.

The portfolio uses semantic HTML and a responsive navy blue and white design.

## Run with Docker

Docker Desktop must be running in Linux container mode. From the repository root, build the image locally:

```powershell
docker build -t hammad1b/devops-a2:manual .
```

To use the published image instead, pull it from Docker Hub:

```powershell
docker pull hammad1b/devops-a2:manual
```

With host port 8080 free and the container name `page` available, start Nginx and verify the response:

```powershell
docker run -d --name page -p 8080:80 hammad1b/devops-a2:manual
docker ps --filter name=page
curl.exe -fsSI http://localhost:8080/
```

Open [the portfolio](http://localhost:8080/) in a browser. The image is available on [Docker Hub](https://hub.docker.com/r/hammad1b/devops-a2/tags).

## Webhook event notifications

GitHub sends a JSON notification to the configured webhook endpoint when a branch is pushed or a pull request is opened or updated. The GitHub webhook delivery history records the event, request payload, and endpoint response. GitHub Actions separately runs the portfolio checks and Docker build.
