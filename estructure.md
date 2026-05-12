Samuel Pastrano Platform
Portfolio personal full stack + Blog Gamer/Tech + CMS propio con soporte multiidioma (PT · ES · EN).

Tabla de contenidos

Descripción general
Stack tecnológico
Arquitectura
Estructura del proyecto
Instalación local
Variables de entorno
Flujo de trabajo Git
Convención de commits
Build y deploy
Seguridad
Roadmap
Documentación adicional


Descripción general
Este repositorio contiene el código completo de la plataforma personal de Samuel Pastrano:

Portfolio — presentación profesional con animaciones modernas, sección de proyectos y formulario de contacto con validación de teléfono internacional.
Blog — blog independiente sobre gaming, tecnología y programación, con soporte para imágenes entre párrafos, categorías y monetización con Google AdSense.
Dashboard CMS — panel de administración privado (accesible solo escribiendo /admin en la URL) para gestionar posts, proyectos y configuraciones del sitio.
Multiidioma — todo el contenido disponible en portugués (PT), español (ES) e inglés (EN), con detección automática del idioma del navegador.
Easter egg — página secreta /lab con Spotify embed, visualizador de audio y un minijuego.


Stack tecnológico
Frontend — desplegado en Hostinger (archivos estáticos)
TecnologíaRolNext.js 14 + TypeScriptFramework principal, genera build estático (output: export)Tailwind CSSEstilos, diseño mobile-firstFramer MotionAnimaciones tipo Apple — scroll reveal, transiciones, staggerreact-i18nextGestión de idiomas en el clienteTanStack QueryFetching de datos, caché, estados de carga y errorZodValidación de formularios y datos de la APIReact Hook FormManejo de formularios (contacto, login admin)TiptapEditor de texto enriquecido para el blog (tipo Notion)react-phone-number-inputCampo de teléfono con bandera, DDI y validación por paísAxiosCliente HTTP para llamadas a la API
Backend — desplegado en Railway (Node.js persistente)
TecnologíaRolNode.js + ExpressServidor HTTP y API RESTTypeScriptTipado estáticoPrismaORM para PostgreSQLPostgreSQLBase de datos principalJWTAutenticación stateless (access token en memoria, refresh en cookie)bcryptHash de contraseñasMulterRecepción de archivos subidosCloudinaryAlmacenamiento y CDN de imágenes (optimización, WebP, resize)HelmetCabeceras HTTP de seguridadexpress-rate-limitLímite de intentos en endpoints sensiblescorsControl de origen permitidocookie-parserLectura de cookies HttpOnlynodemailerEnvío de emails desde el formulario de contacto
Infraestructura
ServicioUsoHostingerHosting del frontend (solo archivos estáticos, no corre Node)RailwayHosting del backend Node.js + base de datos PostgreSQLCloudinaryCDN de imágenes del blog y proyectosGoogle AdSenseMonetización del blog

Arquitectura
Diagrama general
[ Usuario / Visitante ]
         │
         ▼
[ Next.js — Hostinger ]
  Archivos estáticos
  HTML + CSS + JS
  React corre en el navegador
         │
         │ HTTPS (solo cuando hay datos dinámicos)
         ▼
[ Express API — Railway ]
  Node.js
  Autenticación, CRUD, lógica
         │
    ┌────┴────┐
    ▼         ▼
[ PostgreSQL ] [ Cloudinary ]
  Railway DB    Imágenes CDN

Importante: Hostinger NO corre Node.js. El build de Next.js genera archivos HTML/CSS/JS
puros que Hostinger sirve como cualquier archivo estático. Node corre únicamente en Railway.

Patrón del frontend: Feature-Sliced Design (FSD)
El frontend está organizado por capas. Cada capa solo puede importar de las capas inferiores:
app        ← configuración global (providers, router, estilos, i18n)
pages      ← páginas completas (componen widgets + features)
widgets    ← bloques de UI reutilizables (navbar, footer)
features   ← funcionalidades interactivas (auth, crear post, subir imagen)
entities   ← modelos de negocio (post, user, project)
shared     ← utilidades, tipos, componentes base sin lógica de negocio
Patrón del backend: Arquitectura Hexagonal
El backend está separado en capas que no se mezclan:
domain         ← lógica de negocio pura, sin dependencias externas
application    ← casos de uso, orquesta el dominio
infrastructure ← implementaciones concretas (Prisma, Cloudinary, email)
interfaces     ← entrada al sistema (rutas HTTP, controllers, middlewares)

