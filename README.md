# Mini Kubernetes Notes App
This is a simple notes app built with React and Django, packaged as a mini Kubernetes project.

## Kubernetes
The repository includes Kubernetes manifests in `k8s/` for deployment, service, and namespace resources.

## Requirements
1. Python 3.9
2. Node.js
3. React
4. Docker

## Installation
1. Clone the repository
```
git clone https://github.com/LondheShubham153/django-notes-app.git
```

2. Build the app
```
docker build -t notes-app .
```

3. Run the app
```
docker run -d -p 8000:8000 notes-app:latest
```

## Nginx

Install Nginx reverse proxy to make this application available

`sudo apt-get update`
`sudo apt install nginx`