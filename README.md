# Product Analyzer API

Production-ready asynchronous FastAPI service that analyzes a product image and returns structured market insights using Vision API integration.

The service accepts an image URL and returns:

* product name
* category
* estimated market price
* currency
* confidence score

---

## 🚀 Features

* Accepts image URL
* AI-powered product recognition
* Category classification
* Market price estimation
* Confidence scoring
* Async HTTP client integration
* Structured logging
* Environment-based configuration
* Docker-ready

---

## 🧱 Architecture

Layered architecture:

* `main.py` — application bootstrap
* `services/vision_client.py` — external AI integration layer
* `models.py` — response schemas (DTO)
* `config.py` — environment configuration
* `logging_config.py` — structured logging setup

Service flow:

Request → Router → Service Layer → Vision API → Response DTO

---

## 📦 Project structure

```text
product_analyzer_api/
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── logging_config.py
│   ├── main.py
│   ├── models.py
│   └── services/
│       ├── __init__.py
│       └── vision_client.py
├── vba/
│   └── AnalyzeProduct.bas
├── .env.example
├── requirements.txt
└── README.md
```

---

## ⚙️ 1) Setup

### Linux / macOS

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

### Windows (PowerShell)

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
```

Edit `.env` and set:

```
VISION_API_KEY=your_key_here
```

---

## ▶ 2) Run

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Swagger UI available at:

```
http://localhost:8000/docs
```

---

## 📥 3) Request example

```bash
curl -X POST http://localhost:8000/analyze-product \
  -H "Content-Type: application/json" \
  -d '{"image_url":"https://example.com/product.jpg"}'
```

---

## 📤 4) Response example

```json
{
  "success": true,
  "data": {
    "product_name": "Apple iPhone 14",
    "category": "Smartphones",
    "estimated_market_price": 699.0,
    "currency": "USD",
    "confidence": 0.86
  }
}
```

---

## 🐳 Docker

```bash
docker build -t product-analyzer-api .
docker run -p 8000:8000 --env-file .env product-analyzer-api
```

---

## 🔐 5) Deploy notes

* Use a process manager (systemd, Supervisor, Docker, Kubernetes).
* Store environment variables in your deployment platform secrets manager.
* Run behind Nginx or Traefik with HTTPS termination.
* Restrict `CORS_ALLOW_ORIGINS` in production.
* Add rate limiting and request validation for public endpoints.

---

## 📌 Tech Stack

* Python 3.11+
* FastAPI
* Uvicorn
* Pydantic
* HTTPX (async)
* Docker
