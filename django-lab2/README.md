# 🐳 Django Microservices — Docker Compose Lab 2

> **Lab Manual 2** · Django Microservices Deployment Using Docker Compose · Estimated Time: 3–4 hours

---

## 🎯 Learning Objectives

- ✅ Build two Django-based microservices
- ✅ Expose REST-style endpoints using Django
- ✅ Containerize Django applications with Docker
- ✅ Use Docker Compose to manage multiple services

---

## 📁 Project Structure

```
django-lab2/
├── docker-compose.yml              ← Manages both services
├── README.md
├── user_service/                   ← User Microservice (port 8001)
│   ├── Dockerfile
│   ├── manage.py
│   ├── requirements.txt
│   ├── userservice/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   └── users/
│       ├── views.py                ← Returns User Service JSON
│       └── urls.py
└── product_service/                ← Product Microservice (port 8002)
    ├── Dockerfile
    ├── manage.py
    ├── requirements.txt
    ├── productservice/
    │   ├── settings.py
    │   ├── urls.py
    │   └── wsgi.py
    └── products/
        ├── views.py                ← Returns Product Service JSON
        └── urls.py
```

---

## ⚙️ Requirements

| Tool | Version |
|------|---------|
| 🐳 Docker Desktop | Latest |
| 🐙 Docker Compose | v3.8+ |
| 🐍 Python | 3.10+ |
| 💻 VS Code | Recommended |

---

## ▶️ Quick Start

### Step 1 — Build and Run Both Services
```bash
docker-compose up --build
```

### Step 2 — Test the Services
Open browser and visit:

| Service | URL | Expected Response |
|---------|-----|-------------------|
| 👤 User Service | http://localhost:8001/users/ | `{"service": "User Service", "status": "running"}` |
| 📦 Product Service | http://localhost:8002/products/ | `{"service": "Product Service", "status": "running"}` |

### Step 3 — Stop Services
```bash
# Stop with Ctrl+C, then clean up:
docker-compose down
```

---

## 🔍 How It Works

### User Service — `users/views.py`
```python
from django.http import JsonResponse

def user_service(request):
    return JsonResponse({"service": "User Service", "status": "running"})
```

### Product Service — `products/views.py`
```python
from django.http import JsonResponse

def product_service(request):
    return JsonResponse({"service": "Product Service", "status": "running"})
```

### docker-compose.yml
```yaml
version: '3.8'

services:
  user-service:
    build: ./user_service
    ports:
      - "8001:8000"

  product-service:
    build: ./product_service
    ports:
      - "8002:8000"
```

---

## ✅ Expected Output

**Terminal (docker-compose up --build):**
```
user-service     | Django version 4.x, using settings 'userservice.settings'
user-service     | Starting development server at http://0.0.0.0:8000/
product-service  | Django version 4.x, using settings 'productservice.settings'
product-service  | Starting development server at http://0.0.0.0:8000/
```

**Browser — http://localhost:8001/users/:**
```json
{"service": "User Service", "status": "running"}
```

**Browser — http://localhost:8002/products/:**
```json
{"service": "Product Service", "status": "running"}
```

---

## ❓ Guide Questions & Answers

**Q1. How does Django support microservices development?**

> Django supports microservices by allowing each service to be an independent Django project with its own settings, URLs, database, and app logic. Each microservice exposes its own REST endpoints via Django's URL routing and views, and can be developed, deployed, and scaled independently. Django's lightweight `JsonResponse` makes it easy to build JSON APIs without requiring DRF for simple services. Combined with Docker, each Django app becomes a self-contained unit that can run in its own container.

---

**Q2. What advantages do containers provide for Django deployment?**

> Containers package the Django application together with its Python runtime, dependencies, and configuration into a single portable image. This eliminates environment inconsistencies — the app runs identically on a developer's laptop, a CI server, and production. Containers also start quickly, use fewer resources than VMs, and can be orchestrated at scale. Docker ensures that `pip install` dependencies are frozen inside the image, preventing version conflicts between services.

---

**Q3. How would you enable service-to-service communication?**

> Services can communicate using Docker Compose's built-in networking. By default, all services in a `docker-compose.yml` share a network, so `user-service` can call `product-service` using its service name as the hostname (e.g., `http://product-service:8000/products/`). For production, an API Gateway (like Nginx or Kong) or a service mesh (like Istio) can be used to route inter-service calls securely. HTTP clients like Python's `requests` library or `httpx` can be used inside Django views to make calls to other services.

---

**Q4. How can this setup be scaled using Kubernetes?**

> In Kubernetes, each Docker image becomes a **Deployment** with a configurable number of replica pods. A **Service** object exposes each deployment internally or externally. Kubernetes' **Horizontal Pod Autoscaler (HPA)** can automatically scale the number of pods based on CPU/memory load. An **Ingress** controller replaces Docker Compose's port mappings, routing external traffic to the correct service. ConfigMaps and Secrets replace hardcoded settings, and a Kubernetes cluster can distribute pods across multiple nodes for high availability.

---

## 🔗 References

- [Docker Compose Docs](https://docs.docker.com/compose/)
- [Django Official Docs](https://docs.djangoproject.com/)
- [Microservices with Django](https://microservices.io/)
- [Kubernetes Docs](https://kubernetes.io/docs/)

---

*Lab Manual 2 — Django Microservices Deployment Using Docker Compose*
