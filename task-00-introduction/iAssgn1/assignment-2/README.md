# Assignment 2 - Container Communication via Docker Network

This assignment demonstrates container-networking by connecting an Nginx server with an API container on a custom Docker network.

## Files
- `index.html` - Web page with API call functionality
- `Dockerfile` - Instructions to build the Nginx container
- `nginx.conf` - Nginx configuration with proxy to API container

## Architecture
```
Host (localhost:8080) ←→ [Nginx Container] ←→ webnet ←→ [API Container]
                               (web)                   (api:5678)
```

## Commands Used

### 1. Create custom Docker network
```bash
docker network create webnet
```

### 2. Build + Run API & Web-Server
```bash
docker build -t web-server .
docker run -d --name api --network webnet hashicorp/http-echo -text="Hello from API"
docker run -d --name web --network webnet -p 8080:80 web-server
```

### 5. Test the setup
```bash
curl http://localhost:8080
curl http://localhost:8080/api
# OR be a good girl and open: `http://localhost:8080`
```

### 6. Cleanup after a good docker session
```bash
docker stop web api
docker rm web api

docker network rm webnet
docker rmi web-server
```