Estructura del proyecto
samuel-pastrano-platform/
│
├── frontend/                          # Aplicación Next.js
│   ├── src/
│   │   ├── app/                       # Configuración global de la app
│   │   ├── pages/                     # Páginas: home, about, blog, projects, contact, admin
│   │   ├── widgets/                   # Navbar, Footer, Language Switcher
│   │   ├── features/                  # Auth, crear post, editar post, subir imágenes, contacto
│   │   ├── entities/                  # Modelos: user, post, project, category, translation
│   │   └── shared/                    # API client, hooks, UI base, config, utils, types
│   ├── public/                        # Fuentes, íconos, imágenes estáticas
│   ├── next.config.js                 # output: 'export' para Hostinger
│   ├── tailwind.config.ts
│   ├── tsconfig.json
│   └── package.json
│
├── backend/                           # API Express
│   ├── src/
│   │   ├── domain/                    # Entidades y lógica de negocio pura
│   │   ├── application/               # Servicios y casos de uso
│   │   ├── infrastructure/            # Prisma, Cloudinary, auth, email
│   │   └── interfaces/                # Controllers, middlewares, rutas HTTP
│   ├── prisma/
│   │   └── schema.prisma              # Esquema de la base de datos
│   ├── .env.example                   # Variables de entorno requeridas (sin valores reales)
│   └── package.json
│
├── docs/                              # Documentación del proyecto
│   ├── architecture.md                # Decisiones de arquitectura y por qué
│   ├── database.md                    # Esquema de BD explicado en detalle
│   ├── deploy.md                      # Paso a paso para Railway + Hostinger
│   ├── security.md                    # Modelo de seguridad del proyecto
│   └── tasks/                         # Tareas individuales para agentes IA o colaboradores
│
├── .github/
│   └── ISSUE_TEMPLATE/                # Templates para issues de GitHub
│
├── .gitignore                         # Archivos ignorados por Git
└── README.md                          # Este archivo
Ver el README.md dentro de cada carpeta para entender su contenido en detalle.

Instalación local
Requisitos previos

Node.js v20 o superior
npm v10 o superior
Una cuenta en Railway (para la base de datos)
Una cuenta en Cloudinary (para imágenes)

Pasos
bash# 1. Clonar el repositorio
git clone https://github.com/TU_USUARIO/samuel-pastrano-platform.git
cd samuel-pastrano-platform

# 2. Configurar el backend
cd backend
npm install
cp .env.example .env
# Editar .env con tus valores reales

# 3. Crear las tablas en la base de datos
npx prisma migrate dev --name init

# 4. Iniciar el backend
npm run dev
# API disponible en: http://localhost:3001

# 5. En otra terminal, configurar el frontend
cd ../frontend
npm install
cp .env.example .env
# Editar .env con: NEXT_PUBLIC_API_URL=http://localhost:3001

# 6. Iniciar el frontend
npm run dev
# App disponible en: http://localhost:3000

Variables de entorno
Nunca subas archivos .env al repositorio. El .gitignore ya los excluye.
Cada parte del proyecto tiene su propio .env.example con todos los campos necesarios y comentarios explicando de dónde obtener cada valor:

backend/.env.example — DATABASE_URL, JWT secrets, Cloudinary keys, configuración del servidor
frontend/.env.example — URL de la API


