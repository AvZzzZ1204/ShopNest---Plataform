# 🧱 MiniShop Infra

Este entorno contiene la *infraestructura base* del proyecto *MiniShop*, encargada de levantar los servicios principales del ecosistema.

---

## 🧩 Servicios que levanta

- 🧠 *Smart Service* → Módulo de IA y recomendaciones (usa *Redis*)
- ⚙️ *Core Service* → API principal del sistema (*FastAPI + PostgreSQL*)
- 💾 *PostgreSQL* → Base de datos del sistema
- ⚡ *Redis* → Caché y soporte de IA

Todos los servicios se comunican mediante una red interna llamada `minishop_net`.

---

## 🚀 Levantar el entorno de desarollo

``` bash
docker compose -f docker-compose.dev.yml up --build
```

Esto construirá y levantará los siguientes contenedores:

Servicio	    Puerto local	Descripción

Core Service	8000	        API principal
Smart Service	8001	        Motor de IA y recomendaciones
PostgreSQL	    interno         Base de datos interna
Redis	        interno	        Cache interno

---

## 💾 Detener servicios

```bash
docker compose -f docker-compose.dev.yml down
```

Esto detendrá y eliminará los contenedores, pero mantendrá los datos de la base de datos gracias al volumen persistente postgres_data.

---