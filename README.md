# 🇵🇪 SentimentPE - Análisis de Sentimientos de Noticias Peruanas

[![CI/CD](https://github.com/tu-usuario/sentimentpe/workflows/CI%2FCD%20Pipeline/badge.svg)](https://github.com/tu-usuario/sentimentpe/actions)
[![codecov](https://codecov.io/gh/tu-usuario/sentimentpe/branch/main/graph/badge.svg)](https://codecov.io/gh/tu-usuario/sentimentpe)
[![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/downloads/)
[![Django 5.0](https://img.shields.io/badge/django-5.0-green.svg)](https://www.djangoproject.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Sistema web para análisis de sentimientos en noticias del diario peruano [El Peruano](https://elperuano.pe/), con scraping automatizado, procesamiento asíncrono y visualización interactiva.

---

## 📋 Tabla de Contenidos

- [Características](#-características)
- [Demo](#-demo)
- [Stack Tecnológico](#️-stack-tecnológico)
- [Arquitectura](#-arquitectura)
- [Instalación Local](#-instalación-local)
- [Uso](#-uso)
- [API Documentation](#-api-documentation)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Contribuir](#-contribuir)
- [Roadmap](#️-roadmap)
- [Licencia](#-licencia)

---

## ✨ Características

### Core Features

- **Análisis Individual**: Analiza sentimientos de textos en tiempo real
- **Procesamiento Batch**: Sube archivos CSV para análisis masivo
- **Web Scraping**: Scraping automatizado diario de El Peruano
- **Visualización**: Dashboards interactivos con Chart.js
- **API RESTful**: Endpoints documentados con Swagger/OpenAPI
- **Autenticación**: Sistema de usuarios con JWT
- **Procesamiento Asíncrono**: Celery para tareas en background
- **Tareas Programadas**: Celery Beat para scraping diario

### Features Técnicas

- ✅ Multi-ambiente (local, production)
- ✅ Docker Compose para desarrollo
- ✅ PostgreSQL como base de datos
- ✅ Redis para caching y Celery broker
- ✅ AWS S3 para archivos estáticos
- ✅ Nginx como reverse proxy
- ✅ SSL/HTTPS con Let's Encrypt
- ✅ CI/CD con GitHub Actions
- ✅ Testing con pytest (80%+ coverage)
- ✅ Code quality con black + flake8
- ✅ Logging estructurado
- ✅ Health check endpoints

---

## 🎥 Demo

### Screenshots

<table>
  <tr>
    <td><img src="screenshots/dashboard.png" alt="Dashboard" width="400"/></td>
    <td><img src="screenshots/analyze.png" alt="Analyze" width="400"/></td>
  </tr>
  <tr>
    <td align="center"><b>Dashboard Principal</b></td>
    <td align="center"><b>Análisis Individual</b></td>
  </tr>
</table>

### Live Demo

🔗 **URL**: https://sentimentpe.tu-dominio.com
- **Usuario**: demo@sentimentpe.com
- **Password**: demo123

---

## 🛠️ Stack Tecnológico

### Backend
- **Python 3.11**
- **Django 5.0** - Framework web
- **Django REST Framework** - API REST
- **Celery 5.3** - Tareas asíncronas
- **PostgreSQL** - Base de datos
- **Redis** - Cache y broker
- **Gunicorn** - WSGI server

### Frontend
- **HTML5 / CSS3**
- **Bootstrap 5** - UI Framework
- **JavaScript (Vanilla)** - Interactividad
- **Chart.js** - Visualización de datos
- **Axios** - HTTP client

### NLP & Data
- **NLTK** - Natural Language Toolkit
- **spaCy** - Procesamiento de lenguaje natural
- **VADER** - Sentiment analysis
- **Beautiful Soup** - Web scraping
- **Pandas** - Procesamiento de datos

### DevOps
- **Docker & Docker Compose**
- **Nginx** - Reverse proxy
- **GitHub Actions** - CI/CD
- **AWS EC2** - Servidor
- **AWS RDS** - PostgreSQL gestionado
- **AWS S3** - Almacenamiento
- **Let's Encrypt** - Certificados SSL

---

## 🏗️ Arquitectura
```
┌─────────────┐
│   Usuario   │
└──────┬──────┘
       │
       ▼
┌─────────────────┐
│     Nginx       │ (Reverse Proxy + SSL)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Django + DRF   │ (Web Application)
└─────┬─────┬─────┘
      │     │
      │     ▼
      │  ┌──────────┐
      │  │  Celery  │ (Async Tasks)
      │  └─────┬────┘
      │        │
      ▼        ▼
  ┌──────┐  ┌──────┐
  │ Post │  │Redis │
  │ greSQL│  └──────┘
  └──────┘
      │
      ▼
  ┌──────┐
  │  S3  │ (Static/Media)
  └──────┘
```

---

## 🚀 Instalación Local

### Requisitos Previos

- Docker & Docker Compose
- Git
- Python 3.11+ (opcional, para desarrollo sin Docker)

### Pasos de Instalación
```bash
# 1. Clonar repositorio
git clone https://github.com/tu-usuario/sentimentpe.git
cd sentimentpe

# 2. Copiar variables de entorno
cp .env.example .env

# 3. Configurar variables en .env
# Editar .env con tus configuraciones

# 4. Levantar servicios con Docker
docker-compose up -d --build

# 5. Ejecutar migraciones
docker-compose exec web python manage.py migrate

# 6. Crear superusuario
docker-compose exec web python manage.py createsuperuser

# 7. Cargar datos de prueba (opcional)
docker-compose exec web python manage.py loaddata initial_data.json

# 8. Acceder a la aplicación
# http://localhost:8000
```

### Servicios Disponibles

- **Web Application**: http://localhost:8000
- **Admin Panel**: http://localhost:8000/admin
- **API Docs**: http://localhost:8000/api/docs
- **Flower (Celery Monitor)**: http://localhost:5555

---

## 📖 Uso

### Análisis Individual

1. Ir a **Analizar** en el menú
2. Ingresar o pegar texto
3. Click en **Analizar**
4. Ver resultados: sentimiento, confianza, keywords

### Análisis por Lotes

1. Preparar archivo CSV con columna `text`
2. Ir a **Batch** en el menú
3. Subir archivo CSV
4. Monitorear progreso en tiempo real
5. Descargar resultados en Excel

### API Usage
```python
import requests

# Login
response = requests.post('https://api.sentimentpe.com/api/auth/login/', {
    'username': 'usuario',
    'password': 'password'
})
token = response.json()['token']

# Análisis rápido
headers = {'Authorization': f'Token {token}'}
response = requests.post(
    'https://api.sentimentpe.com/api/analysis/quick_analyze/',
    json={'text': 'Este es un texto de prueba'},
    headers=headers
)

print(response.json())
# {
#     'sentiment': 'positive',
#     'confidence': 0.85,
#     'keywords': ['texto', 'prueba'],
#     ...
# }
```

---

## 📚 API Documentation

API completa documentada con Swagger/OpenAPI:

🔗 **Docs**: https://sentimentpe.tu-dominio.com/api/docs

### Endpoints Principales

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/auth/login/` | Autenticación |
| POST | `/api/analysis/quick_analyze/` | Análisis rápido |
| GET | `/api/analysis/` | Listar análisis |
| POST | `/api/batch-analysis/upload_csv/` | Upload CSV |
| GET | `/api/batch-analysis/{id}/status/` | Estado del batch |
| GET | `/api/scraped-articles/` | Artículos scrapeados |

---

## 🧪 Testing
```bash
# Ejecutar todos los tests
docker-compose exec web pytest

# Con coverage
docker-compose exec web pytest --cov=apps --cov-report=html

# Tests específicos
docker-compose exec web pytest tests/test_analyzer.py

# Ver reporte de coverage
open htmlcov/index.html
```

### Coverage Actual
```
apps/analysis/      95%
apps/scraper/       92%
apps/dashboard/     88%
apps/api/           90%
─────────────────────────
TOTAL               91%
```

---

## 🚢 Deployment

### Deployment en AWS (Producción)

Ver guía completa: [DEPLOYMENT.md](DEPLOYMENT.md)

**Resumen:**
```bash
# 1. Preparar servidor EC2
ssh -i key.pem ubuntu@[EC2_IP]

# 2. Clonar repositorio
git clone https://github.com/tu-usuario/sentimentpe.git
cd sentimentpe

# 3. Configurar .env.production
cp .env.example .env.production
nano .env.production

# 4. Deploy con Docker Compose
docker-compose -f docker-compose.prod.yml up -d --build

# 5. Migrations
docker-compose -f docker-compose.prod.yml exec web python manage.py migrate

# 6. Collect static
docker-compose -f docker-compose.prod.yml exec web python manage.py collectstatic --noinput

# 7. Configurar SSL
sudo certbot --nginx -d tu-dominio.com
```

---

## 🤝 Contribuir

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea tu feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push al branch (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### Guidelines

- Seguir PEP 8
- Agregar tests para nuevas features
- Actualizar documentación
- Mantener coverage >80%

---

## 🗺️ Roadmap

### v1.0 (Actual)
- [x] Análisis de sentimientos básico
- [x] Web scraping de El Peruano
- [x] Dashboard interactivo
- [x] API REST
- [x] Deployment en AWS

### v1.1 (Próximo)
- [ ] WebSockets para updates en tiempo real
- [ ] Análisis de tendencias históricas
- [ ] Comparación entre medios
- [ ] Export PDF de reportes
- [ ] Mobile app (React Native)

### v2.0 (Futuro)
- [ ] Machine Learning personalizado
- [ ] Análisis de redes sociales
- [ ] Predicciones de tendencias
- [ ] Multi-idioma
- [ ] API pública

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver [LICENSE.md](LICENSE.md) para detalles.

---

## 👤 Autor

**Tu Nombre**

- GitHub: [@Sublian](https://github.com/Sublian)
