# Bienvenido a la Wiki del Proyecto!

## Descripción del Proyecto

### Conexia

Conexia es una plataforma web interna B2B desarrollada para una firma de 
abogados y consultoría con múltiples verticales de negocio. Centraliza y 
automatiza la gestión financiera, documental y administrativa que 
anteriormente se manejaba de forma dispersa en hojas de cálculo.

### Verticales

- **Cole&Co** — Operaciones internas de la firma
- **Family Office** — Gestión de empresas clientes y sus documentos financieros

### Funcionalidades principales

- Autenticación segura con JWT y control de acceso basado en roles (RBAC)
- Gestión de empresas clientes con CRUD completo
- Carga, clasificación y descarga de balances financieros por empresa, año y mes
- Almacenamiento de documentos en la nube (AWS S3)
- Sistema cerrado sin registro público — los usuarios son creados por administradores

### Stack tecnológico

| Capa | Tecnología |
|------|------------|
| Backend | Python 3.11, FastAPI, SQLAlchemy, Alembic |
| Base de datos | PostgreSQL |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS |
| Almacenamiento | AWS S3 |
| CI/CD | GitHub Actions |

### Arquitectura

El sistema sigue un patrón de **Monolito Modular**, con separación clara 
entre los módulos de autenticación (`auth`) y las verticales de negocio 
(`family_office`). Esta decisión prioriza la simplicidad y mantenibilidad 
sobre la complejidad operacional de una arquitectura de microservicios.

### Repositorio

El código fuente está organizado en dos directorios principales:

- `backend/` — API REST construida con FastAPI
- `frontend/` — Interfaz de usuario construida con React

## Documentación Principal
* [Sprint 0](Sprint-0)
* [Sprint 1](Sprint-1)
* [Sprint 2](Sprint-2)
