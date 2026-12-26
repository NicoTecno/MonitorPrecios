# MonitorPrecios

> **Seguimiento de precios de productos en tiendas online con historial y alertas por Telegram.**

| | |
|---|---|
| **Tipo** | Proyecto full-stack pequeño |
| **Estado** | Funcional como prototipo. |
| **Stack** | Node.js · Express 5 · MongoDB (Mongoose) · node-cron · bot de Telegram (Telegraf) · scrapers (MercadoLibre, Tiendamia, genérico) · React 19 |

**Qué demuestra**

- Scrapers por sitio con un fallback genérico.
- Modelo de producto con historial de precios y usuarios con autenticación básica.

### Arquitectura de un vistazo

```mermaid
flowchart LR
    FE["Frontend React"] -->|"/api/productos/seguimiento"| API["Express"]
    API --> DB[("MongoDB<br/>Producto + historial")]
    CR["node-cron 09:00"] --> MT["Motor"]
    MT --> SC["Scrapers<br/>MercadoLibre · Tiendamia · genérico"]
    MT --> DB
    MT -->|"cambio de precio"| TG["Telegram"]
```

## Qué es

El usuario registra productos por URL. Un *cron* diario (09:00) consulta cada precio con el scraper correspondiente, guarda el historial en MongoDB y avisa por Telegram cuando cambia.

## Estructura

```
backend/
  server.js         API y cron
  src/motor.js      lógica de revisión de precios
  src/scrapers/     mercadolibre.js · tiendamia.js · generico.js
  src/models/       Producto.js · Usuario.js
frontend/           React (login y lista de productos)
```

## Cómo correrlo

```bash
cd backend && npm install
cp .env.example .env   # completar; NO lo subas a Git
node server.js
cd ../frontend && npm install && npm start
```

## Variables de entorno

Solo se listan los nombres; los valores van en un archivo `.env` que **nunca** se sube a Git.

- `MONGO_URI`
- `TELEGRAM_TOKEN`
- `TELEGRAM_CHAT_ID`
- `PORT` (opcional, por defecto 5000)

## Tests

Solo existe el test de plantilla de React (`App.test.js`).

## Limitaciones conocidas

- El motor contiene heurísticas fijas para corregir precios mal parseados (por ejemplo, multiplica por un valor fijo en ciertos casos); convendría moverlas a configuración.
- Los scrapers dependen del HTML de cada sitio y se rompen si cambia; revisar los términos de uso de cada tienda.
