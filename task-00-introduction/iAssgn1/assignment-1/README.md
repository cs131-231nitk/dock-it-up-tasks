# Assignment 1 - Personalized Web Server Container

This assignment demonstrates building and running a custom Dockerized static website using Nginx.

## Files
- `index.html` - Custom HTML page with personal information
- `Dockerfile` - Instructions to build the container image

## Commands Used

### 1. Build the Docker image
```bash
docker build -t stupid-site .
```
### 2. Run the container on port 7070
```bash
docker run -d --name idkAssgn1 -p 7070:80 stupid-site
```

### 3. Test with `curl` or browser
```bash
# Browse: `http://localhost:7070` in your system if you're not lazy
# OR:
curl http://localhost:7070
```

### 4. Stop the container & clean
```bash
docker stop idkAssgn1
# If you want, remove the image you built
docker rmi stupid-site
```