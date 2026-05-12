# 🚀 Samuel Pastrano Platform

> Portfolio personal full stack + Blog Gamer/Tech + CMS propio con soporte multiidioma (PT · ES · EN).

---

## 📚 Tabla de contenidos

* [📖 Descripción general](#-descripción-general)
* [🛠 Stack tecnológico](#-stack-tecnológico)
* [🏗 Arquitectura](#-arquitectura)
* [📂 Estructura del proyecto](#-estructura-del-proyecto)
* [⚙️ Instalación local](#️-instalación-local)
* [🔐 Variables de entorno](#-variables-de-entorno)
* [🌿 Flujo de trabajo Git](#-flujo-de-trabajo-git)
* [📝 Convención de commits](#-convención-de-commits)
* [🚀 Build y deploy](#-build-y-deploy)
* [🛡 Seguridad](#-seguridad)
* [🗺 Roadmap](#-roadmap)
* [📚 Documentación adicional](#-documentación-adicional)

---

# 📖 Descripción general

Este repositorio contiene el código completo de la plataforma personal de **Samuel Pastrano**.

La plataforma está dividida en múltiples módulos conectados entre sí:

## 🎨 Portfolio

Presentación profesional con:

* Animaciones modernas
* Sección de proyectos
* Formulario de contacto
* Validación de teléfono internacional
* Diseño responsive y mobile-first

---

## 📰 Blog Gamer / Tech

Blog independiente sobre:

* Gaming
* Tecnología
* Programación
* Desarrollo web
* IA y productividad

Características:

* Editor visual tipo Notion
* Imágenes entre párrafos
* Categorías
* SEO avanzado
* Monetización con Google AdSense

---

## 🛠 Dashboard CMS

Panel de administración privado accesible únicamente desde:

```txt
/admin
```

Funciones:

* CRUD de posts
* CRUD de proyectos
* Gestión de imágenes
* Configuración general del sitio
* Gestión multiidioma

---

## 🌎 Multiidioma

Todo el contenido disponible en:

* 🇧🇷 Portugués
* 🇪🇸 Español
* 🇺🇸 Inglés

Incluye:

* Detección automática del idioma del navegador
* Cambio manual de idioma
* Rutas por idioma
* SEO internacional (`hreflang`)

---

## 🧪 Easter Egg — `/lab`

Zona experimental secreta con:

* Spotify Embed
* Visualizador de audio
* Mini juego
* Experimentos visuales
* Playground creativo

---

# 🛠 Stack tecnológico

---

# 🎨 Frontend — Hostinger (estático)

> Hostinger únicamente sirve archivos estáticos.
> Next.js genera HTML/CSS/JS puros usando `output: export`.

| Tecnología               | Rol                                   |
| ------------------------ | ------------------------------------- |
| Next.js 14 + TypeScript  | Framework principal                   |
| Tailwind CSS             | Estilos y diseño responsive           |
| Framer Motion            | Animaciones avanzadas                 |
| react-i18next            | Sistema multiidioma                   |
| TanStack Query           | Fetching y caché                      |
| Zod                      | Validación de datos                   |
| React Hook Form          | Formularios                           |
| Tiptap                   | Editor enriquecido                    |
| react-phone-number-input | Validación internacional de teléfonos |
| Axios                    | Cliente HTTP                          |

---

# ⚙ Backend — Railway

| Tecnología         | Rol                           |
| ------------------ | ----------------------------- |
| Node.js + Express  | API REST                      |
| TypeScript         | Tipado estático               |
| Prisma             | ORM                           |
| PostgreSQL         | Base de datos                 |
| JWT                | Autenticación                 |
| bcrypt             | Hash de contraseñas           |
| Multer             | Upload de archivos            |
| Cloudinary         | CDN de imágenes               |
| Helmet             | Seguridad HTTP                |
| express-rate-limit | Protección contra brute force |
| cors               | Control de origen             |
| cookie-parser      | Manejo de cookies             |
| nodemailer         | Emails de contacto            |

---

# ☁ Infraestructura

| Servicio       | Uso                  |
| -------------- | -------------------- |
| Hostinger      | Hosting del frontend |
| Railway        | Backend + PostgreSQL |
| Cloudinary     | CDN de imágenes      |
| Google AdSense | Monetización         |

---

# 🏗 Arquitectura

# 🔷 Diagrama general

```txt
[ Usuario / Visitante ]
         │
         ▼
[ Next.js — Hostinger ]
  HTML + CSS + JS
  React en navegador
         │
         │ HTTPS
         ▼
[ Express API — Railway ]
  Node.js + lógica backend
         │
    ┌────┴────┐
    ▼         ▼
[ PostgreSQL ] [ Cloudinary ]
```

---

## ⚠ Importante

Hostinger **NO ejecuta Node.js**.

El frontend se exporta como archivos estáticos:

```bash
output: 'export'
```

Toda la lógica backend corre únicamente en Railway.

---

# 🧩 Arquitectura Frontend — Feature-Sliced Design (FSD)

El frontend está organizado por capas.

Cada capa solo puede importar de las capas inferiores.

```txt
app
pages
widgets
features
entities
shared
```

---

## 📌 Capas

| Capa     | Responsabilidad                   |
| -------- | --------------------------------- |
| app      | Configuración global              |
| pages    | Páginas completas                 |
| widgets  | Componentes grandes reutilizables |
| features | Funcionalidades interactivas      |
| entities | Modelos de negocio                |
| shared   | Utilidades y componentes base     |

---

# 🧱 Arquitectura Backend — Hexagonal

Separación clara de responsabilidades:

```txt
domain
application
infrastructure
interfaces
```

---

## 📌 Capas backend

| Capa           | Responsabilidad           |
| -------------- | ------------------------- |
| domain         | Lógica pura               |
| application    | Casos de uso              |
| infrastructure | Prisma, Cloudinary, Email |
| interfaces     | Controllers y rutas       |

---

# 📂 Estructura del proyecto

```txt
samuel-pastrano-platform/
│
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── pages/
│   │   ├── widgets/
│   │   ├── features/
│   │   ├── entities/
│   │   └── shared/
│   │
│   ├── public/
│   ├── next.config.js
│   ├── tailwind.config.ts
│   ├── tsconfig.json
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── domain/
│   │   ├── application/
│   │   ├── infrastructure/
│   │   └── interfaces/
│   │
│   ├── prisma/
│   │   ├── schema.prisma
│   │
│   ├── .env.example
│   └── package.json
│
├── docs/
│   ├── architecture.md
│   ├── database.md
│   ├── deploy.md
│   ├── security.md
│   └── tasks/
│
├── .github/
│   └── ISSUE_TEMPLATE/
│
├── .gitignore
└── README.md
```

---

# ⚙️ Instalación local

# 📋 Requisitos previos

* Node.js v20+
* npm v10+
* Cuenta en Railway
* Cuenta en Cloudinary

---

# 🚀 Pasos

## 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/samuel-pastrano-platform.git

cd samuel-pastrano-platform
```

---

## 2️⃣ Configurar backend

```bash
cd backend

npm install

cp .env.example .env
```

Editar `.env` con tus valores reales.

---

## 3️⃣ Crear la base de datos

```bash
npx prisma migrate dev --name init
```

---

## 4️⃣ Iniciar backend

```bash
npm run dev
```

API:

```txt
http://localhost:3001
```

---

## 5️⃣ Configurar frontend

```bash
cd ../frontend

npm install

cp .env.example .env
```

Agregar:

```env
NEXT_PUBLIC_API_URL=http://localhost:3001
```

---

## 6️⃣ Iniciar frontend

```bash
npm run dev
```

Frontend:

```txt
http://localhost:3000
```

---

# 🔐 Variables de entorno

⚠ Nunca subas archivos `.env` al repositorio.

El `.gitignore` ya los excluye automáticamente.

---

## Backend

```txt
backend/.env.example
```

Incluye:

* DATABASE_URL
* JWT_SECRET
* CLOUDINARY_API_KEY
* SMTP_CONFIG
* SERVER_PORT

---

## Frontend

```txt
frontend/.env.example
```

Incluye:

* NEXT_PUBLIC_API_URL

---

# 🌿 Flujo de trabajo Git

Este proyecto usa **GitFlow**.

---

# 🌳 Ramas

| Rama      | Uso                    |
| --------- | ---------------------- |
| main      | Producción             |
| develop   | Integración            |
| feature/* | Nuevas funcionalidades |
| fix/*     | Correcciones           |

---

# 🔄 Flujo estándar

```bash
git checkout develop

git pull origin develop

git checkout -b feature/nombre-feature
```

---

## Commits frecuentes

```bash
git add .

git commit -m "feat(scope): descripción"
```

---

## Merge a develop

```bash
git checkout develop

git merge feature/nombre-feature

git push origin develop
```

---

## Producción

```bash
git checkout main

git merge develop

git push origin main
```

Railway hace deploy automático al detectar cambios en `main`.

---

# 📝 Convención de commits

Formato:

```txt
tipo(scope): descripción
```

---

# 📌 Tipos

| Tipo     | Uso                 |
| -------- | ------------------- |
| feat     | Nueva funcionalidad |
| fix      | Corrección          |
| docs     | Documentación       |
| style    | Formato             |
| refactor | Refactorización     |
| test     | Tests               |
| chore    | Mantenimiento       |

---

# ✅ Ejemplos

```txt
feat(navbar): add responsive mobile menu

feat(blog): add tiptap editor with image uploads

feat(auth): implement jwt refresh token rotation

fix(contact-form): correct brazilian phone validation

docs(deploy): add hostinger htaccess config

chore(deps): update prisma
```

---

# 🚀 Build y deploy

# ⚙ Backend → Railway

Deploy automático:

```bash
git push origin main
```

---

## Migraciones en producción

```bash
npx prisma migrate deploy
```

---

# 🌐 Frontend → Hostinger

```bash
cd frontend

npm run build
```

Se genera:

```txt
/out
```

Subir contenido de `/out` a:

```txt
public_html/
```

---

# 🛡 Seguridad

## 🔒 Protección general

* `.env` ignorados por Git
* Credenciales admin solo en Railway
* `/admin` sin links visibles
* JWT access token en memoria
* Refresh token en cookie HttpOnly
* Helmet configurado
* Rate limit en login

---

## 🚫 Protección brute force

```txt
/auth/login
```

Máximo:

```txt
5 intentos cada 15 minutos por IP
```

---

# 🗺 Roadmap

| Fase | Descripción          | Rama                          |
| ---- | -------------------- | ----------------------------- |
| 1    | Infraestructura base | feature/phase-1-infra         |
| 2    | Frontend core        | feature/phase-2-frontend-core |
| 3    | Páginas principales  | feature/phase-3-main-pages    |
| 4    | Backend + Auth       | feature/phase-4-backend-auth  |
| 5    | Dashboard CMS        | feature/phase-5-dashboard     |
| 6    | Multiidioma          | feature/phase-6-i18n          |
| 7    | Blog + SEO           | feature/phase-7-blog-seo      |
| 8    | Easter Egg + extras  | feature/phase-8-extras        |

---

# 📚 Documentación adicional

| Archivo                     | Contenido                  |
| --------------------------- | -------------------------- |
| docs/architecture.md        | Arquitectura del proyecto  |
| docs/database.md            | Base de datos              |
| docs/deploy.md              | Deploy Railway + Hostinger |
| docs/security.md            | Seguridad                  |
| docs/tasks/TASK-TEMPLATE.md | Template de tareas         |
| docs/tasks/TASK-XXX.md      | Tareas individuales        |

---

# 👨‍💻 Proyecto de Samuel Pastrano

> Full Stack Developer · Designer · Creative Builder

```txt
"Construyendo una plataforma personal escalable,
moderna y preparada para crecer."
```
