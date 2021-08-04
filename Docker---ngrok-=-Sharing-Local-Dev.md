## Docker + ngrok = Sharing Local Dev

Let's say you want to show someone a web app you are working on. You could build the app and deploy somewhere, or you could show them your local development build using this guide below.

### Prerequisites

- Docker Engine / Docker Desktop
- A Dockerized project (guide coming soon)
- 5 Minutes to follow:

#### create a docker network to communicate between containers

```
docker network create shared_network
```

#### run server inside docker container on localhost port 5000

```
docker run -d -p 5000:5000 --name server_container_name server_image
```

#### run ngrok inside docker container on localhost port 4040

```
docker run -d -p 4040:4040 --name ngrok_container_name wernight/ngrok ngrok http server_container_name:5000
```

#### connect docker containers to network created earlier

```
docker network connect shared_network server_container_name

docker network connect shared_network ngrok_container_name
```

#### access server from any internet connected device via ngrok uri provided by the ngrok container

```
open http://6e84e61e3103.ngrok.io/
```
