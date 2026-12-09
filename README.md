# API testing con Playwright y TypeScript

[![Playwright API Tests](https://github.com/maller993/playwright-api-testing/actions/workflows/playwright.yml/badge.svg)](https://github.com/maller993/playwright-api-testing/actions)

**María Aller** · QA Automation Engineer (SR) · [LinkedIn](https://www.linkedin.com/in/maria-aller/) · [aller.maru@gmail.com](mailto:aller.maru@gmail.com)

## Sobre este proyecto

Proyecto de automatización de pruebas de APIs REST, construido con **Playwright + TypeScript**.
Cubre el ciclo CRUD completo del recurso `/users` contra [JSONPlaceholder](https://jsonplaceholder.typicode.com/), incluyendo casos felices, flujos negativos y validación de esquemas de respuesta.

El foco está en escribir tests mantenibles, con helpers reutilizables y una estructura que escala.

## Stack

| Herramienta | Rol |
| --- | --- |
| Playwright | Framework de automatización (API testing) |
| TypeScript | Tipado estático y mejor DX |
| Node.js | Entorno de ejecución |
| JSONPlaceholder | API pública de pruebas |
| GitHub Actions | Integración continua |

## Casos de prueba

### GET /users

| ID | Escenario | Status esperado |
| --- | --- | --- |
| CP001 | Obtener lista completa y validar estructura del array | 200 |
| CP002 | Obtener usuario por ID válido | 200 |
| CP003 | Solicitar usuario con ID inexistente | 404 |

### POST /users

| ID | Escenario | Status esperado |
| --- | --- | --- |
| CP001 | Crear usuario con todos los campos válidos | 201 |
| CP002 | Crear usuario omitiendo campo `name` | 201 |
| CP003 | Crear usuario con body vacío (caso borde) | 201 |

### PUT /users/{id}

| ID | Escenario | Status esperado |
| --- | --- | --- |
| CP001 | Actualizar usuario existente con datos válidos | 200 |
| CP002 | Intentar actualizar usuario inexistente | OMITIDO: el mock no responde de forma consistente |

### DELETE /users/{id}

| ID | Escenario | Status esperado |
| --- | --- | --- |
| CP001 | Eliminar usuario existente | 200 |
| CP002 | Intentar eliminar usuario inexistente | 200 |

> JSONPlaceholder simula las escrituras sin persistir nada, por eso eliminar un recurso inexistente también devuelve 200. Se documenta el comportamiento real del mock, no el esperado en una API productiva.

## Estructura

```
playwright-api-testing/
├── helpers/
│   └── api-helper.ts        # Cliente HTTP reutilizable (baseURL, headers, auth)
├── tests/
│   └── api/
│       └── Users/
│           ├── get-users.api.spec.ts
│           ├── post-users.api.spec.ts
│           ├── put-users.api.spec.ts
│           └── delete-users.api.spec.ts
├── .github/workflows/playwright.yml   # CI
├── .env.example
├── playwright.config.ts
└── tsconfig.json
```

## Cómo correrlo

```bash
# 1. Clonar e instalar
git clone https://github.com/maller993/playwright-api-testing.git
cd playwright-api-testing
npm install

# 2. Variables de entorno
cp .env.example .env

# 3. Correr todos los tests
npx playwright test

# 4. Correr un archivo específico
npx playwright test tests/api/Users/get-users.api.spec.ts

# 5. Ver el reporte HTML
npx playwright show-report
```

### Integración continua

Los tests se ejecutan automáticamente en cada push mediante GitHub Actions, para detectar errores de forma temprana. Podés ver el estado del pipeline en la [pestaña Actions](https://github.com/maller993/playwright-api-testing/actions).

## Decisiones de diseño

- **`api-helper.ts`** centraliza la configuración HTTP para evitar repetir baseURL, headers y manejo de errores en cada test.
- **Tests organizados por recurso + verbo HTTP**, lo que facilita la navegación y el mantenimiento a medida que crece la suite.
- **Variables de entorno** para la configuración sensible (base URL, credenciales), pensando en la integración con CI/CD.
- **Happy path y casos negativos o de borde en cada spec**, porque los bugs críticos suelen vivir ahí.

## Otros proyectos

- [playwright-2fa-e2e](https://github.com/maller993/playwright-2fa-e2e): E2E web de un login con 2FA por email, leyendo el código desde un buzón real (Mailpit).
- [maestro-auxio-e2e](https://github.com/maller993/maestro-auxio-e2e): E2E Android con Maestro sobre Auxio, un reproductor de música open source.

