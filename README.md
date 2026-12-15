# Club Deportivo — Backend API (`Backend-TP-DSW`)

API REST para la gestión integral de socios, deportes, historial de precios, cuota social base, dictados de cursos, inscripciones, facturación mensual y cobros online mediante **Mercado Pago (Checkout Pro)**[cite: 2, 10].

Trabajo Práctico de la cátedra **Desarrollo de Software (DSW)** — UTN FRRo.

## Integrantes

* **52618** — Cosimo, Ivo[cite: 2]
* **53246** — Ulla, Lucas[cite: 2]

## Stack Tecnológico

* **Runtime & Framework:** Node.js + Express 5 + TypeScript (ESM)[cite: 10]
* **Base de Datos & ORM:** MySQL 8 + MikroORM 7[cite: 10]
* **Autenticación & Seguridad:** JWT (`jsonwebtoken`) + `bcrypt` + Control de acceso por roles (`Admin` / `Socio`)[cite: 10]
* **Pagos:** SDK oficial de Mercado Pago (`mercadopago`) — Checkout Pro + Webhooks[cite: 10, 11]
* **Testing:** Vitest + Supertest (tests unitarios y de integración)[cite: 13]

## Despliegue en Producción 
Actualizado el 14/12/2026

* **Aplicación Web (Vercel):** `https://frontend-tp-dsw.vercel.app`
* **API Backend (Render):** `https://backend-tp-dsw.onrender.com`
* **Repositorio Frontend:** [LucasUlla/Frontend-TP-DSW](https://github.com/LucasUlla/Frontend-TP-DSW)[cite: 2]

## Inicio Rápido (Entorno Local)

```bash
# Instalar dependencias
pnpm install

# Configurar variables de entorno
Ver en Guia de Instalacion Local (Install.md)

# Levantar servidor en modo desarrollo
pnpm start:dev

# Ejecutar suite de tests automatizados
pnpm test
```[cite: 11, 13]

## Documentación

Toda la documentación técnica, funcional y de seguimiento del proyecto se encuentra centralizada en el directorio `docs/`:

* **[Índice General de Documentación (`docs/README.md`)](./docs/README.md)**[cite: 1]
* [Propuesta y Modelo de Datos (`docs/Proposal.md`)](./docs/Proposal.md)
* [Instrucciones de Instalación Local (`docs/INSTALL.md`)](./docs/Install.md)
* [Guía de Despliegue (`docs/DEPLOY_GUIDE.md`)](./docs/DeployGuide.md)
* [Documentación de la API REST (`docs/API.md`)](./docs/API.md)[cite: 10]
* [Implementación de Mercado Pago (`docs/MERCADOPAGO_IMPLEMENTACION.md`)](./docs/MercadoPagoImplementacion.md)[cite: 11]
* [Testing Automatizado — Backend (`docs/testing_automatizado_backend.md`)](./docs/testing_automatizado_backend.md)[cite: 13]