---
title: "PRD: NutriApp — Aplicación Integral de Vida Saludable y Fitness"
version: "2.0"
fecha: "2026-06-27"
estado: "En Revisión"
autor: "[Nombre del Product Owner / Equipo de Producto]"
revisores: "[Nombres de los revisores]"
aprobado_por: "[Pendiente de aprobación]"
---

# PRD: NutriApp — Aplicación Integral de Vida Saludable y Fitness

---

## Tabla de Contenidos

1. [Visión y Resumen del Producto](#1-visión-y-resumen-del-producto)
   - 1.1 [Declaración del Problema](#11-declaración-del-problema)
   - 1.2 [Público Objetivo](#12-público-objetivo)
   - 1.3 [Propuesta de Valor Única](#13-propuesta-de-valor-única)
   - 1.4 [Métricas de Éxito / KPIs Principales](#14-métricas-de-éxito--kpis-principales)
2. [Análisis Competitivo](#2-análisis-competitivo)
3. [Modelo de Negocio (Freemium)](#3-modelo-de-negocio-freemium)
   - 3.1 [Niveles de Suscripción](#31-niveles-de-suscripción)
   - 3.2 [Embudo de Conversión](#32-embudo-de-conversión)
   - 3.3 [Estimación de LTV](#33-estimación-de-ltv)
4. [Arquitectura y Stack Tecnológico](#4-arquitectura-y-stack-tecnológico)
5. [Funcionalidades Principales — Historias de Usuario](#5-funcionalidades-principales--historias-de-usuario)
   - 5.1 [Onboarding Dinámico y Perfilado](#51-onboarding-dinámico-y-perfilado)
   - 5.2 [Nutrición: Escáner de IA, Códigos de Barras y Gestor de Dieta](#52-nutrición-escáner-de-ia-códigos-de-barras-y-gestor-de-dieta)
   - 5.3 [Control de Hidratación Inteligente](#53-control-de-hidratación-inteligente)
   - 5.4 [Integración con Wearables e IoT](#54-integración-con-wearables-e-iot)
   - 5.5 [Módulo de Ejercicios y Videos](#55-módulo-de-ejercicios-y-videos)
   - 5.6 [Tracking de Running (GPS)](#56-tracking-de-running-gps)
   - 5.7 [Monitoreo de Sueño](#57-monitoreo-de-sueño)
6. [Backoffice y Panel de Administración Operativa](#6-backoffice-y-panel-de-administración-operativa)
   - 6.1 [Gestión de Contenido (CMS) y Multimedia](#61-gestión-de-contenido-cms-y-multimedia)
   - 6.2 [Gestión de Base de Datos de Nutrición](#62-gestión-de-base-de-datos-de-nutrición)
   - 6.3 [Dashboard de Analíticas y KPIs](#63-dashboard-de-analíticas-y-kpis)
   - 6.4 [Soporte y Gestión de Usuarios](#64-soporte-y-gestión-de-usuarios)
7. [Requisitos No Funcionales](#7-requisitos-no-funcionales)
8. [Consideraciones Legales, Privacidad y EULA](#8-consideraciones-legales-privacidad-y-eula)
9. [Fases de Lanzamiento (Roadmap)](#9-fases-de-lanzamiento-roadmap)
10. [Riesgos y Mitigaciones](#10-riesgos-y-mitigaciones)
11. [Métricas de Éxito y OKRs Trimestrales](#11-métricas-de-éxito-y-okrs-trimestrales)
12. [Dependencias y Supuestos](#12-dependencias-y-supuestos)

---

## 1. Visión y Resumen del Producto

Una aplicación móvil multiplataforma que centraliza la vida saludable del usuario, combinando nutrición inteligente, seguimiento de actividad física, hidratación y sueño. El objetivo es ofrecer una experiencia sin fricciones que analice los hábitos diarios y ofrezca planes adaptativos, incentivando la conversión a un modelo de suscripción Premium mediante funcionalidades impulsadas por inteligencia artificial y personalización avanzada.

**Visión a largo plazo:** Convertirse en el ecosistema de bienestar personal más completo del mercado hispanohablante, integrando datos de múltiples fuentes (wearables, IoT, registros manuales) en un solo lugar, con recomendaciones hiper-personalizadas impulsadas por IA.

### 1.1 Declaración del Problema

Actualmente, los usuarios interesados en llevar un estilo de vida saludable enfrentan los siguientes problemas:

- **Fragmentación de herramientas:** Necesitan múltiples aplicaciones para rastrear nutrición, ejercicio, hidratación y sueño, lo que genera fatiga de apps y datos aislados.
- **Barreras de registro alimentario:** El registro manual de comidas es tedioso y propenso a errores, lo que reduce la adherencia a largo plazo (>70% de abandono en los primeros 30 días según estudios del sector).
- **Falta de personalización real:** La mayoría de las aplicaciones ofrecen planes genéricos que no se adaptan al progreso, preferencias culturales ni restricciones dietéticas del usuario.
- **Desconexión de datos regionales:** Las bases de datos nutricionales están centradas en productos norteamericanos o europeos, ignorando alimentos y platos típicos de Latinoamérica y España.

### 1.2 Público Objetivo

| Segmento | Demografía | Motivación principal | Disposición de pago |
|---|---|---|---|
| **Principiantes en fitness** | 18-30 años, estudiantes y jóvenes profesionales | Quieren empezar a cuidarse pero no saben por dónde | Baja → conversión progresiva |
| **Entusiastas del gym** | 22-40 años, frecuentan gimnasios 3-5 veces/semana | Control preciso de macros y rendimiento | Alta |
| **Personas con objetivos de salud** | 30-55 años, buscan perder peso o gestionar condiciones como diabetes tipo 2 | Mejorar marcadores de salud con guía nutricional | Media-Alta |
| **Madres/padres activos** | 28-45 años, gestionan la alimentación familiar | Planificar comidas saludables para toda la familia | Media |
| **Corredores y deportistas amateur** | 20-45 años, practican running, ciclismo o deportes de resistencia | Tracking de GPS, calorías activas y recuperación | Alta |

**Mercado primario:** Usuarios hispanohablantes (Latinoamérica y España), con expansión futura al mercado anglosajón.

### 1.3 Propuesta de Valor Única

> **"Todo tu bienestar en un solo lugar, potenciado por IA, con sabor local."**

NutriApp se diferencia al combinar:

1. **IA multimodal (Gemini)** para reconocimiento visual de platos, eliminando la fricción del registro manual.
2. **Base de datos nutricional regional** que incluye alimentos y recetas típicas de Latinoamérica y España, no solo productos internacionales.
3. **Ecosistema unificado** (nutrición + ejercicio + hidratación + sueño + running) en una sola app, eliminando la necesidad de múltiples herramientas.
4. **Motor adaptativo** que ajusta entrenamientos y metas según el progreso real del usuario.
5. **Modelo freemium accesible**, democratizando el acceso a funcionalidades avanzadas que en competidores requieren suscripción desde el día 1.

### 1.4 Métricas de Éxito / KPIs Principales

| KPI | Objetivo Año 1 | Método de medición |
|---|---|---|
| Usuarios registrados | 100,000 | Analytics del backend |
| DAU / MAU (ratio de stickiness) | ≥ 25% | Firebase Analytics |
| Tasa de conversión Free → Premium | ≥ 5% | Embudo interno |
| Retención D7 | ≥ 40% | Análisis de cohortes |
| Retención D30 | ≥ 20% | Análisis de cohortes |
| NPS (Net Promoter Score) | ≥ 40 | Encuestas in-app |
| Precisión de reconocimiento IA (platos) | ≥ 85% | Auditoría del módulo Gemini |
| Tiempo promedio de sesión | ≥ 4 min | Firebase Analytics |
| Churn mensual Premium | ≤ 8% | Métricas de suscripción |

---

## 2. Análisis Competitivo

### Panorama del Mercado

El mercado global de aplicaciones de salud y fitness se valoró en ~USD 33 mil millones en 2025 y continúa en crecimiento. Los competidores directos de NutriApp son:

| Característica | **NutriApp** | **MyFitnessPal** | **Yazio** | **FatSecret** | **Lifesum** |
|---|---|---|---|---|---|
| Registro por código de barras | ✅ Gratuito | ✅ Gratuito | ✅ Gratuito | ✅ Gratuito | ✅ Gratuito |
| Reconocimiento visual IA | ✅ Premium (Gemini) | ❌ | ❌ | ❌ | ⚠️ Limitado |
| Base de datos regional (LATAM) | ✅ Curada manualmente | ⚠️ Parcial | ⚠️ Parcial | ⚠️ Parcial | ❌ Limitada |
| Tracking de hidratación | ✅ Inteligente | ⚠️ Básico | ✅ | ❌ | ✅ |
| Tracking de ejercicio con video | ✅ Biblioteca propia | ❌ | ⚠️ Básico | ❌ | ⚠️ Básico |
| Tracking GPS para running | ✅ Integrado | ❌ | ❌ | ❌ | ❌ |
| Monitoreo de sueño | ✅ | ❌ | ⚠️ Premium | ❌ | ⚠️ Premium |
| Motor de entrenamiento adaptativo | ✅ Premium | ❌ | ❌ | ❌ | ❌ |
| Integración con wearables | ✅ HealthKit + Google Fit | ✅ Amplia | ✅ | ⚠️ Limitada | ✅ |
| Ecosistema todo-en-uno | ✅ | ❌ Solo nutrición | ⚠️ Parcial | ❌ Solo nutrición | ⚠️ Parcial |
| Precio Premium (mensual) | ~$5.99 USD | ~$9.99 USD | ~$6.99 USD | Gratuito con anuncios | ~$7.99 USD |
| Idioma nativo en español | ✅ Prioridad | ✅ Traducción | ✅ Traducción | ✅ Traducción | ✅ Traducción |

### Ventajas Competitivas Clave de NutriApp

1. **Precio competitivo** con más funcionalidades que competidores más caros.
2. **Enfoque en el mercado hispanohablante** con base de datos nutricional curada para la región.
3. **Ecosistema completo** que elimina la necesidad de 3-4 apps separadas.
4. **IA de vanguardia** (Gemini) para reconocimiento visual, superando las capacidades de la competencia.

---

## 3. Modelo de Negocio (Freemium)

### 3.1 Niveles de Suscripción

#### 🆓 Plan Gratuito

- Acceso al registro manual de alimentos
- Escaneo de códigos de barras (Open Food Facts)
- Seguimiento básico de agua (meta fija diaria)
- Rutinas de ejercicio estándar en video (biblioteca básica)
- Tracking GPS manual
- Registro de sueño básico
- Anuncios no intrusivos (banner inferior)

#### ⭐ Plan Premium ($5.99 USD/mes o $49.99 USD/año)

- Todo lo incluido en el plan gratuito, **sin anuncios**
- Escaneo de platos con cámara mediante IA multimodal (Gemini API)
- Planes de entrenamiento adaptativos según progreso
- Integración automática con wearables (sincronización continua)
- Analíticas avanzadas (tendencias semanales, informes exportables)
- Ajuste dinámico de metas de hidratación (según entrenamiento y clima)
- Soporte prioritario

#### 🏢 Plan Familiar ($8.99 USD/mes — hasta 4 miembros) *(Fase futura)*

- Todas las funcionalidades Premium
- Dashboard familiar compartido
- Planificador de comidas familiar
- Controles parentales

### 3.2 Embudo de Conversión

```
Descarga (100%)
    ↓
Registro + Onboarding (75%)
    ↓
Uso activo semana 1 — se muestra paywall contextual (50%)
    ↓
Prueba gratuita Premium de 7 días (15%)
    ↓
Conversión a Premium (5-7%)
    ↓
Retención Premium mes 3+ (60% de convertidos)
```

**Estrategias de conversión:**

- **Paywall contextual:** Se muestra al intentar usar una función Premium (ej. escanear un plato con la cámara), mostrando un preview de lo que la IA puede hacer.
- **Trial de 7 días:** Acceso completo sin tarjeta de crédito al finalizar el onboarding.
- **Notificaciones de valor:** Recordatorios personalizados que muestran qué funcionalidades Premium mejorarían los resultados del usuario.
- **Descuento de aniversario:** Oferta especial al cumplir 30 días como usuario gratuito.

### 3.3 Estimación de LTV

| Variable | Valor estimado |
|---|---|
| ARPU mensual (Premium) | $5.99 USD |
| Churn mensual esperado | 8% |
| Vida media del suscriptor | ~12.5 meses |
| **LTV estimado** | **~$74.88 USD** |
| CAC objetivo | ≤ $15 USD |
| **Ratio LTV/CAC objetivo** | **≥ 5:1** |

> **Nota:** Estas estimaciones se ajustarán trimestralmente con datos reales post-lanzamiento. El plan anual ($49.99) incentiva la retención y eleva el LTV efectivo.

---

## 4. Arquitectura y Stack Tecnológico

> 📄 **Referencia detallada:** La documentación completa del stack tecnológico, decisiones de arquitectura, diagramas de infraestructura y justificaciones técnicas se encuentra en el documento dedicado [STACK_TECNOLOGICO.md](./STACK_TECNOLOGICO.md).

**Resumen de alto nivel:**

| Capa | Tecnología |
|---|---|
| Frontend Móvil | React Native con Expo |
| Frontend Web (Backoffice) | React / Next.js |
| Backend / API | NestJS con TypeScript (RBAC) |
| Base de Datos | PostgreSQL con Prisma ORM |
| Infraestructura | Docker → Microsoft Azure (App Service, Azure SQL, Blob Storage) |
| IA / ML | Google Gemini API (reconocimiento visual multimodal) |
| Datos Nutricionales | Open Food Facts API (código abierto) |
| Integraciones de Salud | Apple HealthKit (iOS) + Google Fit API (Android) |

---

## 5. Funcionalidades Principales — Historias de Usuario

### 5.1 Onboarding Dinámico y Perfilado

**Descripción:** Flujo inicial para capturar edad, peso, altura, género, nivel de actividad física, restricciones alimentarias y objetivo principal. La app calcula el TMB (Tasa Metabólica Basal) y sugiere un plan gratuito básico, presentando un *paywall* destacando los beneficios del plan Premium.

---

**HU-001: Registro e ingreso de perfil**

> *Como* usuario nuevo, *quiero* crear mi cuenta e ingresar mis datos personales (edad, peso, altura, género y nivel de actividad), *para* que la app pueda calcular mis necesidades calóricas diarias.

**Criterios de aceptación:**
- [ ] El usuario puede registrarse con email/contraseña o mediante Google/Apple Sign-In.
- [ ] Todos los campos del perfil son obligatorios para avanzar.
- [ ] El sistema calcula automáticamente el TMB usando la fórmula de Mifflin-St Jeor.
- [ ] El perfil se guarda correctamente en la base de datos y es editable posteriormente.
- [ ] El flujo completo de onboarding se completa en menos de 3 minutos.

---

**HU-002: Selección de objetivo y restricciones**

> *Como* usuario nuevo, *quiero* seleccionar mi objetivo principal (perder peso, mantener, ganar masa) y mis restricciones alimentarias (vegetariano, vegano, sin gluten, etc.), *para* recibir recomendaciones personalizadas desde el primer día.

**Criterios de aceptación:**
- [ ] Se presentan al menos 3 objetivos principales para elegir.
- [ ] Se ofrecen al menos 6 opciones de restricciones alimentarias (selección múltiple).
- [ ] La app ajusta el plan calórico sugerido en función del objetivo seleccionado.
- [ ] Al finalizar, se muestra un resumen del plan sugerido antes de confirmar.

---

**HU-003: Presentación del paywall Premium**

> *Como* usuario gratuito, *quiero* entender claramente qué funcionalidades ofrece el plan Premium, *para* tomar una decisión informada sobre si suscribirme.

**Criterios de aceptación:**
- [ ] Se presenta un paywall visualmente atractivo al finalizar el onboarding.
- [ ] Se listan al menos 5 beneficios Premium con iconografía clara.
- [ ] El usuario puede omitir el paywall y continuar con el plan gratuito sin fricciones.
- [ ] Se ofrece la opción de prueba gratuita de 7 días.

---

### 5.2 Nutrición: Escáner de IA, Códigos de Barras y Gestor de Dieta

**Flujo Premium (Visión Artificial):** El usuario toma una foto a su plato. React Native comprime la imagen y la envía a NestJS. El backend consulta la API de Gemini mediante un *system prompt* estricto para que devuelva un objeto JSON estructurado con los alimentos identificados, gramos estimados, macros y un "nivel de confianza". Si la confianza es alta, se registra automáticamente; si es baja, se solicita confirmación al usuario.

**Flujo Gratuito/Universal (Escáner de Códigos de Barras):** Uso de la cámara para escanear productos envasados. NestJS consulta la API de Open Food Facts para obtener la información nutricional exacta, aprovechando su extensa base de datos comunitaria para identificar productos de supermercados locales y regionales sin incurrir en costos de licenciamiento corporativo.

**Gestor Diario:** Dashboard de progreso calórico y de macronutrientes, con opción de edición manual precisa.

---

**HU-004: Escaneo de código de barras**

> *Como* usuario (gratuito o Premium), *quiero* escanear el código de barras de un producto envasado con la cámara de mi teléfono, *para* registrar automáticamente su información nutricional sin tener que escribirla manualmente.

**Criterios de aceptación:**
- [ ] La cámara se activa con un solo toque desde la pantalla de registro de alimentos.
- [ ] El sistema consulta Open Food Facts y muestra los datos nutricionales en menos de 3 segundos.
- [ ] Si el producto no se encuentra, se ofrece la opción de registrarlo manualmente.
- [ ] El usuario puede ajustar la cantidad/porción antes de confirmar el registro.
- [ ] Los datos registrados se reflejan inmediatamente en el dashboard calórico diario.

---

**HU-005: Reconocimiento visual de platos con IA**

> *Como* usuario Premium, *quiero* tomar una foto de mi plato de comida y que la IA identifique los alimentos, estime las porciones y calcule los macronutrientes, *para* registrar mi comida de forma rápida y precisa sin búsquedas manuales.

**Criterios de aceptación:**
- [ ] La foto se comprime antes de enviarla al backend (máx. 1 MB).
- [ ] Gemini devuelve un JSON estructurado con: alimentos, gramos estimados, calorías, proteínas, carbohidratos y grasas.
- [ ] Si el nivel de confianza es ≥ 80%, se registra automáticamente con opción de editar.
- [ ] Si el nivel de confianza es < 80%, se solicita confirmación al usuario antes de registrar.
- [ ] El tiempo de respuesta total (foto → resultado) no excede los 5 segundos en condiciones normales de red.
- [ ] La función está bloqueada para usuarios gratuitos, mostrando el paywall.

---

**HU-006: Dashboard nutricional diario**

> *Como* usuario, *quiero* ver un resumen visual de mis calorías y macronutrientes consumidos vs. mi objetivo diario, *para* tomar mejores decisiones alimentarias durante el resto del día.

**Criterios de aceptación:**
- [ ] Se muestra un gráfico circular o de barras con el progreso calórico.
- [ ] Se desglosan macros (proteínas, carbohidratos, grasas) con porcentajes.
- [ ] El usuario puede editar o eliminar alimentos registrados previamente.
- [ ] Se muestra un historial semanal accesible desde el dashboard.

---

### 5.3 Control de Hidratación Inteligente

**Descripción:** Tracker con botones de acceso rápido y notificaciones push. Ajuste dinámico de metas en el plan Premium según intensidad del entrenamiento o clima local.

---

**HU-007: Registro rápido de hidratación**

> *Como* usuario, *quiero* registrar mi consumo de agua con un solo toque usando botones predefinidos (250 ml, 500 ml, vaso personalizado), *para* mantener un seguimiento preciso de mi hidratación sin interrumpir mi rutina.

**Criterios de aceptación:**
- [ ] Se ofrecen al menos 3 tamaños predefinidos de un solo toque.
- [ ] El usuario puede agregar un tamaño personalizado.
- [ ] Se muestra una barra de progreso visual con el porcentaje de meta cumplida.
- [ ] Se envían notificaciones push configurables para recordar beber agua.

---

### 5.4 Integración con Wearables e IoT

**Descripción:** Conexión con Apple Health y Google Fit para extraer pasos, ritmo cardíaco y calorías activas, centralizándolos en el dashboard.

---

**HU-008: Sincronización con wearables**

> *Como* usuario Premium, *quiero* conectar mi smartwatch o pulsera fitness para que mis datos de pasos, ritmo cardíaco y calorías activas se importen automáticamente, *para* tener una vista unificada de toda mi actividad sin registro manual.

**Criterios de aceptación:**
- [ ] Se soporta conexión con Apple HealthKit (iOS) y Google Fit (Android).
- [ ] Los datos se sincronizan automáticamente cada 15 minutos (Premium) o bajo demanda (gratuito).
- [ ] Los datos importados se integran en el dashboard principal sin duplicación.
- [ ] El usuario puede desconectar el wearable en cualquier momento desde la configuración.

---

### 5.5 Módulo de Ejercicios y Videos

**Plan Gratuito:** Biblioteca de rutinas genéricas con videos demostrativos.

**Plan Premium (Adaptativo):** Calendario semanal. El backend ajusta la dificultad de las rutinas basándose en el feedback de esfuerzo percibido (1 al 10) que ingresa el usuario post-entrenamiento.

---

**HU-009: Acceso a biblioteca de ejercicios**

> *Como* usuario gratuito, *quiero* explorar y seguir rutinas de ejercicio en video organizadas por grupo muscular y dificultad, *para* entrenar de forma guiada sin necesidad de un entrenador personal.

**Criterios de aceptación:**
- [ ] Los videos se reproducen en streaming sin necesidad de descarga previa.
- [ ] Se pueden filtrar por grupo muscular, dificultad y duración.
- [ ] Cada rutina muestra: duración estimada, músculos trabajados y calorías estimadas.
- [ ] El usuario puede marcar rutinas como favoritas.

---

**HU-010: Entrenamiento adaptativo**

> *Como* usuario Premium, *quiero* que la app genere un calendario semanal de entrenamiento que se ajuste automáticamente según mi feedback de esfuerzo, *para* progresar de forma segura y efectiva sin estancarme.

**Criterios de aceptación:**
- [ ] Tras cada entrenamiento, se solicita un rating de esfuerzo percibido (RPE, 1-10).
- [ ] El algoritmo incrementa la dificultad si el RPE promedio es ≤ 5 durante 2 semanas.
- [ ] El algoritmo reduce la dificultad si el RPE promedio es ≥ 8 durante 1 semana.
- [ ] El calendario semanal se genera cada domingo a las 00:00 (hora local del usuario).

---

### 5.6 Tracking de Running (GPS)

**Descripción:** Trazado de ruta en mapa, cálculo de distancia, ritmo y calorías usando geolocalización en segundo plano.

---

**HU-011: Tracking de carrera con GPS**

> *Como* corredor, *quiero* iniciar una sesión de running que trace mi ruta en el mapa, calcule la distancia recorrida, mi ritmo promedio y las calorías quemadas, *para* monitorear mi rendimiento y progresión a lo largo del tiempo.

**Criterios de aceptación:**
- [ ] La ruta se dibuja en tiempo real sobre un mapa (MapView).
- [ ] Se muestran en pantalla: distancia, ritmo actual, ritmo promedio y tiempo transcurrido.
- [ ] El GPS funciona en segundo plano sin detener el tracking.
- [ ] Al finalizar, se muestra un resumen con mapa de la ruta y estadísticas completas.
- [ ] Las sesiones se guardan en el historial y son consultables.

---

### 5.7 Monitoreo de Sueño

**Descripción:** Lectura de fases de sueño desde wearables o registro manual.

---

**HU-012: Registro y análisis de sueño**

> *Como* usuario, *quiero* registrar mis horas de sueño (manualmente o desde mi wearable) y ver análisis de la calidad de mi descanso, *para* entender cómo el sueño impacta mi rendimiento y salud.

**Criterios de aceptación:**
- [ ] El usuario puede registrar manualmente hora de acostarse y hora de despertar.
- [ ] Si hay wearable conectado, se importan automáticamente las fases de sueño (ligero, profundo, REM).
- [ ] Se muestra un score de calidad de sueño (0-100).
- [ ] Se genera una gráfica semanal con tendencia de horas dormidas.

---

## 6. Backoffice y Panel de Administración Operativa

### 6.1 Gestión de Contenido (CMS) y Multimedia

- **Biblioteca de Ejercicios:** Interfaz para subir nuevos videos de rutinas a Azure Blob Storage.
- **Sistema de Etiquetado:** Asignación de metadatos (grupo muscular, dificultad). El algoritmo adaptativo utilizará estas etiquetas para armar las rutinas Premium.

### 6.2 Gestión de Base de Datos de Nutrición

- **Curación del Catálogo:** Herramientas para complementar la información de Open Food Facts, agregar alimentos locales faltantes o corregir macros.
- **Auditoría IA:** Panel para revisar fotos subidas (anonimizadas) y la respuesta en JSON de Gemini, permitiendo refinar los *prompts* en el código de NestJS si el reconocimiento falla en platos típicos específicos.

### 6.3 Dashboard de Analíticas y KPIs

- **Métricas de Uso y Costos:** Visualización de DAU, MAU y monitoreo del volumen de peticiones a la API de Gemini para controlar el presupuesto de infraestructura.
- **Métricas de Negocio:** Embudo de conversión y tasas de retención/churn.

### 6.4 Soporte y Gestión de Usuarios

- **Visualización y Moderación:** Búsqueda de cuentas, asistencia técnica, reseteo de credenciales y aplicación de cortesías.

---

## 7. Requisitos No Funcionales

### 7.1 Rendimiento

| Métrica | Objetivo |
|---|---|
| Tiempo de carga inicial de la app | ≤ 3 segundos |
| Latencia de respuesta de API (P95) | ≤ 500 ms |
| Latencia de reconocimiento IA (P95) | ≤ 5 segundos |
| FPS en animaciones y transiciones | ≥ 60 fps |
| Tamaño del binario de la app (APK/IPA) | ≤ 80 MB |

### 7.2 Seguridad

- Autenticación con JWT (tokens de corta duración) + refresh tokens seguros.
- Comunicaciones cifradas con TLS 1.3 en todas las rutas.
- Almacenamiento de contraseñas con bcrypt (factor de costo ≥ 12).
- Implementación de RBAC (Role-Based Access Control) en el backend.
- Rate limiting en endpoints públicos y de IA para prevenir abuso.
- Las imágenes enviadas a Gemini se procesan en memoria y no se almacenan en disco más allá del periodo de auditoría (máx. 30 días).
- Auditoría de seguridad trimestral y pruebas de penetración anuales.

### 7.3 Escalabilidad

- Arquitectura horizontal: el backend debe soportar escalado de instancias en Azure App Service.
- La base de datos debe soportar al menos 500,000 usuarios sin degradación significativa.
- Uso de caching (Redis) para consultas frecuentes a Open Food Facts.
- CDN (Azure CDN) para distribución de contenido estático y videos.

### 7.4 Disponibilidad

- SLA objetivo: **99.5% de uptime** mensual.
- Estrategia de despliegue blue-green para evitar downtime en actualizaciones.
- Backups automatizados de la base de datos cada 6 horas con retención de 30 días.
- Monitoreo con alertas automáticas (Azure Monitor + PagerDuty o similar).

### 7.5 Accesibilidad

- Cumplimiento de WCAG 2.1 nivel AA en la app móvil y el backoffice.
- Soporte para lectores de pantalla (VoiceOver en iOS, TalkBack en Android).
- Contraste mínimo de 4.5:1 en todos los textos.
- Tamaño mínimo de áreas táctiles: 44x44 puntos.
- Soporte para modo oscuro y modo claro.

---

## 8. Consideraciones Legales, Privacidad y EULA

### 8.1 Consentimiento y Tratamiento de Datos

- **Consentimiento Explícito:** Aceptación obligatoria del tratamiento de datos personales y biométricos en el onboarding. Se requiere consentimiento granular (por finalidad de uso) antes de recopilar cualquier dato.
- **Anonimización y Retención:** El EULA debe aclarar que los datos (fotos de platos) procesados por la IA estarán disociados de la identidad del usuario. Opción clara para exportar o eliminar la cuenta permanentemente.

### 8.2 Cumplimiento GDPR / Protección de Datos

| Requisito GDPR | Implementación en NutriApp |
|---|---|
| **Derecho de acceso (Art. 15)** | Panel en la app donde el usuario puede ver todos sus datos almacenados. |
| **Derecho de rectificación (Art. 16)** | Posibilidad de editar todos los datos del perfil en cualquier momento. |
| **Derecho de supresión (Art. 17)** | Botón "Eliminar mi cuenta" que borra todos los datos en un plazo máximo de 72 horas. |
| **Derecho a la portabilidad (Art. 20)** | Exportación de datos en formato JSON/CSV descargable desde la configuración. |
| **Minimización de datos (Art. 5)** | Solo se recopilan los datos estrictamente necesarios para la funcionalidad. |
| **Privacidad por diseño (Art. 25)** | Cifrado end-to-end de datos sensibles; pseudonimización en procesos de analítica. |
| **Registro de actividades (Art. 30)** | Log de todos los procesamientos de datos personales, auditable. |
| **Notificación de brechas (Art. 33)** | Protocolo interno para notificar a la autoridad de protección de datos en ≤72 horas y a los usuarios afectados sin dilación. |
| **DPO (Delegado de Protección de Datos)** | Designación de un DPO (obligatorio si se procesan datos de salud a gran escala). |

### 8.3 Almacenamiento y Transmisión de Datos de Salud

- Los datos biométricos y de salud (peso, sueño, ritmo cardíaco) se clasifican como datos de **categoría especial** bajo GDPR Art. 9.
- Se requiere consentimiento **explícito e informado** específico para estos datos, separado del consentimiento general.
- Todos los datos de salud se almacenan cifrados en reposo (AES-256) en Azure SQL.
- Las transmisiones de datos de salud utilizan canales cifrados dedicados.

### 8.4 Disclaimer de Salud

- Cláusula prominente que especifica que la app **no es un dispositivo médico** y no sustituye el consejo médico profesional.
- Las recomendaciones nutricionales y de ejercicio son orientativas y se basan en fórmulas generales.
- Se recomienda al usuario consultar con un profesional de salud antes de iniciar cualquier plan.

### 8.5 Regulaciones Regionales

- **LATAM:** Cumplimiento de leyes locales de protección de datos (Ley Federal de Protección de Datos México, LGPD Brasil, Ley 1581 Colombia).
- **España/UE:** Cumplimiento total del RGPD y la LOPDGDD.
- **App Store / Google Play:** Adherencia a las políticas de privacidad y datos de salud de ambas tiendas.

---

## 9. Fases de Lanzamiento (Roadmap)

### Fase 1 — MVP (Meses 1 a 3)

**Objetivo:** Validar la propuesta de valor core con usuarios reales.

| Entregable | Descripción |
|---|---|
| Onboarding completo | Registro, perfilado y cálculo de TMB |
| Registro manual de alimentos | Búsqueda y registro manual con base de datos |
| Escáner de códigos de barras | Integración con Open Food Facts API |
| Tracker de hidratación | Registro con botones rápidos y notificaciones |
| Biblioteca de videos | Rutinas genéricas con streaming desde Azure Blob |
| Panel Backoffice básico | Gestión de contenido y usuarios |
| Infraestructura base | CI/CD, staging y producción en Azure |

**Hito:** Lanzamiento en TestFlight (iOS) y Google Play Beta.

**Equipo estimado:**
- 1 Product Manager
- 2 Desarrolladores React Native (Frontend Móvil)
- 2 Desarrolladores NestJS (Backend)
- 1 Diseñador UI/UX
- 1 QA Engineer

---

### Fase 2 — Intermedia (Meses 3 a 5)

**Objetivo:** Ampliar la propuesta de valor y monetizar.

| Entregable | Descripción |
|---|---|
| Tracking GPS para running | Geolocalización en segundo plano con mapa |
| Integración con wearables | HealthKit + Google Fit (pasos, sueño, ritmo cardíaco) |
| Pasarela de pago | Suscripciones Premium vía Apple IAP y Google Play Billing |
| Dashboard de KPIs | Métricas de negocio y conversión en el Backoffice |
| Monitoreo de sueño | Registro manual + importación de wearables |

**Hito:** Lanzamiento público en App Store y Google Play. Primeras suscripciones Premium.

**Equipo estimado (adicional):**
- +1 Desarrollador React Native
- +1 Especialista en integraciones (wearables/pagos)
- 1 Data Analyst

---

### Fase 3 — Premium / IA (Meses 5 a 7)

**Objetivo:** Diferenciar con IA y aumentar retención Premium.

| Entregable | Descripción |
|---|---|
| Reconocimiento visual con Gemini | Escaneo de platos con IA multimodal |
| Motor de entrenamiento adaptativo | Algoritmo que ajusta rutinas según RPE |
| Auditoría de IA en Backoffice | Panel para revisar y refinar la precisión del reconocimiento |
| Analíticas avanzadas para usuarios | Tendencias, informes exportables y recomendaciones |

**Hito:** Feature complete del plan Premium. Inicio de campañas de adquisición pagadas.

**Equipo estimado (adicional):**
- +1 Ingeniero ML / IA
- +1 Desarrollador Backend senior (optimización)

---

### Fase 4 — Crecimiento y Expansión (Meses 7 a 12) *(Proyección)*

**Objetivo:** Escalar usuario base y expandir mercado.

| Entregable | Descripción |
|---|---|
| Internacionalización (i18n) | Soporte para inglés y portugués |
| Plan Familiar | Dashboard compartido y planificador de comidas |
| Gamificación | Logros, rachas y sistema de puntos |
| Comunidad | Feed social para compartir recetas y logros |
| Expansión de base de datos nutricional | Cobertura de productos de nuevos mercados |

**Hito:** 100,000 usuarios registrados. Evaluación de Series A.

---

## 10. Riesgos y Mitigaciones

| # | Riesgo | Probabilidad | Impacto | Estrategia de Mitigación |
|---|---|---|---|---|
| R1 | **Costos de API de Gemini escalan desproporcionadamente** al aumentar la base de usuarios Premium | Media | Alto | Implementar caché agresivo de respuestas similares. Establecer límites de uso diario por usuario. Monitorear costos en tiempo real con alertas en el dashboard de Backoffice. Negociar tarifas por volumen con Google. |
| R2 | **Baja precisión del reconocimiento visual** en platos típicos latinoamericanos | Alta | Alto | Crear un dataset de validación con platos regionales. Iterar los prompts de Gemini con un proceso de auditoría continua. Permitir corrección por el usuario y usar esos datos para mejorar. |
| R3 | **Rechazo en App Store / Google Play** por políticas de datos de salud | Baja | Crítico | Revisar las guidelines de ambas tiendas antes de cada release. Incluir todos los disclaimers médicos requeridos. Mantener documentación legal actualizada. |
| R4 | **Dependencia de Open Food Facts** para datos nutricionales (servicio comunitario sin SLA) | Media | Medio | Implementar caché local robusto de productos consultados. Desarrollar base de datos propia complementaria. Tener procedimiento de fallback al registro manual si la API no responde. |
| R5 | **Tasa de conversión Free → Premium inferior al 5%** | Media | Alto | A/B testing continuo del paywall y la experiencia de trial. Iterar la propuesta de valor Premium basándose en feedback de usuarios. Implementar estrategias de engagement (rachas, notificaciones de valor). |
| R6 | **Problemas de latencia en GPS en segundo plano** que afectan la experiencia de running | Media | Medio | Optimizar el uso de batería con algoritmos de geolocalización eficientes. Probar exhaustivamente en dispositivos de gama media-baja. Ofrecer modo de baja precisión como fallback. |
| R7 | **Brecha de seguridad o filtración de datos de salud** | Baja | Crítico | Auditorías de seguridad trimestrales. Pruebas de penetración anuales. Plan de respuesta a incidentes documentado. Cifrado end-to-end de datos sensibles. Seguro de ciberseguridad. |
| R8 | **Dificultad para reclutar talento técnico especializado** (IA, React Native, NestJS) | Media | Medio | Comenzar reclutamiento desde el día 0. Considerar colaboradores remotos. Documentar la arquitectura para facilitar la incorporación. Evaluar outsourcing parcial para la Fase 1. |

---

## 11. Métricas de Éxito y OKRs Trimestrales

### Q1 (Meses 1-3) — Lanzamiento MVP

| Objetivo | Resultado Clave | Meta |
|---|---|---|
| Validar producto con usuarios reales | Usuarios beta registrados | 1,000 |
| | Tasa de completitud del onboarding | ≥ 70% |
| | NPS de usuarios beta | ≥ 30 |
| Construir base técnica sólida | Cobertura de tests unitarios del backend | ≥ 70% |
| | Uptime del entorno de staging | ≥ 99% |

### Q2 (Meses 4-6) — Lanzamiento Público y Monetización

| Objetivo | Resultado Clave | Meta |
|---|---|---|
| Adquirir usuarios orgánicos | Descargas totales (App Store + Google Play) | 15,000 |
| | DAU / MAU (stickiness) | ≥ 20% |
| Validar modelo de monetización | Tasa de conversión Free → Premium | ≥ 3% |
| | Ingresos recurrentes mensuales (MRR) | $2,000 USD |
| Garantizar calidad del producto | Rating promedio en stores | ≥ 4.2 ⭐ |
| | Crash rate | ≤ 1% |

### Q3 (Meses 7-9) — Crecimiento y Retención

| Objetivo | Resultado Clave | Meta |
|---|---|---|
| Escalar base de usuarios | Usuarios registrados totales | 50,000 |
| Mejorar retención | Retención D30 | ≥ 25% |
| | Churn mensual Premium | ≤ 10% |
| Optimizar IA | Precisión de reconocimiento visual (platos LATAM) | ≥ 80% |
| | Tiempo promedio de respuesta de Gemini | ≤ 4 segundos |

### Q4 (Meses 10-12) — Escalamiento y Expansión

| Objetivo | Resultado Clave | Meta |
|---|---|---|
| Alcanzar masa crítica | Usuarios registrados totales | 100,000 |
| | DAU | 10,000 |
| Maximizar ingresos | MRR | $15,000 USD |
| | LTV/CAC ratio | ≥ 4:1 |
| | Tasa de conversión Free → Premium | ≥ 5% |
| Preparar expansión | Lanzamiento de versión en inglés (beta) | ✅ |
| | Base de datos nutricional: cobertura de productos +2 nuevos mercados | ✅ |

---

## 12. Dependencias y Supuestos

### Dependencias Externas

| Dependencia | Tipo | Riesgo | Plan alternativo |
|---|---|---|---|
| **Google Gemini API** | Servicio de IA de terceros | Cambios en precios, disponibilidad o términos de uso | Evaluar alternativas (OpenAI Vision, Claude) como backup. Abstraer la capa de IA en el backend. |
| **Open Food Facts API** | Base de datos nutricional de código abierto | Sin SLA formal; datos comunitarios con posibles errores | Caché local + base de datos propia complementaria. |
| **Apple HealthKit / Google Fit** | APIs de plataforma | Cambios en permisos o deprecación de endpoints | Seguir las release notes de cada plataforma. Mantener actualizada la integración. |
| **Microsoft Azure** | Proveedor de infraestructura cloud | Dependencia de un solo proveedor (vendor lock-in) | Usar Docker para portabilidad. Diseñar la arquitectura con abstracciones que permitan migración. |
| **Apple IAP / Google Play Billing** | Pasarelas de pago | Comisiones del 15-30% | Evaluar métodos de pago alternativos (Stripe) para suscripciones web. |

### Supuestos

1. **El mercado hispanohablante tiene suficiente demanda** para una app de bienestar integral con enfoque regional.
2. **Gemini API mantendrá precios competitivos** para procesamiento de imágenes en los próximos 12-18 meses.
3. **Open Food Facts tiene cobertura aceptable** de productos en los mercados objetivo (México, Colombia, España, Argentina).
4. **Los usuarios están dispuestos a pagar** ~$5.99 USD/mes por funcionalidades Premium diferenciadas.
5. **El equipo inicial de 8-10 personas** es suficiente para entregar el MVP en 3 meses.
6. **Los wearables con HealthKit/Google Fit** tienen una penetración significativa en el público objetivo.
7. **Las regulaciones de datos de salud** no cambiarán drásticamente en los mercados objetivo durante el primer año.

---

> **Nota final:** Este PRD es un documento vivo que se actualizará iterativamente conforme avance el desarrollo y se obtenga feedback de usuarios y stakeholders. Las decisiones de producto deben validarse con datos antes de comprometer recursos significativos.