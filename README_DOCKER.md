# Steps to Run Flask Docker Application

## Step 1 — Build the Docker Image
```
docker build -t flask-docker-app .
```

## Step 2 — Run the Docker Container
```
docker run -p 5000:5000 flask-docker-app
```

If port 5000 is busy:
```
docker run -p 5050:5000 flask-docker-app
```

## Step 3 — Open the Application in Browser
Visit:
```
http://localhost:5000
```
or
```
http://localhost:5050
```

## Step 4 — Pull Image from Docker Hub (Optional)
```
docker pull santosh7777/flask-docker-app:latest
docker run -p 5050:5000 santosh7777/flask-docker-app:latest
```

## Step 5 — Rebuild After Code Changes
```
docker build -t flask-docker-app .
```

## Step 6 — Stop Container
Press:
```
CTRL + C
```
