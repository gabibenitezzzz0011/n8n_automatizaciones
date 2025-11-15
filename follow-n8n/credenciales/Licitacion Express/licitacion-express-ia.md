# Credenciales Requeridas - Licitación Express IA (v4)

**Workflow:** `workflows/inbound/WF-LicitacionExpress-IA-v4.json`  
**Entorno:** Staging (`https://api-staging.follow.com`)

---

## 🔐 Variables de Entorno

Configurar en n8n (Settings → Environment Variables):

| Variable | Descripción | Ejemplo / Valor |
|-----------|--------------|-----------------|
| `API_BASE_URL` | URL base de la API de Follow | `https://api-staging.follow.com` |
| `API_FOLLOW_KEY` | Clave de autenticación para APIs Follow | `Bearer ********` |
| `GEMINI_API_KEY` | Clave de API para Gemini 2.5 | *(Obtenida en Google AI Studio)* |
| `DB_HOST` | Host de PostgreSQL | `postgres` |
| `DB_USER` | Usuario de PostgreSQL | `follow_user` |
| `DB_PASS` | Contraseña de PostgreSQL | `********` |
| `DB_NAME` | Nombre de la base de datos | `follow_db` |
| `REDIS_HOST` | Host de Redis | `redis` |
| `REDIS_PORT` | Puerto de Redis | `6379` |
| `SESSION_TTL` | Tiempo de vida de sesión (segundos) | `1800` |
| `WHATSAPP_COMERCIAL` | Número WhatsApp del asesor comercial para derivaciones | `+5492614000000` |

---

## 🔑 Credenciales en n8n

### 1️⃣ **follow_api**
- **Tipo:** HTTP Header Auth  
- **Nombre:** `follow_api`  
- **Header Name:** `Authorization`  
- **Header Value:** `Bearer {{ $env.API_FOLLOW_KEY }}`  
- **Usado en:**  
  - `/reservas`, `/rechazos`, `/contraofertas`, `/cargas`  
  - `/asesor/derivar` *(nueva derivación comercial)*  
  - `/logs/errors`

---

### 2️⃣ **gemini_api**
- **Tipo:** HTTP Header Auth *(opcional)*  
- **Nombre:** `gemini_api`  
- **Nota:** La key se pasa en la URL (`?key={{ $env.GEMINI_API_KEY }}`)  
- **Usado en:**  
  - `Gemini Flash (Extractor)`  
  - `Gemini Pro (Generador)`  
- **Dónde obtener:** [Google AI Studio](https://makersuite.google.com/app/apikey)

---

### 3️⃣ **wlh_api**
- **Tipo:** HTTP Header Auth  
- **Nombre:** `wlh_api`  
- **Header Name:** `Authorization`  
- **Header Value:** `Bearer <token_wlh>`  
- **Usado en:**  
  - Envío de mensajes automáticos al chofer (`/whatsapp/send`)  
- **Dónde obtener:** Administrador de WhatsApp Logistic Hub (WLH)

---

### 4️⃣ **postgres_db**
- **Tipo:** Postgres  
- **Nombre:** `postgres_db`  
- **Host:** `{{ $env.DB_HOST }}`  
- **Database:** `{{ $env.DB_NAME }}`  
- **User:** `{{ $env.DB_USER }}`  
- **Password:** `{{ $env.DB_PASS }}`  
- **Port:** `5432`  
- **Usado en:**  
  - Registro de interacciones (`logs_licitacion`)  
  - Registro de derivaciones comerciales

---

## 🧠 Novedades v1

| Componente | Descripción |
|-------------|--------------|
| **Context Builder** | Nueva capa que consulta `GET /cargas/{oferta_id}` y pasa los datos reales a Gemini. Si no hay datos, marca `contexto_incompleto=true`. |
| **Derivación Comercial** | Si no hay información suficiente, el flujo envía mensaje al chofer y al número `$env.WHATSAPP_COMERCIAL` a través de `/asesor/derivar`. |
| **Switch Contexto** | Nodo que decide si responde la IA o deriva al asesor. |
| **Seguridad extendida** | Todas las llamadas internas usan `Bearer {{ $env.API_FOLLOW_KEY }}`. |
| **Staging Ready** | Configurado para `{{ $env.API_FOLLOW }}`. |

---

## ⚠️ Buenas prácticas

1. **Nunca subir valores reales de credenciales al repositorio.**  
2. Guardar los valores en el `.env` del contenedor o en las variables globales de n8n.  
3. Actualizar `$env.WHATSAPP_COMERCIAL` si cambia el número de atención comercial.  
4. Verificar conectividad con `Redis` y `Postgres` antes de ejecutar el flujo.  
5. Al pasar a producción, solo cambiar:
