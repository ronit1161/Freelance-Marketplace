# AI Service Specification

> **Service Path**: `microservices/ai-service/`  
> **Source Verification Root**: `microservices/ai-service`

---

## 1. Purpose

The **AI Service** is a Python FastAPI microservice that generates structured marketplace gig listings and assists with domain AI tasks. It uses Google Gemini 2.0 Flash (`google-genai` SDK) with strict JSON schema validation, backed by an intelligent keyword heuristic fallback generator when API keys are unconfigured or quota limits are exceeded.

---

## 2. Architecture & Service Boundaries

```mermaid
graph TD
    Gateway["API Gateway (:8080)"] -->|HTTP /api/v1/ai/**| Controller["ai_controller.py (:8000)"]
    Controller --> Service["GeminiService"]
    Service -->|google-genai SDK| Gemini["Google Gemini 2.0 Flash"]
    Service -.->|Fallback on error/no key| Fallback["_generate_fallback_gig (5 Domains)"]
```

---

## 3. Endpoints Specification

Declared in [main.py](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/main.py#L60-L66) and [ai_controller.py](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/controllers/ai_controller.py#L9-L64):

| Method | Path | Role Required | Request Body / Parameters | Response Body | Code Citation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/` | Public | None | `{"message": "...", "docs": "/docs", "health": "/api/v1/ai/health"}` | [main.py:60-66](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/main.py#L60-L66) |
| `GET` | `/api/v1/ai/health` | Public | None | `HealthResponse` (`status`, `service`, `environment`) | [ai_controller.py:12-19](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/controllers/ai_controller.py#L12-L19) |
| `POST` | `/api/v1/ai/generate` | Public / Protected | `PromptRequest` (JSON) | `GigResponse` | [ai_controller.py:22-36](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/controllers/ai_controller.py#L22-L36) |
| `POST` | `/api/v1/ai/task` | Public / Protected | `TaskPromptRequest` (JSON) | `AIResponse` | [ai_controller.py:38-64](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/controllers/ai_controller.py#L38-L64) |
| `GET` | `/docs` | Public | None | OpenAPI Swagger UI | [main.py:42](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/main.py#L42) |
| `GET` | `/redoc` | Public | None | ReDoc Interactive Documentation | [main.py:43](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/main.py#L43) |

### Request and Response Models
- **`PromptRequest`** ([request.py:7-8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/models/request.py#L7-L8)):
  - `prompt` (`str`, required): The user prompt describing desired gig skills.
- **`TaskPromptRequest`** ([request.py:9-14](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/models/request.py#L9-L14)):
  - `task_type` (`str`, e.g. `'summarize'`, `'generate_proposal'`, `'skill_match'`)
  - `content` (`str`, main text to process)
  - `context` (`Dict[str, Any]`, optional parameters)
  - `system_instruction` (`str`, optional)
  - `temperature` (`float`, default `0.7`)
- **`GigResponse`** ([response.py:5-11](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/models/response.py#L5-L11)):
  - `title` (`str`, sanitized gig title)
  - `description` (`str`, detailed service description)
  - `price` (`int`, estimated price in INR)
  - `deliveryDays` (`int`, estimated delivery timeline in days)
  - `category` (`str`, matched marketplace category)
- **`AIResponse`** ([response.py:14-19](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/models/response.py#L14-L19)):
  - `success` (`bool`), `content` (`str`), `model` (`str`), `raw_response` (`Dict`), `error` (`str`)

---

## 4. Intelligent Fallback Generator

When `GEMINI_API_KEY` is absent or the Gemini API fails, `GeminiService._generate_fallback_gig` ([gemini_service.py:170-260](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/services/gemini_service.py#L170-L260)) parses keywords and generates high-quality domain listings across 5 primary fields:
1. **Video & Animation** (keywords: `video`, `edit`, `animation`, `reel`, `tiktok`)
2. **Graphics & Design** (keywords: `logo`, `design`, `ui`, `ux`, `figma`, `photoshop`)
3. **Full Stack / Web Development** (keywords: `react`, `spring boot`, `web`, `frontend`, `backend`, `website`)
4. **AI & Machine Learning** (keywords: `ai`, `python`, `data`, `ml`, `chatbot`)
5. **Writing & Translation** (keywords: `write`, `blog`, `article`, `copywriting`, `seo`)

---

## 5. Outbound Inter-Service Calls

- **Google Gemini API**: Outbound HTTPS call using `genai.Client` to `gemini-2.0-flash` with `response_schema=GigResponse` ([gemini_service.py:70-77](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/services/gemini_service.py#L70-L77)).
- **Netflix Eureka**: Optional async registration on startup via `py_eureka_client` ([main.py:18-36](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/main.py#L18-L36)).

---

## 6. Configuration & Environment Variables

Source configuration: [microservices/ai-service/app/config.py](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L6-L30):

| Variable | Default Value | Description | Citation |
| :--- | :--- | :--- | :--- |
| `HOST` | `0.0.0.0` | Uvicorn bind address | [config.py:9](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L9) |
| `PORT` | `8000` | Uvicorn listening port | [config.py:10](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L10) |
| `APP_ENV` | `development` | Application environment (`development` / `production`) | [config.py:8](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L8) |
| `EUREKA_SERVER` | `http://localhost:8761/eureka/` | Discovery server endpoint | [config.py:13](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L13) |
| `EUREKA_APP_NAME`| `AI-SERVICE` | Eureka registered application name | [config.py:14](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L14) |
| `EUREKA_INSTANCE_HOST`| `localhost` | Eureka client instance host | [config.py:15](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L15) |
| `GEMINI_API_KEY`| `""` | Google GenAI API secret key | [config.py:18](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L18) |
| `DEFAULT_MODEL` | `gemini-2.0-flash` | Default Gemini model identifier | [config.py:19](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/ai-service/app/config.py#L19) |

---

## 7. Limitations & Open Questions

1. **Docker Compose Exclusion**:
   - `ai-service` is not included in [microservices/docker-compose.yml](file:///Users/naveen/Ronit/Projects/Freelance-Marketplace/microservices/docker-compose.yml); it must be launched manually or added to the Compose file.
2. **Direct Gateway Routing**:
   - The Gateway routes `/api/v1/ai/**` to `${AI_SERVICE_URL:http://localhost:8000}` rather than Eureka `lb://AI-SERVICE`, even though `py_eureka_client` is configured in `main.py`.
