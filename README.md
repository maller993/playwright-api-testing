# API testing con Playwright

[![Playwright API Tests](https://github.com/maller993/playwright-api-testing/actions/workflows/playwright.yml/badge.svg)](https://github.com/maller993/playwright-api-testing/actions)

**María Aller** · QA Automation Engineer (SR)
QA enfocada en testing de APIs y automatización mobile, con experiencia en diseño de estrategias de testing y detección de bugs críticos.

[LinkedIn](https://www.linkedin.com/in/maria-aller/) · aller.maru@gmail.com

---

## Sobre este proyecto

Portfolio de automatización de pruebas de APIs REST, construido con **Playwright + TypeScript**.  
Cubre el ciclo CRUD completo del recurso `/users` contra [JSONPlaceholder](https://jsonplaceholder.typicode.com/), incluyendo casos felices, flujos negativos y validación de esquemas de respuesta.

El foco está en escribir tests mantenibles, con helpers reutilizables y una estructura que escala.

---

## Stack

| Herramienta | Rol |
|---|---|
| Playwright | Framework de automatización (API testing) |
| TypeScript | Tipado estático y mejor DX |
| Node.js | Entorno de ejecución |
| JSONPlaceholder | API pública de pruebas |

---

## Estructura del proyecto

```
mi-portfolio-qa/
├── helpers/
│   └── api-helper.ts        # Cliente HTTP reutilizable (baseURL, headers, auth)
├── tests/
│   └── api/
│       └── Users/
│           ├── get-users.api.spec.ts
│           ├── post-users.api.spec.ts
│           ├── put-users.api.spec.ts
│           └── delete-users.api.spec.ts
├── .env.example
├── playwright.config.ts
└── tsconfig.json
```
---

## 🚀 CI/CD

Los tests se ejecutan automáticamente en cada push mediante GitHub Actions, permitiendo detectar errores de forma temprana y asegurar la estabilidad de la API.

Podés ver el estado actual del pipeline acá:

[![Playwright API Tests](https://github.com/maller993/playwright-api-testing/actions/workflows/playwright.yml/badge.svg)](https://github.com/maller993/playwright-api-testing/actions)

---

## Instalación y ejecución

```bash
# 1. Clonar e instalar
git clone https://github.com/maller993/mi-portfolio-qa.git
cd mi-portfolio-qa
npm install

# 2. Variables de entorno
cp .env.example .env

# 3. Correr todos los tests
npx playwright test

# 4. Correr un archivo específico
npx playwright test tests/api/Users/get-users.api.spec.ts

# 5. Ver reporte HTML
npx playwright show-report
```

---

## Casos de prueba

### GET /users

| ID | Escenario | Status esperado |
|---|---|---|
| CP001 | Obtener lista completa y validar estructura del array | 200 |
| CP002 | Obtener usuario por ID válido | 200 |
| CP003 | Solicitar usuario con ID inexistente | 404 |

### POST /users

| ID | Escenario | Status esperado |
|---|---|---|
| CP001 | Crear usuario con todos los campos válidos | 201 |
| CP002 | Crear usuario omitiendo campo `name` | 201 |
| CP003 | Crear usuario con body vacío (caso borde) | 201 |

### PUT /users/{id}

| ID | Escenario | Status esperado |
|---|---|---|
| CP001 | Actualizar usuario existente con datos válidos | 200 |
| CP002 | Intentar actualizar usuario inexistente | OMITIDO: El mock no responde de forma consistente |

### DELETE /users/{id}

| ID | Escenario | Status esperado |
|---|---|---|
| CP001 | Eliminar usuario existente | 200 |
| CP002 | Intentar eliminar usuario inexistente | 200 |

> JSONPlaceholder simula las escrituras sin persistir nada, por eso eliminar un recurso inexistente también devuelve 200. Se documenta el comportamiento real del mock, no el esperado en una API productiva.

---

## Decisiones de diseño

- **`api-helper.ts`** centraliza la configuración HTTP para evitar repetir baseURL, headers y manejo de errores en cada test.
- Los tests están organizados por **recurso + verbo HTTP**, lo que facilita la navegación y el mantenimiento a medida que crece la suite.
- Se usan **variables de entorno** para la configuración sensible (base URL, credenciales), pensando en integración con CI/CD.
- Cada spec cubre tanto el **happy path** como **casos negativos y de borde**, porque los bugs críticos suelen vivir ahí.

---

## Otros proyectos
- [playwright-2fa-e2e](https://github.com/maller993/playwright-2fa-e2e): E2E web de un login con 2FA por email, leyendo el código desde un buzón real (Mailpit).
- [maestro-auxio-e2e](https://github.com/maller993/maestro-auxio-e2e): E2E Android con Maestro sobre Auxio, un reproductor open source (estado vacío, fuentes de música, modos de selección).