Flujo de trabajo Git
Este proyecto usa GitFlow con tres tipos de ramas:
main          ← producción, siempre estable y deployable
develop       ← integración continua, base para nuevas features
feature/*     ← una rama por feature, se mergea a develop al completar
fix/*         ← correcciones de bugs
Flujo estándar para una nueva feature
bash# Siempre partir desde develop actualizado
git checkout develop
git pull origin develop

# Crear rama para la feature
git checkout -b feature/nombre-descriptivo

# Trabajar con commits frecuentes y descriptivos
git add .
git commit -m "feat(scope): descripción corta de lo que se hizo"

# Cuando la feature está lista y testeada localmente
git checkout develop
git merge feature/nombre-descriptivo
git push origin develop

# Para llevar a producción (cuando develop está estable)
git checkout main
git merge develop
git push origin main
# Railway hace deploy automático al detectar el push a main

Convención de commits
Formato: tipo(scope): descripción en minúsculas
TipoCuándo usarlofeatNueva funcionalidadfixCorrección de bugdocsSolo documentaciónstyleFormato, espacios (sin cambios de lógica)refactorRefactorización sin cambio de comportamientotestAgregar o corregir testschoreTareas de mantenimiento (actualizar deps, configs)
Ejemplos reales:
feat(navbar): add responsive hamburger menu with Framer Motion
feat(blog): add Tiptap editor with image upload between paragraphs
feat(auth): implement JWT refresh token rotation with HttpOnly cookie
fix(contact-form): correct phone number validation for Brazilian numbers
docs(deploy): add .htaccess configuration for Hostinger routing
chore(deps): update Prisma to v5.10

Build y deploy
Backend → Railway (automático)
Railway detecta cada push a main y hace deploy automáticamente.
bashgit push origin main   # suficiente — Railway se encarga del resto
Para correr migraciones en producción después de cambios en el schema:
En Railway → panel del servicio → "Run command" → npx prisma migrate deploy
Frontend → Hostinger (manual)
bashcd frontend

# Asegurarse que .env tiene la URL de Railway (no localhost)
# NEXT_PUBLIC_API_URL=https://tu-api.railway.app

npm run build
# Genera la carpeta /out con todos los archivos estáticos
Subir el contenido de la carpeta out/ a public_html/ en Hostinger via FTP o el panel de archivos.
Ver docs/deploy.md para el paso a paso completo incluyendo la configuración del .htaccess.

Seguridad

Los archivos .env nunca se suben al repositorio (.gitignore)
Las credenciales del admin solo existen en variables de entorno de Railway
El panel /admin no tiene ningún link visible en el sitio — solo accesible escribiendo la URL
El access token JWT se guarda en memoria del navegador (nunca en localStorage)
El refresh token vive en una cookie HttpOnly — JavaScript no puede leerla
Rate limit en el endpoint /auth/login: máximo 5 intentos por IP cada 15 minutos
Todas las cabeceras HTTP de seguridad configuradas con Helmet

Ver docs/security.md para el modelo de seguridad completo.

Roadmap
FaseDescripciónRama sugerida1Infraestructura base — Next.js, Express, Prisma, Railway, Cloudinaryfeature/phase-1-infra2Frontend core — layout, navbar, footer, dark mode, language switcherfeature/phase-2-frontend-core3Páginas principales — Home, About, Projects, Contact con formulariofeature/phase-3-main-pages4Backend + Auth — Express API, JWT, cookies seguras, middlewarefeature/phase-4-backend-auth5Dashboard CMS — login admin, CRUD posts, CRUD proyectos, uploadsfeature/phase-5-dashboard6Multiidioma — i18n, traducciones en DB, rutas por idioma, hreflangfeature/phase-6-i18n7Blog completo + SEO — sitemap, Open Graph, schema.org, AdSensefeature/phase-7-blog-seo8Easter egg + extras — página /lab, Spotify, visualizador, minijuegofeature/phase-8-extras

Documentación adicional
ArchivoContenidodocs/architecture.mdDecisiones de arquitectura y justificación de cada eleccióndocs/database.mdEsquema completo de la base de datos con explicación de cada tabladocs/deploy.mdGuía paso a paso para Railway y Hostingerdocs/security.mdModelo de seguridad — auth, variables, protección de rutasdocs/tasks/TASK-TEMPLATE.mdTemplate para crear tareas para agentes IA o colaboradoresdocs/tasks/TASK-XXX-*.mdTareas individuales con contexto mínimo necesario para ejecutarlas

Proyecto de Samuel Pastrano
