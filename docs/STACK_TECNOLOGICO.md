# 📋 Stack Tecnológico — NutriApp

> **Versión del documento:** 1.0  
> **Fecha:** 2026-06-27  
> **Estado:** ✅ Aprobado  
> **Autor:** Equipo de Arquitectura — NutriApp  
> **Última revisión:** 2026-06-27

---

## 📑 Tabla de Contenidos

1. [Resumen Ejecutivo](#1-resumen-ejecutivo)
2. [Visión General de la Arquitectura](#2-visión-general-de-la-arquitectura)
3. [Stack por Capa](#3-stack-por-capa)
   - 3.1 [Frontend Móvil](#31-frontend-móvil)
   - 3.2 [Frontend Web (Backoffice)](#32-frontend-web-backoffice)
   - 3.3 [Backend / API](#33-backend--api)
   - 3.4 [Base de Datos](#34-base-de-datos)
   - 3.5 [Infraestructura y DevOps](#35-infraestructura-y-devops)
   - 3.6 [Integraciones Externas](#36-integraciones-externas)
   - 3.7 [Testing y Calidad](#37-testing-y-calidad)
   - 3.8 [Seguridad](#38-seguridad)
4. [Configuración de Entornos](#4-configuración-de-entornos)
5. [Matriz de Compatibilidad de Versiones](#5-matriz-de-compatibilidad-de-versiones)
6. [Justificación de Decisiones Tecnológicas](#6-justificación-de-decisiones-tecnológicas)
7. [Estimación de Costos de Infraestructura](#7-estimación-de-costos-de-infraestructura)
8. [Anexos](#8-anexos)

---

## 1. Resumen Ejecutivo

NutriApp es una aplicación móvil de salud y fitness diseñada para ofrecer a los usuarios un ecosistema completo de seguimiento nutricional, planificación de comidas, monitoreo de actividad física y recomendaciones personalizadas impulsadas por inteligencia artificial.

El stack tecnológico ha sido seleccionado bajo los siguientes principios rectores:

- **Rendimiento:** Experiencia fluida en dispositivos móviles iOS y Android.
- **Escalabilidad:** Arquitectura preparada para crecer de MVP a millones de usuarios.
- **Mantenibilidad:** TypeScript end-to-end para consistencia y reducción de errores.
- **Seguridad:** Cumplimiento con estándares OWASP y protección de datos sensibles de salud.
- **Costo-eficiencia:** Uso de servicios gestionados en Azure con escalamiento progresivo.

---

## 2. Visión General de la Arquitectura

La arquitectura de NutriApp sigue un patrón de **microservicios ligeros** con una capa de API Gateway centralizada, separación clara entre clientes, servicios de backend y almacenamiento de datos.

```mermaid
graph TB
    subgraph "🖥️ Capa de Cliente"
        MOBILE["📱 App Móvil<br/>React Native + Expo"]
        WEB["🌐 Panel Backoffice<br/>Next.js 14+"]
    end

    subgraph "🔀 API Gateway"
        GW["🚪 API Gateway<br/>Azure API Management /<br/>NestJS Gateway"]
    end

    subgraph "⚙️ Servicios de Backend"
        AUTH["🔐 Servicio de<br/>Autenticación<br/>Passport.js + JWT"]
        USERS["👤 Servicio de<br/>Usuarios"]
        NUTRITION["🥗 Servicio de<br/>Nutrición"]
        MEALS["🍽️ Servicio de<br/>Comidas"]
        FITNESS["🏋️ Servicio de<br/>Actividad Física"]
        AI["🤖 Servicio de<br/>IA / Recomendaciones"]
        NOTIFY["🔔 Servicio de<br/>Notificaciones"]
        PAYMENTS["💳 Servicio de<br/>Pagos"]
        JOBS["⏱️ Cola de Trabajos<br/>BullMQ"]
    end

    subgraph "🗄️ Bases de Datos"
        PG["🐘 PostgreSQL 15+<br/>Datos principales"]
        REDIS["⚡ Redis 7+<br/>Caché + Sesiones + Colas"]
    end

    subgraph "🔗 APIs Externas"
        GEMINI["🧠 Google Gemini API"]
        OPENFOOD["🏷️ Open Food Facts API"]
        GFIT["📊 Google Fit REST API"]
        HEALTHKIT["🍎 Apple HealthKit"]
        STRIPE["💰 Stripe / RevenueCat"]
        FCM["📨 Firebase Cloud Messaging"]
    end

    subgraph "📦 Almacenamiento"
        BLOB["☁️ Azure Blob Storage<br/>Imágenes + Archivos"]
        ACR["🐳 Azure Container Registry"]
    end

    MOBILE --> GW
    WEB --> GW
    GW --> AUTH
    GW --> USERS
    GW --> NUTRITION
    GW --> MEALS
    GW --> FITNESS
    GW --> AI
    GW --> NOTIFY
    GW --> PAYMENTS

    AUTH --> PG
    AUTH --> REDIS
    USERS --> PG
    NUTRITION --> PG
    NUTRITION --> OPENFOOD
    MEALS --> PG
    FITNESS --> GFIT
    FITNESS --> HEALTHKIT
    AI --> GEMINI
    NOTIFY --> FCM
    PAYMENTS --> STRIPE
    JOBS --> REDIS

    USERS --> BLOB
    MEALS --> BLOB
```

### Flujo de Datos Principal

```mermaid
sequenceDiagram
    participant U as 📱 Usuario
    participant APP as App Móvil
    participant GW as API Gateway
    participant BE as Backend NestJS
    participant DB as PostgreSQL
    participant CACHE as Redis
    participant AI as Google Gemini

    U->>APP: Escanea alimento
    APP->>GW: POST /api/v1/foods/scan
    GW->>BE: Valida JWT + Rate Limit
    BE->>CACHE: Busca en caché
    alt Caché HIT
        CACHE-->>BE: Datos del alimento
    else Caché MISS
        BE->>DB: Consulta BD
        DB-->>BE: Resultado
        BE->>CACHE: Almacena en caché
    end
    BE->>AI: Solicita recomendación
    AI-->>BE: Respuesta IA
    BE-->>GW: Respuesta JSON
    GW-->>APP: 200 OK + datos
    APP-->>U: Muestra resultado
```

---

## 3. Stack por Capa

### 3.1 Frontend Móvil

La aplicación móvil es el punto de contacto principal con los usuarios finales. Se construye con React Native y Expo para maximizar la reutilización de código entre iOS y Android.

| Tecnología | Versión Recomendada | Propósito |
|---|---|---|
| **React Native** | 0.76+ | Framework principal para desarrollo móvil multiplataforma (iOS y Android) con una sola base de código JavaScript/TypeScript |
| **Expo** | SDK 52+ | Plataforma de herramientas y servicios que simplifica el desarrollo, build y despliegue de apps React Native. Provee acceso a APIs nativas sin configuración manual |
| **TypeScript** | 5.5+ | Superset tipado de JavaScript que mejora la detección de errores en tiempo de desarrollo y la mantenibilidad del código |
| **Zustand** | 5.0+ | Librería de gestión de estado global, minimalista y performante. Reemplaza a Redux con una API más simple y menos boilerplate |
| **React Navigation** | v6+ | Sistema de navegación estándar para React Native. Soporta stack, tabs, drawer y navegación modal con tipado completo en TypeScript |
| **expo-camera** | SDK 52+ | Módulo nativo de Expo para acceso a la cámara del dispositivo. Utilizado para escanear códigos de barras de alimentos y capturar fotos de comidas |
| **react-native-maps** | 1.18+ | Componente de mapas nativos (Google Maps en Android, Apple Maps en iOS) para visualizar ubicaciones de establecimientos saludables y rutas de actividad |
| **@react-native-async-storage/async-storage** | 2.1+ | Sistema de almacenamiento local persistente tipo key-value. Usado para preferencias del usuario, caché offline y tokens de sesión |
| **expo-notifications** | SDK 52+ | Manejo de notificaciones push locales y remotas (integrado con Firebase Cloud Messaging) para recordatorios de comidas, hidratación y actividad |
| **React Native Reanimated** | 3.16+ | Librería de animaciones de alto rendimiento que ejecuta animaciones en el hilo nativo (UI thread) para transiciones fluidas |
| **expo-image** | SDK 52+ | Componente optimizado de imágenes con caché automático, soporte de placeholder blur y formatos modernos (WebP, AVIF) |
| **React Hook Form** | 7.54+ | Gestión de formularios con validación performante y mínimas re-renderizaciones. Utilizado en registros, perfiles y entrada de datos nutricionales |

### 3.2 Frontend Web (Backoffice)

El panel de administración web permite a nutricionistas, administradores y moderadores gestionar contenido, usuarios y analíticas de la plataforma.

| Tecnología | Versión Recomendada | Propósito |
|---|---|---|
| **Next.js** | 14.2+ (App Router) | Framework fullstack de React con renderizado del lado del servidor (SSR), generación estática (SSG) y API routes. El App Router ofrece layouts anidados, streaming y React Server Components |
| **React** | 18.3+ | Librería base de UI para construir interfaces declarativas y componentes reutilizables |
| **TypeScript** | 5.5+ | Tipado estático end-to-end compartido con el backend para consistencia en contratos de datos |
| **Shadcn/UI** | Última estable | Sistema de componentes UI accesibles (basados en Radix UI) y personalizables. No es una librería sino componentes que se copian al proyecto, permitiendo control total del código |
| **Tailwind CSS** | 3.4+ | Framework de utilidades CSS para estilizado rápido y consistente, integrado nativamente con Shadcn/UI |
| **Recharts** | 2.15+ | Librería de gráficos declarativos basada en D3.js para visualización de datos nutricionales, métricas de usuarios y KPIs del negocio |
| **TanStack Query** | 5.62+ | Gestión de estado asíncrono (fetching, caching, sincronización) con soporte para invalidación automática, paginación infinita y queries optimistas |
| **NextAuth.js** | 5.0+ (Auth.js) | Solución de autenticación para Next.js con soporte para múltiples proveedores (credenciales, Google, Apple), sesiones JWT y protección de rutas del backoffice |
| **React Hook Form** | 7.54+ | Formularios performantes con validación Zod para gestión de contenido, configuración de planes y edición de usuarios |
| **Zod** | 3.23+ | Librería de validación y parsing de schemas TypeScript-first, usada en formularios y validación de respuestas API |
| **date-fns** | 4.1+ | Utilidades de manipulación de fechas, ligera y modular, para formateo de reportes y visualización temporal de datos |

### 3.3 Backend / API

El backend centraliza toda la lógica de negocio, validación de datos, autorización y orquestación de servicios externos.

| Tecnología | Versión Recomendada | Propósito |
|---|---|---|
| **NestJS** | 10+ | Framework de Node.js con arquitectura modular inspirada en Angular. Provee inyección de dependencias, decoradores, módulos y un ecosistema robusto para APIs REST y GraphQL |
| **TypeScript** | 5.5+ | Lenguaje principal del backend, garantizando tipado fuerte, interfaces compartidas y mejor documentación del código |
| **Node.js** | 22 LTS | Runtime de JavaScript del lado del servidor. La versión LTS asegura estabilidad y soporte a largo plazo |
| **Passport.js** | 0.7+ | Middleware de autenticación flexible con estrategias intercambiables (Local, JWT, Google OAuth, Apple Sign-In) |
| **JWT (jsonwebtoken)** | 9.0+ | Generación y verificación de JSON Web Tokens para autenticación stateless. Implementa access tokens de corta vida y refresh tokens rotativos |
| **class-validator** | 0.14+ | Decoradores de validación para DTOs (Data Transfer Objects) que aseguran la integridad de datos entrantes en cada endpoint |
| **class-transformer** | 0.5+ | Transformación y serialización de objetos, complemento de class-validator para mapear payloads a clases tipadas |
| **@nestjs/swagger** | 8.0+ | Generación automática de documentación OpenAPI/Swagger a partir de decoradores en controladores y DTOs. Produce documentación interactiva de la API |
| **@nestjs/throttler** | 6.3+ | Rate limiting configurable por endpoint o globalmente para protección contra abuso y ataques DDoS |
| **Redis (ioredis)** | 5.4+ | Cliente de Redis para caching de consultas frecuentes (datos nutricionales, perfiles), almacenamiento de sesiones y blacklist de tokens revocados |
| **BullMQ** | 5.31+ | Sistema de colas de trabajo basado en Redis para procesamiento asíncrono: envío de emails, generación de reportes PDF, sincronización con APIs externas y tareas programadas |
| **RBAC Guards** | Personalizado | Sistema de control de acceso basado en roles (Role-Based Access Control) implementado con guards de NestJS. Define permisos granulares para: `admin`, `nutricionista`, `usuario_premium`, `usuario_free` |
| **Multer** | 1.4+ | Middleware para manejo de subida de archivos (fotos de alimentos, avatares de perfil) con validación de tipo y tamaño |
| **Compression** | 1.7+ | Middleware de compresión gzip/brotli para reducir el tamaño de respuestas HTTP |

### 3.4 Base de Datos

La capa de persistencia combina una base de datos relacional principal con un almacén en memoria para optimizar rendimiento.

| Tecnología | Versión Recomendada | Propósito |
|---|---|---|
| **PostgreSQL** | 15+ | Base de datos relacional principal. Almacena toda la información estructurada: usuarios, perfiles nutricionales, planes de comida, registros de actividad, suscripciones y configuraciones. Elegida por su robustez, soporte JSON, extensiones (PostGIS para geolocalización) y cumplimiento ACID |
| **Prisma ORM** | 6.2+ | ORM moderno con schema declarativo, migraciones automáticas, cliente tipado auto-generado y soporte nativo para PostgreSQL. Simplifica las consultas complejas y garantiza seguridad de tipos en todas las operaciones de BD |
| **Redis** | 7.4+ | Almacén de datos en memoria utilizado como: (1) Caché de consultas frecuentes con TTL configurable, (2) Store de sesiones activas, (3) Backend de colas BullMQ, (4) Pub/Sub para eventos en tiempo real, (5) Blacklist de refresh tokens revocados |

#### Esquema de Base de Datos Simplificado

```mermaid
erDiagram
    USERS ||--o{ MEAL_LOGS : registra
    USERS ||--o{ ACTIVITY_LOGS : realiza
    USERS ||--|| PROFILES : tiene
    USERS ||--o{ SUBSCRIPTIONS : posee
    USERS ||--o{ GOALS : define
    MEAL_LOGS ||--o{ MEAL_ITEMS : contiene
    MEAL_ITEMS }o--|| FOODS : referencia
    FOODS ||--o{ NUTRIENTS : tiene
    ACTIVITY_LOGS }o--|| EXERCISE_TYPES : tipo

    USERS {
        uuid id PK
        string email UK
        string password_hash
        enum role
        timestamp created_at
    }
    PROFILES {
        uuid id PK
        uuid user_id FK
        float weight_kg
        float height_cm
        date birth_date
        enum gender
        enum activity_level
        json dietary_preferences
    }
    FOODS {
        uuid id PK
        string barcode UK
        string name
        json nutritional_info
        string image_url
        enum source
    }
```

### 3.5 Infraestructura y DevOps

La infraestructura se despliega en Microsoft Azure, aprovechando servicios gestionados para reducir la carga operativa.

| Tecnología | Versión / Tier | Propósito |
|---|---|---|
| **Docker** | 27+ | Contenedorización de la aplicación backend y servicios auxiliares. Garantiza paridad entre entornos de desarrollo, staging y producción |
| **Docker Compose** | 2.30+ | Orquestación local de servicios (API, PostgreSQL, Redis) para desarrollo. Define el stack completo en un archivo YAML reproducible |
| **Azure App Service** | Premium v3 (P1v3) | Plataforma como servicio (PaaS) para el despliegue del backend NestJS. Soporta contenedores Docker, auto-escalado, slots de deployment y SSL gestionado |
| **Azure Database for PostgreSQL** | Flexible Server | Servicio gestionado de PostgreSQL con alta disponibilidad, backups automáticos, réplicas de lectura y escalamiento vertical sin downtime |
| **Azure Blob Storage** | Hot / Cool tiers | Almacenamiento de objetos para imágenes de alimentos, fotos de perfil, reportes generados y assets estáticos. CDN integrado para distribución global |
| **Azure Container Registry (ACR)** | Básico / Estándar | Registro privado de imágenes Docker. Almacena y gestiona las imágenes de contenedores utilizadas en los despliegues |
| **GitHub Actions** | N/A | Plataforma de CI/CD para automatización de pipelines: linting, testing, building de imágenes Docker, despliegue a staging/producción y ejecución de migraciones |
| **Azure Application Insights** | N/A | Monitoreo de rendimiento de aplicaciones (APM), trazas distribuidas, métricas personalizadas, alertas automáticas y dashboards en tiempo real |
| **Winston** | 3.17+ | Librería de logging estructurado para Node.js con soporte de múltiples transportes (consola, archivos, Azure Application Insights) y niveles de severidad configurables |
| **Azure Key Vault** | N/A | Gestión segura de secretos, claves de API, certificados y cadenas de conexión. Integrado con Azure App Service para inyección segura de variables de entorno |
| **Terraform** | 1.10+ | Infraestructura como código (IaC) para provisionar y gestionar recursos de Azure de forma declarativa, versionada y reproducible |

#### Pipeline de CI/CD

```mermaid
graph LR
    DEV["👨‍💻 Desarrollador"] -->|git push| GH["📦 GitHub"]
    GH -->|trigger| CI["⚡ GitHub Actions"]
    
    subgraph "Pipeline CI"
        CI --> LINT["🔍 Lint + Format"]
        LINT --> TEST["🧪 Tests Unitarios"]
        TEST --> BUILD["🏗️ Build"]
        BUILD --> SCAN["🔒 Security Scan"]
    end

    subgraph "Pipeline CD"
        SCAN -->|main branch| STAGING["🟡 Deploy Staging"]
        STAGING --> E2E["🧪 Tests E2E"]
        E2E -->|aprobación| PROD["🟢 Deploy Producción"]
    end

    PROD --> MONITOR["📊 Azure App Insights"]
```

### 3.6 Integraciones Externas

NutriApp se conecta con servicios de terceros para enriquecer la experiencia del usuario con datos nutricionales, inteligencia artificial, seguimiento de actividad y pagos.

| Tecnología | Versión / Plan | Propósito |
|---|---|---|
| **Google Gemini API** | v1 (modelo gemini-2.0-flash) | Motor de inteligencia artificial generativa para: análisis nutricional de fotos de comida, generación de planes alimentarios personalizados, chatbot nutricional interactivo y recomendaciones contextuales basadas en el perfil del usuario |
| **Open Food Facts API** | v2 | Base de datos abierta y colaborativa de productos alimentarios. Provee información nutricional detallada (calorías, macros, micros, alérgenos, Nutri-Score) a partir del código de barras del producto |
| **Google Fit REST API** | v1 | API REST para lectura y escritura de datos de actividad física en dispositivos Android: pasos, distancia, calorías quemadas, frecuencia cardíaca y sesiones de ejercicio |
| **Apple HealthKit** | iOS 17+ | Framework nativo de Apple para acceder a datos de salud y fitness en dispositivos iOS: pasos, ejercicio, sueño, frecuencia cardíaca. Integrado via módulo nativo de React Native |
| **Stripe** | API 2024-12+ | Plataforma de procesamiento de pagos para suscripciones premium. Maneja la lógica de billing recurrente, cambio de planes, facturas y cumplimiento PCI DSS |
| **RevenueCat** | SDK 8+ | Capa de abstracción sobre las tiendas de apps (App Store, Google Play) para gestión de compras in-app y suscripciones. Simplifica la validación de recibos y el estado de suscripción multiplataforma |
| **Firebase Cloud Messaging (FCM)** | v1 API | Servicio de notificaciones push multiplataforma (iOS, Android, Web). Utilizado para enviar recordatorios de comidas, alertas de hidratación, actualizaciones de planes y notificaciones de logros |

### 3.7 Testing y Calidad

La estrategia de testing sigue la pirámide de testing con énfasis en pruebas unitarias y de integración automatizadas.

| Tecnología | Versión Recomendada | Propósito |
|---|---|---|
| **Jest** | 29.7+ | Framework de testing principal para pruebas unitarias y de integración del backend NestJS y componentes React/React Native. Incluye mocking, snapshots, cobertura de código y ejecución paralela |
| **Supertest** | 7.0+ | Librería para pruebas de integración HTTP del API REST. Permite hacer requests a los endpoints de NestJS y validar respuestas, status codes, headers y cuerpos JSON |
| **React Testing Library** | 16.1+ | Utilidades de testing para componentes React enfocadas en comportamiento del usuario (interacciones y renderizado) en lugar de detalles de implementación |
| **Detox** | 20.28+ | Framework de testing end-to-end (E2E) para aplicaciones React Native. Ejecuta pruebas en simuladores/emuladores reales para validar flujos completos de usuario (registro, escaneo, seguimiento) |
| **Postman / Newman** | Última estable | Herramienta para pruebas manuales y automatizadas de API. Newman permite ejecutar colecciones de Postman en el pipeline de CI/CD para validación de contratos API |
| **ESLint** | 9.15+ | Análisis estático de código JavaScript/TypeScript para detectar errores, inconsistencias y aplicar estándares de codificación del equipo |
| **Prettier** | 3.4+ | Formateador automático de código para garantizar un estilo consistente en todo el proyecto |
| **Husky** | 9.1+ | Git hooks para ejecutar linting, formateo y tests antes de cada commit, previniendo código defectuoso en el repositorio |

### 3.8 Seguridad

La seguridad es un pilar fundamental dado que NutriApp maneja datos sensibles de salud y datos de pago de los usuarios.

| Tecnología / Práctica | Implementación | Propósito |
|---|---|---|
| **HTTPS / TLS 1.3** | Azure App Service (SSL gestionado) + certificados Let's Encrypt | Cifrado de todas las comunicaciones cliente-servidor en tránsito. TLS 1.3 ofrece mayor seguridad y menor latencia en el handshake |
| **JWT + Refresh Tokens** | Access token (15 min TTL) + Refresh token rotativo (7 días TTL) | Autenticación stateless con tokens de corta vida para minimizar la ventana de exposición. Los refresh tokens se rotan en cada uso y se invalidan en logout |
| **bcrypt** | Factor de costo 12 | Hashing de contraseñas con salt automático. Factor 12 equilibra seguridad y rendimiento para hashing de ~250ms por operación |
| **Helmet.js** | Configuración estricta | Middleware que configura headers HTTP de seguridad: Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, Strict-Transport-Security (HSTS) y otros |
| **CORS** | Orígenes explícitos (whitelist) | Restricción de acceso cross-origin solo a dominios autorizados (app móvil, panel web, dominio API). Bloquea requests desde orígenes no registrados |
| **Rate Limiting** | @nestjs/throttler: 100 req/min (general), 5 req/min (login) | Protección contra ataques de fuerza bruta y abuso de API. Límites diferenciados por tipo de endpoint y rol de usuario |
| **Validación de Entrada** | class-validator + Zod en DTOs | Sanitización y validación estricta de todos los datos de entrada para prevenir inyecciones SQL, XSS y payloads malformados |
| **OWASP Top 10** | Auditorías periódicas + npm audit | Revisión continua contra las 10 vulnerabilidades web más críticas según OWASP. Incluye protección contra inyección, autenticación rota, exposición de datos y más |
| **Cifrado en Reposo** | Azure Storage Service Encryption (SSE) | Cifrado automático de todos los datos almacenados en Azure (BD, Blob Storage) con claves gestionadas por Microsoft o claves propias (BYOK) |
| **Auditoría y Logs** | Winston + Azure Application Insights | Registro de eventos de seguridad: intentos de login fallidos, cambios de contraseña, acceso a datos sensibles, escalamiento de privilegios |

---

## 4. Configuración de Entornos

NutriApp mantiene tres entornos aislados con configuraciones específicas para cada fase del ciclo de desarrollo.

### Variables de Entorno por Ambiente

| Variable | Desarrollo (`dev`) | Staging (`staging`) | Producción (`production`) |
|---|---|---|---|
| `NODE_ENV` | `development` | `staging` | `production` |
| `DATABASE_URL` | `postgresql://localhost:5432/nutriapp_dev` | Azure PostgreSQL (Flexible, Burstable B1ms) | Azure PostgreSQL (Flexible, GP D2s_v3) |
| `REDIS_URL` | `redis://localhost:6379` | Azure Cache for Redis (C0 Básico) | Azure Cache for Redis (C1 Estándar) |
| `JWT_SECRET` | Valor local de prueba | Azure Key Vault | Azure Key Vault |
| `JWT_ACCESS_TTL` | `30m` | `15m` | `15m` |
| `JWT_REFRESH_TTL` | `30d` | `7d` | `7d` |
| `GEMINI_API_KEY` | Clave de desarrollo (cuota limitada) | Azure Key Vault | Azure Key Vault |
| `STRIPE_SECRET_KEY` | Clave de prueba (`sk_test_...`) | Clave de prueba (`sk_test_...`) | Clave de producción (`sk_live_...`) |
| `BLOB_STORAGE_URL` | Almacenamiento local / Azurite | Azure Blob (Hot) | Azure Blob (Hot + CDN) |
| `LOG_LEVEL` | `debug` | `info` | `warn` |
| `RATE_LIMIT_TTL` | `60` (seg) | `60` (seg) | `60` (seg) |
| `RATE_LIMIT_MAX` | `1000` | `200` | `100` |
| `CORS_ORIGINS` | `http://localhost:*` | `https://staging.nutriapp.com` | `https://app.nutriapp.com, https://admin.nutriapp.com` |
| `SENTRY_DSN` | Deshabilitado | DSN de Staging | DSN de Producción |

### Características por Entorno

| Característica | Dev | Staging | Producción |
|---|---|---|---|
| **Hot Reload** | ✅ | ❌ | ❌ |
| **Debug Logs** | ✅ | ✅ | ❌ |
| **Swagger UI** | ✅ | ✅ | ❌ |
| **Seed Data** | ✅ | ✅ (datos sintéticos) | ❌ |
| **SSL/TLS** | Opcional | ✅ | ✅ |
| **Backups Automáticos** | ❌ | ✅ (diarios) | ✅ (cada 6 horas) |
| **Auto-escalado** | ❌ | ❌ | ✅ |
| **CDN** | ❌ | ❌ | ✅ |
| **WAF** | ❌ | ❌ | ✅ |
| **Alertas de Monitoreo** | ❌ | Email | Email + SMS + PagerDuty |

---

## 5. Matriz de Compatibilidad de Versiones

La siguiente matriz define las versiones mínimas y máximas probadas para garantizar la estabilidad del sistema.

| Componente | Versión Mínima | Versión Recomendada | Versión Máxima Probada | Notas |
|---|---|---|---|---|
| **Node.js** | 20 LTS | 22 LTS | 22.x | Usar solo versiones LTS |
| **npm** | 10.0 | 10.9+ | 10.x | Incluido con Node.js |
| **React Native** | 0.74 | 0.76+ | 0.76.x | Sincronizar con Expo SDK |
| **Expo SDK** | 51 | 52+ | 52.x | Actualizar junto con React Native |
| **Next.js** | 14.0 | 14.2+ | 15.x | App Router obligatorio |
| **NestJS** | 10.0 | 10.4+ | 10.x | Verificar compatibilidad de plugins |
| **PostgreSQL** | 15.0 | 16.x | 17.x | Extensiones: uuid-ossp, pgcrypto |
| **Redis** | 7.0 | 7.4+ | 7.4.x | Módulos: RedisJSON, RediSearch (opcionales) |
| **Prisma** | 5.20 | 6.2+ | 6.x | Regenerar cliente tras actualizar |
| **TypeScript** | 5.3 | 5.5+ | 5.7.x | Consistente en todo el monorepo |
| **Docker** | 24.0 | 27+ | 27.x | Usar BuildKit habilitado |
| **iOS Target** | 16.0 | 17.0+ | 18.x | Requerido para HealthKit moderno |
| **Android Min SDK** | 24 (Android 7) | 26 (Android 8)+ | 35 (Android 15) | Expo configura automáticamente |

---

## 6. Justificación de Decisiones Tecnológicas

Cada tecnología fue evaluada contra alternativas relevantes. La siguiente tabla documenta las decisiones clave y su razonamiento.

| Decisión | Elegida | Alternativas Evaluadas | Justificación |
|---|---|---|---|
| **Framework Móvil** | React Native + Expo | Flutter, Kotlin Multiplatform, Swift/Kotlin nativo | React Native permite compartir TypeScript con el backend. Expo simplifica builds y acceso nativo. El ecosistema npm es el más grande. Flutter requiere aprender Dart sin beneficio claro para este caso de uso |
| **Estado Global (Móvil)** | Zustand | Redux Toolkit, MobX, Jotai, Recoil | Zustand ofrece API mínima sin boilerplate, excelente rendimiento y tamaño de bundle reducido (~1KB). Redux es excesivo para la complejidad de NutriApp. Jotai es atómico pero menos intuitivo para estado complejo |
| **Framework Backend** | NestJS | Express.js, Fastify, Hono, Adonis.js | NestJS provee arquitectura modular empresarial con inyección de dependencias, decoradores y ecosistema completo (swagger, throttler, guards). Express es demasiado minimalista. Fastify carece de estructura opinada |
| **ORM** | Prisma | TypeORM, Drizzle, Knex, Sequelize | Prisma tiene el mejor DX con schema declarativo, migraciones automáticas y cliente 100% tipado. TypeORM tiene problemas de mantenimiento. Drizzle es prometedor pero ecosistema aún inmaduro |
| **Base de Datos** | PostgreSQL | MySQL, MongoDB, CockroachDB | PostgreSQL es superior en: tipos de datos (JSON, arrays, enums), extensiones (PostGIS), rendimiento con queries complejas y cumplimiento ACID estricto. MongoDB no es ideal para datos relacionales como nutrición y usuarios |
| **Nube** | Azure | AWS, Google Cloud, Vercel | Azure ofrece $200 de crédito inicial, excelente integración con GitHub Actions, servicios gestionados competitivos en precio y soporte Enterprise en español para Latam. Azure for Startups disponible |
| **Backoffice Framework** | Next.js | Remix, Nuxt.js, Angular, Vite + React | Next.js 14 con App Router ofrece SSR, RSC, API routes y el ecosistema más maduro. Shadcn/UI se integra nativamente. Vercel como opción de hosting alternativa si se requiere |
| **IA Generativa** | Google Gemini | OpenAI GPT-4, Anthropic Claude, Llama 3 (self-hosted) | Gemini ofrece modelo multimodal (análisis de imágenes de comida), precios competitivos, SDK oficial para Node.js y buen rendimiento en español. Integración natural con el ecosistema Google (Fit API) |
| **Pagos** | Stripe + RevenueCat | PayPal, MercadoPago, Adapty | Stripe es el estándar de la industria con SDK robusto, webhooks confiables y documentación excepcional. RevenueCat abstrae la complejidad de las tiendas de apps y provee analytics de suscripciones |
| **Cola de Trabajos** | BullMQ | Agenda, RabbitMQ, AWS SQS | BullMQ usa Redis como backend (ya presente en el stack), tiene excelente API con TypeScript, soporte de reintentos, prioridades y dashboard de monitoreo (Bull Board). No requiere infraestructura adicional |
| **CI/CD** | GitHub Actions | GitLab CI, Jenkins, Azure DevOps Pipelines | Integración nativa con el repositorio GitHub, marketplace de actions extenso, runners gratuitos para open source, sintaxis YAML clara y buena documentación |
| **Testing E2E Móvil** | Detox | Appium, Maestro, Cavy | Detox está diseñado específicamente para React Native, sincroniza con animaciones y network automáticamente, y es mantenido activamente por Wix con soporte de la comunidad RN |

---

## 7. Estimación de Costos de Infraestructura

### Fase MVP (0 – 10,000 usuarios)

Estimación mensual en USD para la fase inicial de producto mínimo viable.

| Servicio Azure | Tier / SKU | Costo Estimado (USD/mes) | Notas |
|---|---|---|---|
| **App Service** | B1 (Básico) | ~$13 | 1 instancia, 1.75 GB RAM, SSL incluido |
| **Database for PostgreSQL** | Burstable B1ms | ~$25 | 1 vCPU, 2 GB RAM, 32 GB almacenamiento |
| **Azure Cache for Redis** | C0 Básico | ~$16 | 250 MB, sin SLA (aceptable para MVP) |
| **Blob Storage** | Hot (LRS) | ~$5 | ~50 GB de imágenes + transferencia |
| **Container Registry** | Básico | ~$5 | 10 GB almacenamiento de imágenes |
| **Application Insights** | Gratis (5 GB/mes) | $0 | Ingesta gratuita hasta 5 GB de logs |
| **Key Vault** | Estándar | ~$1 | 10,000 operaciones/mes incluidas |
| **GitHub Actions** | Gratis (2,000 min/mes) | $0 | Runners públicos gratuitos |
| **Dominio + DNS** | Azure DNS | ~$1 | Zona DNS + resolución |
| **Google Gemini API** | Pay-as-you-go | ~$15 | ~50K requests/mes con flash model |
| **Firebase (FCM)** | Gratis | $0 | Notificaciones push ilimitadas |
| | | | |
| **TOTAL ESTIMADO MVP** | | **~$81/mes** | |

### Fase de Escalamiento (10,000 – 100,000 usuarios)

Estimación mensual para la fase de crecimiento con servicios de grado producción.

| Servicio Azure | Tier / SKU | Costo Estimado (USD/mes) | Notas |
|---|---|---|---|
| **App Service** | P1v3 (Premium) | ~$108 | 2 instancias (auto-scale), 8 GB RAM, slots de deploy |
| **Database for PostgreSQL** | GP D2s_v3 (Propósito General) | ~$125 | 2 vCPU, 8 GB RAM, 128 GB, alta disponibilidad, backups PITR |
| **Azure Cache for Redis** | C1 Estándar | ~$40 | 1 GB, replicación, SLA 99.9% |
| **Blob Storage** | Hot (GRS) + CDN | ~$25 | ~500 GB, replicación geográfica, CDN Standard |
| **Container Registry** | Estándar | ~$20 | 100 GB, webhooks, geo-replicación |
| **Application Insights** | Pay-as-you-go | ~$15 | ~10 GB ingesta/mes |
| **Key Vault** | Estándar | ~$3 | Operaciones incrementadas |
| **Azure Front Door** | Estándar | ~$35 | WAF, balanceo global, SSL |
| **GitHub Actions** | Team plan | ~$4/usuario | Runners privados si se requiere |
| **Google Gemini API** | Pay-as-you-go | ~$60 | ~200K requests/mes |
| **Stripe** | 2.9% + $0.30/transacción | Variable | Solo se cobra por transacciones procesadas |
| **RevenueCat** | Starter (gratis hasta $2.5K MRR) | $0 – $99 | Escala con los ingresos de la app |
| | | | |
| **TOTAL ESTIMADO SCALE** | | **~$435 – $535/mes** | Sin incluir comisiones de pago |

### Ahorro con Reservas

| Recurso | Pago mensual | Reserva 1 año | Reserva 3 años | Ahorro máximo |
|---|---|---|---|---|
| App Service P1v3 | $108/mes | $75/mes | $55/mes | ~49% |
| PostgreSQL GP D2s_v3 | $125/mes | $87/mes | $62/mes | ~50% |
| Redis C1 | $40/mes | $32/mes | $25/mes | ~37% |

---

## 8. Anexos

### 8.1 Estructura del Monorepo (Propuesta)

```
nutriapp/
├── apps/
│   ├── mobile/              # React Native + Expo
│   │   ├── src/
│   │   │   ├── components/
│   │   │   ├── screens/
│   │   │   ├── navigation/
│   │   │   ├── hooks/
│   │   │   ├── stores/      # Zustand stores
│   │   │   ├── services/    # API clients
│   │   │   └── utils/
│   │   ├── app.json
│   │   └── package.json
│   │
│   └── web/                 # Next.js Backoffice
│       ├── src/
│       │   ├── app/          # App Router
│       │   ├── components/
│       │   │   └── ui/       # Shadcn/UI
│       │   ├── lib/
│       │   └── types/
│       └── package.json
│
├── packages/
│   ├── api/                 # NestJS Backend
│   │   ├── src/
│   │   │   ├── modules/
│   │   │   │   ├── auth/
│   │   │   │   ├── users/
│   │   │   │   ├── nutrition/
│   │   │   │   ├── meals/
│   │   │   │   ├── fitness/
│   │   │   │   ├── ai/
│   │   │   │   └── payments/
│   │   │   ├── common/
│   │   │   │   ├── guards/
│   │   │   │   ├── interceptors/
│   │   │   │   ├── filters/
│   │   │   │   └── decorators/
│   │   │   └── prisma/
│   │   ├── prisma/
│   │   │   ├── schema.prisma
│   │   │   └── migrations/
│   │   └── package.json
│   │
│   └── shared/              # Código compartido
│       ├── types/
│       ├── constants/
│       ├── validators/
│       └── package.json
│
├── infrastructure/
│   ├── docker/
│   │   ├── Dockerfile.api
│   │   ├── Dockerfile.web
│   │   └── docker-compose.yml
│   ├── terraform/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── environments/
│   └── scripts/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── deploy-staging.yml
│       └── deploy-production.yml
│
├── turbo.json               # Turborepo config
├── package.json
└── README.md
```

### 8.2 Estándares de Código

| Aspecto | Estándar |
|---|---|
| **Lenguaje** | TypeScript estricto (`strict: true`) en todo el proyecto |
| **Estilo de código** | ESLint + Prettier con configuración compartida |
| **Nombrado** | camelCase (variables/funciones), PascalCase (componentes/clases), UPPER_SNAKE_CASE (constantes) |
| **Commits** | Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, etc.) |
| **Branching** | Git Flow simplificado: `main`, `develop`, `feature/*`, `hotfix/*` |
| **Code Review** | Pull Request obligatorio con al menos 1 aprobación |
| **Documentación** | JSDoc para funciones públicas, README por módulo |

### 8.3 Métricas de Rendimiento Objetivo

| Métrica | Objetivo | Herramienta de Medición |
|---|---|---|
| **Tiempo de carga inicial (app)** | < 3 segundos | Expo Performance Monitor |
| **Tiempo de respuesta API (p95)** | < 200 ms | Azure Application Insights |
| **Tiempo de respuesta API (p99)** | < 500 ms | Azure Application Insights |
| **Uptime** | 99.9% (staging: 99.5%) | Azure Monitor |
| **Cobertura de tests** | > 80% (backend), > 70% (frontend) | Jest + Istanbul |
| **Lighthouse Score (web)** | > 90 (Performance, Accessibility) | Lighthouse CI |
| **Tamaño del bundle (app)** | < 25 MB (APK), < 50 MB (IPA) | EAS Build reports |
| **Crash-free rate** | > 99.5% | Sentry / Firebase Crashlytics |

---

> **📝 Nota:** Este documento debe actualizarse con cada cambio significativo en el stack tecnológico. Las actualizaciones menores de versiones no requieren revisión del documento a menos que introduzcan breaking changes.

> **🔄 Próxima revisión programada:** 2026-09-27 (trimestral)
