# Documento de Casos de Uso — NutriApp

---

| Campo             | Detalle                                              |
| ----------------- | ---------------------------------------------------- |
| **Proyecto**      | NutriApp — Aplicación Integral de Vida Saludable     |
| **Versión**       | 1.0                                                  |
| **Fecha**         | 2026-06-27                                           |
| **Estado**        | Borrador                                             |
| **Autor**         | Equipo de Producto NutriApp                          |
| **Tecnología**    | React Native (Expo), Next.js, NestJS, PostgreSQL, Azure |

---

## Tabla de Contenidos

1. [Introducción](#1-introducción)
2. [Identificación de Actores](#2-identificación-de-actores)
3. [Diagrama de Relaciones entre Actores](#3-diagrama-de-relaciones-entre-actores)
4. [Casos de Uso por Módulo](#4-casos-de-uso-por-módulo)
   - 4.1 [Autenticación y Onboarding](#41-autenticación-y-onboarding)
   - 4.2 [Nutrición](#42-nutrición)
   - 4.3 [Hidratación](#43-hidratación)
   - 4.4 [Ejercicio](#44-ejercicio)
   - 4.5 [Running / GPS](#45-running--gps)
   - 4.6 [Sueño](#46-sueño)
   - 4.7 [Wearables](#47-wearables)
   - 4.8 [Suscripción](#48-suscripción)
   - 4.9 [Backoffice](#49-backoffice)
   - 4.10 [Notificaciones](#410-notificaciones)
5. [Diagrama General de Casos de Uso](#5-diagrama-general-de-casos-de-uso)
6. [Matriz de Trazabilidad](#6-matriz-de-trazabilidad)

---

## 1. Introducción

Este documento especifica los **Casos de Uso** del sistema NutriApp, una aplicación móvil multiplataforma de vida saludable con modelo de negocio Freemium. El objetivo es formalizar las interacciones entre los actores y el sistema, sirviendo como puente entre el PRD (Documento de Requisitos de Producto) y las especificaciones técnicas de desarrollo.

### 1.1 Alcance

El documento cubre las funcionalidades de:

- **Aplicación Móvil** (React Native / Expo): Onboarding, nutrición, hidratación, ejercicio, running GPS, sueño, wearables y suscripción.
- **Panel de Administración / Backoffice** (Next.js): CMS, gestión de nutrición, auditoría de IA, analíticas y soporte.
- **Backend API** (NestJS): Lógica de negocio, integraciones con servicios externos y gestión de datos.

### 1.2 Convenciones

| Convención | Significado                                  |
| ---------- | -------------------------------------------- |
| **UC-XXX** | Identificador único del caso de uso          |
| **[G]**    | Disponible en el plan Gratuito               |
| **[P]**    | Exclusivo del plan Premium                   |
| **[A]**    | Disponible en Ambos planes                   |
| **FA-X**   | Flujo Alternativo número X                   |
| **PRD-X.Y**| Referencia a la sección del PRD              |

---

## 2. Identificación de Actores

### 2.1 Actores Primarios

| Actor                      | Código   | Descripción                                                                                                                                     |
| -------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Usuario No Registrado**  | `ACT-01` | Persona que ha descargado la aplicación pero no ha creado una cuenta. Puede ver la pantalla de bienvenida, las condiciones de uso y registrarse. |
| **Usuario Gratuito**       | `ACT-02` | Usuario registrado con acceso al plan básico: registro manual de alimentos, escaneo de códigos de barras, tracker de agua, rutinas genéricas en video, GPS de running y registro de sueño. |
| **Usuario Premium**        | `ACT-03` | Usuario con suscripción activa. Accede a todas las funcionalidades gratuitas más: reconocimiento de alimentos por IA (Gemini), planes de entrenamiento adaptativos, sincronización automática con wearables y analíticas avanzadas. |

### 2.2 Actores Secundarios

| Actor                          | Código   | Descripción                                                                                                                                  |
| ------------------------------ | -------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Administrador de Contenido** | `ACT-04` | Responsable de gestionar la biblioteca de ejercicios (subir videos, asignar etiquetas), curar la base de datos nutricional y auditar la IA.    |
| **Administrador de Sistema**   | `ACT-05` | Responsable de la configuración técnica de la plataforma, gestión de usuarios, reseteo de credenciales, moderación y aplicación de cortesías.  |
| **Analista de Datos**          | `ACT-06` | Responsable de consultar el dashboard de analíticas, monitorear KPIs de negocio (DAU, MAU, conversión, churn) y costos de infraestructura de IA. |

### 2.3 Sistemas Externos

| Sistema                            | Código   | Descripción                                                                                                              |
| ---------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Gemini API**                     | `SYS-01` | Servicio de IA multimodal de Google para el reconocimiento visual de alimentos a partir de fotografías de platos.          |
| **Open Food Facts API**            | `SYS-02` | API de código abierto para la consulta de información nutricional de productos envasados mediante códigos de barras.       |
| **Google Fit API**                 | `SYS-03` | Plataforma de salud de Google para la sincronización de datos de actividad física, pasos y ritmo cardíaco en Android.      |
| **Apple HealthKit**                | `SYS-04` | Framework de Apple para la lectura y escritura de datos de salud, actividad y sueño en dispositivos iOS.                   |
| **Pasarela de Pago**               | `SYS-05` | Servicio de procesamiento de pagos (App Store / Google Play Billing) para la gestión de suscripciones Premium.             |
| **Servicio de Notificaciones Push**| `SYS-06` | Servicio de mensajería push (Firebase Cloud Messaging / APNs) para envío de recordatorios y alertas al usuario.            |
| **Azure Blob Storage**             | `SYS-07` | Servicio de almacenamiento en la nube de Microsoft Azure para videos de ejercicios, imágenes de alimentos y assets multimedia. |

---

## 3. Diagrama de Relaciones entre Actores

```mermaid
graph TB
    subgraph "Actores Primarios"
        UNR["👤 Usuario No Registrado<br/>(ACT-01)"]
        UG["👤 Usuario Gratuito<br/>(ACT-02)"]
        UP["👤 Usuario Premium<br/>(ACT-03)"]
    end

    subgraph "Actores Secundarios"
        AC["👔 Administrador de Contenido<br/>(ACT-04)"]
        AS["👔 Administrador de Sistema<br/>(ACT-05)"]
        AD["👔 Analista de Datos<br/>(ACT-06)"]
    end

    subgraph "Sistemas Externos"
        GEM["🤖 Gemini API<br/>(SYS-01)"]
        OFF["🔍 Open Food Facts API<br/>(SYS-02)"]
        GFI["📱 Google Fit API<br/>(SYS-03)"]
        AHK["🍎 Apple HealthKit<br/>(SYS-04)"]
        PAG["💳 Pasarela de Pago<br/>(SYS-05)"]
        NOT["🔔 Notificaciones Push<br/>(SYS-06)"]
        ABS["☁️ Azure Blob Storage<br/>(SYS-07)"]
    end

    UNR -->|"Se registra y se convierte en"| UG
    UG -->|"Se suscribe y se convierte en"| UP

    UP -->|"Escaneo IA de platos"| GEM
    UG -->|"Escaneo de código de barras"| OFF
    UP -->|"Escaneo de código de barras"| OFF
    UP -->|"Sincronización datos salud"| GFI
    UP -->|"Sincronización datos salud"| AHK
    UG -->|"Gestión suscripción"| PAG
    UP -->|"Gestión suscripción"| PAG
    UG -->|"Recibe recordatorios"| NOT
    UP -->|"Recibe recordatorios"| NOT

    AC -->|"Sube videos y multimedia"| ABS
    AC -->|"Audita respuestas IA"| GEM
    AS -->|"Administra plataforma"| ABS
    AD -->|"Consulta métricas API"| GEM
```

---

## 4. Casos de Uso por Módulo

---

### 4.1 Autenticación y Onboarding

---

#### UC-001 — Registrar Cuenta de Usuario

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-001                                                                                           |
| **Nombre**         | Registrar Cuenta de Usuario                                                                      |
| **Actor(es)**      | Usuario No Registrado (`ACT-01`)                                                                 |
| **Precondiciones** | La aplicación está instalada en el dispositivo. El usuario no posee una cuenta activa.            |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario abre la aplicación por primera vez.
2. El sistema muestra la pantalla de bienvenida con las opciones de registro.
3. El usuario selecciona el método de registro (correo electrónico, Google o Apple).
4. El usuario introduce los datos requeridos (nombre, correo electrónico, contraseña).
5. El sistema valida el formato del correo y la fortaleza de la contraseña.
6. El sistema envía un correo de verificación al email proporcionado.
7. El usuario confirma su correo electrónico mediante el enlace recibido.
8. El sistema crea la cuenta, asigna el rol de Usuario Gratuito y redirige al onboarding (UC-002).

**Flujos Alternativos:**

- **FA-1 — Registro con proveedor social (Google/Apple):** En el paso 3, el usuario selecciona un proveedor social. El sistema redirige al flujo OAuth del proveedor. Se omiten los pasos 4-7 y la cuenta se crea automáticamente con los datos obtenidos.
- **FA-2 — Correo ya registrado:** En el paso 5, si el correo ya existe en el sistema, se muestra un mensaje indicando que la cuenta ya existe y se sugiere iniciar sesión o recuperar la contraseña.
- **FA-3 — Error de red:** En cualquier paso que requiera conexión, si no hay red disponible, el sistema muestra un mensaje de error y permite reintentar.

**Postcondiciones:**

- Se ha creado una nueva cuenta de usuario con rol Gratuito.
- El usuario ha verificado su correo electrónico (o se ha autenticado vía proveedor social).
- El sistema redirige al flujo de onboarding.

---

#### UC-002 — Completar Onboarding y Perfilado

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-002                                                                                           |
| **Nombre**         | Completar Onboarding y Perfilado                                                                 |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`)                                                                      |
| **Precondiciones** | El usuario ha completado el registro (UC-001) exitosamente.                                      |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El sistema presenta un flujo de pantallas paso a paso (wizard).
2. El usuario ingresa su fecha de nacimiento, género y datos antropométricos (peso, altura).
3. El usuario selecciona su nivel de actividad física (sedentario, ligero, moderado, activo, muy activo).
4. El usuario indica sus restricciones alimentarias (vegetariano, vegano, sin gluten, alergias, etc.).
5. El usuario selecciona su objetivo principal (perder peso, mantener peso, ganar masa muscular, bienestar general).
6. El sistema calcula la Tasa Metabólica Basal (TMB) y los requerimientos calóricos diarios.
7. El sistema genera un plan nutricional básico gratuito con objetivos de macronutrientes.
8. El sistema muestra un *paywall* suave destacando los beneficios del plan Premium.
9. El usuario acepta los términos y condiciones y la política de privacidad (consentimiento explícito de datos biométricos).
10. El sistema guarda el perfil y redirige al dashboard principal.

**Flujos Alternativos:**

- **FA-1 — Omitir onboarding:** El usuario puede omitir pasos opcionales, pero los campos obligatorios (peso, altura, objetivo) son requeridos para calcular el TMB.
- **FA-2 — Suscripción inmediata:** En el paso 8, el usuario decide suscribirse al plan Premium. Se redirige al caso UC-025 (Suscribirse a Plan Premium).

**Postcondiciones:**

- El perfil del usuario está completo con datos antropométricos y objetivos.
- Se ha calculado el TMB y se han establecido metas calóricas diarias.
- El usuario ha aceptado los términos legales y el consentimiento de datos.

---

#### UC-003 — Iniciar Sesión

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-003                                                                                           |
| **Nombre**         | Iniciar Sesión                                                                                   |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario posee una cuenta registrada y verificada.                                             |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario abre la aplicación.
2. El sistema muestra la pantalla de inicio de sesión.
3. El usuario ingresa su correo electrónico y contraseña.
4. El sistema valida las credenciales contra la base de datos.
5. El sistema genera un token JWT y lo almacena de forma segura en el dispositivo.
6. El sistema carga el perfil del usuario y redirige al dashboard principal.

**Flujos Alternativos:**

- **FA-1 — Inicio con proveedor social:** El usuario selecciona Google o Apple. El sistema ejecuta el flujo OAuth correspondiente y autentica al usuario.
- **FA-2 — Credenciales inválidas:** En el paso 4, si las credenciales no coinciden, se muestra un mensaje de error con la opción de recuperar contraseña.
- **FA-3 — Cuenta bloqueada:** Tras 5 intentos fallidos consecutivos, la cuenta se bloquea temporalmente (15 minutos) y se notifica al usuario.

**Postcondiciones:**

- El usuario ha iniciado sesión y tiene acceso a las funcionalidades según su plan.
- Se ha generado y almacenado un token de sesión válido.

---

#### UC-004 — Recuperar Contraseña

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-004                                                                                           |
| **Nombre**         | Recuperar Contraseña                                                                             |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario tiene una cuenta registrada pero no recuerda su contraseña.                           |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario selecciona "¿Olvidaste tu contraseña?" en la pantalla de inicio de sesión.
2. El sistema solicita el correo electrónico asociado a la cuenta.
3. El usuario ingresa su correo electrónico.
4. El sistema valida que el correo existe en la base de datos.
5. El sistema envía un correo con un enlace de restablecimiento (token temporal con expiración de 30 minutos).
6. El usuario accede al enlace y establece una nueva contraseña.
7. El sistema actualiza la contraseña y redirige a la pantalla de inicio de sesión.

**Flujos Alternativos:**

- **FA-1 — Correo no registrado:** En el paso 4, si el correo no existe, el sistema muestra un mensaje genérico ("Si el correo existe, recibirás instrucciones") por seguridad.
- **FA-2 — Enlace expirado:** En el paso 6, si el token ha expirado, se muestra un mensaje y se permite solicitar un nuevo enlace.

**Postcondiciones:**

- La contraseña del usuario ha sido actualizada exitosamente.
- El token de restablecimiento ha sido invalidado.

---

### 4.2 Nutrición

---

#### UC-005 — Registrar Alimento Manualmente

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-005                                                                                           |
| **Nombre**         | Registrar Alimento Manualmente                                                                   |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario ha iniciado sesión y ha completado el onboarding.                                     |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario accede al módulo de Nutrición desde el dashboard.
2. El usuario selecciona el momento del día (desayuno, almuerzo, cena, snack).
3. El usuario busca un alimento en la base de datos interna mediante texto.
4. El sistema muestra una lista de resultados coincidentes con información nutricional.
5. El usuario selecciona el alimento deseado.
6. El usuario especifica la cantidad (en gramos o unidades).
7. El sistema calcula automáticamente las calorías y macronutrientes según la cantidad.
8. El usuario confirma el registro.
9. El sistema actualiza el dashboard de progreso calórico diario.

**Flujos Alternativos:**

- **FA-1 — Alimento no encontrado:** En el paso 4, si no se encuentra el alimento, el usuario puede crearlo manualmente ingresando nombre, calorías y macronutrientes por cada 100g.
- **FA-2 — Editar cantidad después de registrar:** El usuario puede modificar la cantidad de un alimento ya registrado desde el historial del día.

**Postcondiciones:**

- El alimento y sus valores nutricionales quedan registrados en el diario del día.
- Los contadores de calorías y macronutrientes del dashboard se actualizan en tiempo real.

---

#### UC-006 — Escanear Código de Barras de Producto

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-006                                                                                           |
| **Nombre**         | Escanear Código de Barras de Producto                                                            |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario ha iniciado sesión. El dispositivo tiene cámara funcional y permisos concedidos.       |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario accede al módulo de Nutrición y selecciona "Escanear código de barras".
2. El sistema activa la cámara del dispositivo a través de Expo Camera.
3. El usuario enfoca el código de barras del producto envasado.
4. El sistema detecta y decodifica el código de barras.
5. El backend (NestJS) consulta la API de Open Food Facts (`SYS-02`) con el código obtenido.
6. La API devuelve la información nutricional del producto (nombre, marca, calorías, macros por 100g, imagen).
7. El sistema muestra al usuario la ficha del producto con los datos nutricionales.
8. El usuario indica la cantidad consumida (porciones o gramos).
9. El sistema calcula los valores nutricionales proporcionales y registra el alimento.
10. El dashboard de progreso calórico se actualiza.

**Flujos Alternativos:**

- **FA-1 — Producto no encontrado en Open Food Facts:** En el paso 6, si la API no retorna resultados, el sistema sugiere al usuario registrar el alimento manualmente (UC-005) o ingresar el producto a la base de datos comunitaria.
- **FA-2 — Código de barras ilegible:** En el paso 4, si no se puede decodificar el código, se muestra un mensaje de error y se permite reintentar o buscar manualmente.
- **FA-3 — Sin conexión a Internet:** El sistema informa que se requiere conexión para consultar la API y permite registrar el producto manualmente de forma offline.

**Postcondiciones:**

- El producto ha sido identificado mediante su código de barras.
- Los valores nutricionales se han registrado en el diario del usuario.

---

#### UC-007 — Escanear Plato con IA (Reconocimiento Visual)

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-007                                                                                           |
| **Nombre**         | Escanear Plato con IA (Reconocimiento Visual)                                                    |
| **Actor(es)**      | Usuario Premium (`ACT-03`)                                                                       |
| **Precondiciones** | El usuario tiene suscripción Premium activa. Cámara funcional con permisos concedidos.            |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Premium [P]                                                                                      |

**Flujo Principal:**

1. El usuario accede al módulo de Nutrición y selecciona "Escanear plato con IA".
2. El sistema activa la cámara del dispositivo.
3. El usuario toma una fotografía de su plato de comida.
4. React Native comprime la imagen y la envía al backend (NestJS).
5. El backend procesa la imagen y envía la consulta a la API de Gemini (`SYS-01`) con un *system prompt* estricto.
6. Gemini analiza la imagen y devuelve un objeto JSON estructurado con: alimentos identificados, gramos estimados, macronutrientes y un nivel de confianza (0-100).
7. **Si el nivel de confianza es alto (≥ 80%):** El sistema muestra los resultados y registra automáticamente los alimentos.
8. El usuario confirma o ajusta los alimentos identificados y las cantidades.
9. El sistema registra los alimentos en el diario del día.
10. El dashboard de progreso calórico se actualiza.

**Flujos Alternativos:**

- **FA-1 — Nivel de confianza bajo (< 80%):** En el paso 7, el sistema muestra los resultados con una advertencia visual y solicita confirmación explícita del usuario para cada alimento. El usuario puede editar, eliminar o añadir alimentos manualmente.
- **FA-2 — IA no reconoce el plato:** Si Gemini devuelve un error o no puede identificar alimentos, el sistema muestra un mensaje amigable y sugiere registrar manualmente (UC-005) o tomar otra foto con mejor iluminación.
- **FA-3 — Error de API de Gemini:** Si la API devuelve un error de servicio (timeout, rate limit), se muestra un mensaje de error temporal y se permite reintentar.
- **FA-4 — Imagen de baja calidad:** El sistema advierte al usuario si la imagen es demasiado oscura o borrosa antes de enviarla al backend.

**Postcondiciones:**

- Los alimentos del plato han sido identificados por IA y registrados en el diario.
- La imagen anonimizada se almacena en Azure Blob Storage para auditoría.
- Los contadores de calorías y macronutrientes del dashboard se actualizan.

---

#### UC-008 — Consultar Dashboard de Progreso Nutricional

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-008                                                                                           |
| **Nombre**         | Consultar Dashboard de Progreso Nutricional                                                      |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario ha iniciado sesión y tiene al menos un registro nutricional del día.                   |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario accede al módulo de Nutrición.
2. El sistema muestra el dashboard diario con: calorías consumidas vs. objetivo, desglose de macronutrientes (proteínas, carbohidratos, grasas), lista de alimentos registrados por comida.
3. El usuario puede navegar entre días para revisar historial.
4. El usuario puede seleccionar un alimento registrado para ver su detalle o editarlo.

**Flujos Alternativos:**

- **FA-1 — Sin registros del día:** El sistema muestra el dashboard vacío con un mensaje motivacional y botones de acceso rápido para registrar alimentos.

**Postcondiciones:**

- El usuario ha visualizado su progreso nutricional del día.

---

### 4.3 Hidratación

---

#### UC-009 — Registrar Consumo de Agua

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-009                                                                                           |
| **Nombre**         | Registrar Consumo de Agua                                                                        |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario ha iniciado sesión.                                                                   |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario accede al módulo de Hidratación desde el dashboard o la barra de acceso rápido.
2. El sistema muestra el tracker de hidratación con la meta diaria y el progreso actual.
3. El usuario selecciona un botón de cantidad predefinida (250ml, 500ml) o ingresa una cantidad personalizada.
4. El sistema registra el consumo y actualiza la barra de progreso visual.
5. El sistema muestra una animación de confirmación y el porcentaje de avance hacia la meta.

**Flujos Alternativos:**

- **FA-1 — Editar registro anterior:** El usuario puede acceder al historial del día y modificar o eliminar un registro de agua.
- **FA-2 — Meta diaria alcanzada:** Cuando el usuario alcanza su meta, el sistema muestra una felicitación visual y permite seguir registrando consumo adicional.

**Postcondiciones:**

- El consumo de agua ha sido registrado y la barra de progreso se ha actualizado.

---

#### UC-010 — Configurar Meta de Hidratación Personalizada

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-010                                                                                           |
| **Nombre**         | Configurar Meta de Hidratación Personalizada                                                     |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario ha completado el onboarding con datos de peso.                                        |
| **Prioridad**      | Media                                                                                            |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario accede a la configuración del módulo de Hidratación.
2. El sistema muestra la meta sugerida basada en el peso corporal del usuario.
3. El usuario puede aceptar la meta sugerida o establecer una meta personalizada (en mililitros).
4. El sistema guarda la configuración y actualiza el tracker.

**Flujos Alternativos:**

- **FA-1 — Ajuste dinámico Premium:** Para usuarios Premium, el sistema ajusta automáticamente la meta diaria según la intensidad del entrenamiento registrado o datos climáticos locales.

**Postcondiciones:**

- La meta de hidratación diaria ha sido configurada según las preferencias del usuario.

---

### 4.4 Ejercicio

---

#### UC-011 — Explorar Biblioteca de Ejercicios

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-011                                                                                           |
| **Nombre**         | Explorar Biblioteca de Ejercicios                                                                |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario ha iniciado sesión.                                                                   |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario accede al módulo de Ejercicios.
2. El sistema muestra las categorías de ejercicios (grupo muscular, tipo, dificultad).
3. El usuario filtra por la categoría deseada.
4. El sistema muestra una lista de ejercicios con miniatura del video, nombre y nivel de dificultad.
5. El usuario selecciona un ejercicio.
6. El sistema reproduce el video demostrativo desde Azure Blob Storage (`SYS-07`).
7. El usuario visualiza las instrucciones, series y repeticiones sugeridas.

**Flujos Alternativos:**

- **FA-1 — Contenido Premium bloqueado:** Si el usuario gratuito intenta acceder a una rutina adaptativa marcada como Premium, el sistema muestra un *paywall* con invitación a suscribirse.
- **FA-2 — Error de carga de video:** Si el video no puede cargarse, el sistema muestra un mensaje de error y las instrucciones en texto como alternativa.

**Postcondiciones:**

- El usuario ha visualizado el ejercicio y su video demostrativo.

---

#### UC-012 — Iniciar Rutina de Ejercicio

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-012                                                                                           |
| **Nombre**         | Iniciar Rutina de Ejercicio                                                                      |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario ha seleccionado una rutina de ejercicios disponible para su plan.                      |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario selecciona "Iniciar rutina" desde la vista de detalle del ejercicio o del calendario semanal (Premium).
2. El sistema presenta la lista de ejercicios de la rutina con sus respectivos videos.
3. El usuario inicia el primer ejercicio; el sistema muestra un temporizador de descanso entre series.
4. El usuario avanza por cada ejercicio, marcando series completadas.
5. Al finalizar la rutina, el sistema solicita al usuario que ingrese su esfuerzo percibido (escala 1-10).
6. El sistema registra la rutina completada con duración total, ejercicios realizados y esfuerzo percibido.
7. El sistema calcula una estimación de calorías quemadas y actualiza el dashboard.

**Flujos Alternativos:**

- **FA-1 — Cancelar rutina:** El usuario puede cancelar la rutina en cualquier momento. El sistema ofrece guardar el progreso parcial.
- **FA-2 — Ajuste adaptativo (Premium):** Para usuarios Premium, el backend utiliza el feedback de esfuerzo percibido (paso 5) para ajustar la dificultad de futuras rutinas del calendario semanal.

**Postcondiciones:**

- La rutina de ejercicio ha sido registrada en el historial del usuario.
- El esfuerzo percibido se ha almacenado para el motor adaptativo (Premium).

---

#### UC-013 — Consultar Calendario de Entrenamiento Adaptativo

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-013                                                                                           |
| **Nombre**         | Consultar Calendario de Entrenamiento Adaptativo                                                 |
| **Actor(es)**      | Usuario Premium (`ACT-03`)                                                                       |
| **Precondiciones** | El usuario tiene suscripción Premium activa y ha completado al menos una rutina con feedback.     |
| **Prioridad**      | Media                                                                                            |
| **Plan**           | Premium [P]                                                                                      |

**Flujo Principal:**

1. El usuario accede al módulo de Ejercicios y selecciona "Mi Calendario".
2. El sistema muestra un calendario semanal con rutinas asignadas automáticamente.
3. Las rutinas están personalizadas según: objetivo del usuario, historial de entrenamientos y feedback de esfuerzo percibido acumulado.
4. El usuario puede ver el detalle de cada rutina programada.
5. El usuario puede reprogramar una rutina arrastrándola a otro día de la semana.

**Flujos Alternativos:**

- **FA-1 — Sin historial suficiente:** Si el usuario no tiene suficientes datos, el sistema genera un calendario basado en su perfil y objetivo, indicando que se personalizará con el uso.

**Postcondiciones:**

- El calendario semanal personalizado se muestra al usuario con rutinas adaptadas.

---

### 4.5 Running / GPS

---

#### UC-014 — Iniciar Sesión de Running con GPS

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-014                                                                                           |
| **Nombre**         | Iniciar Sesión de Running con GPS                                                                |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario ha iniciado sesión. El dispositivo tiene GPS habilitado y permisos de ubicación concedidos. |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario accede al módulo de Running.
2. El sistema solicita permisos de geolocalización en segundo plano (si no están concedidos).
3. El usuario presiona "Iniciar Carrera".
4. El sistema comienza a rastrear la posición GPS y muestra en tiempo real: mapa con trazado de ruta, distancia recorrida, ritmo actual (min/km), tiempo transcurrido y calorías estimadas.
5. El usuario puede pausar y reanudar la carrera.
6. El usuario presiona "Finalizar Carrera".
7. El sistema muestra el resumen de la sesión: mapa completo de la ruta, distancia total, tiempo total, ritmo promedio, ritmo por kilómetro y calorías quemadas.
8. El usuario puede guardar la sesión o descartarla.

**Flujos Alternativos:**

- **FA-1 — Pérdida de señal GPS:** Si se pierde la señal, el sistema notifica al usuario y continúa el cronómetro. Los tramos sin GPS se marcan como estimados.
- **FA-2 — Aplicación en segundo plano:** El tracking continúa en segundo plano mediante servicios de ubicación de Expo. Se muestra una notificación persistente.

**Postcondiciones:**

- La sesión de running ha sido registrada con todos los datos de telemetría GPS.
- Las calorías quemadas se suman al balance diario del dashboard.

---

#### UC-015 — Consultar Historial de Carreras

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-015                                                                                           |
| **Nombre**         | Consultar Historial de Carreras                                                                  |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario tiene al menos una sesión de running guardada.                                        |
| **Prioridad**      | Media                                                                                            |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario accede al módulo de Running y selecciona "Historial".
2. El sistema muestra una lista cronológica de sesiones de running guardadas.
3. El usuario selecciona una sesión para ver el detalle.
4. El sistema muestra: mapa de la ruta, estadísticas completas y comparativa con sesiones anteriores.

**Flujos Alternativos:**

- **FA-1 — Sin sesiones guardadas:** El sistema muestra un mensaje invitando al usuario a iniciar su primera carrera.

**Postcondiciones:**

- El usuario ha visualizado el historial y detalle de sus sesiones de running.

---

### 4.6 Sueño

---

#### UC-016 — Registrar Horas de Sueño Manualmente

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-016                                                                                           |
| **Nombre**         | Registrar Horas de Sueño Manualmente                                                             |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario ha iniciado sesión.                                                                   |
| **Prioridad**      | Media                                                                                            |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario accede al módulo de Sueño.
2. El usuario selecciona "Registrar sueño".
3. El usuario ingresa la hora de acostarse y la hora de despertar.
4. Opcionalmente, el usuario califica la calidad subjetiva de su sueño (1-5 estrellas).
5. El sistema calcula la duración total del sueño.
6. El sistema registra los datos y actualiza las estadísticas de sueño.

**Flujos Alternativos:**

- **FA-1 — Hora incoherente:** Si la hora de despertar es anterior a la de acostarse (error del usuario), el sistema solicita confirmación asumiendo que cruzó la medianoche.

**Postcondiciones:**

- Las horas de sueño y la calidad subjetiva han sido registradas.
- Las estadísticas de sueño del usuario se han actualizado.

---

#### UC-017 — Consultar Estadísticas de Sueño

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-017                                                                                           |
| **Nombre**         | Consultar Estadísticas de Sueño                                                                  |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario tiene al menos un registro de sueño.                                                  |
| **Prioridad**      | Media                                                                                            |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario accede al módulo de Sueño.
2. El sistema muestra un resumen semanal y mensual con: promedio de horas dormidas, tendencia de calidad del sueño y gráficos de regularidad.
3. El usuario puede navegar entre semanas/meses.
4. Para usuarios Premium con wearable sincronizado, se muestran datos adicionales de fases de sueño (ligero, profundo, REM).

**Flujos Alternativos:**

- **FA-1 — Sin datos suficientes:** El sistema muestra los datos disponibles con un mensaje indicando que se necesitan más registros para generar tendencias fiables.

**Postcondiciones:**

- El usuario ha consultado sus estadísticas y tendencias de sueño.

---

### 4.7 Wearables

---

#### UC-018 — Conectar Wearable (Google Fit / Apple HealthKit)

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-018                                                                                           |
| **Nombre**         | Conectar Wearable (Google Fit / Apple HealthKit)                                                 |
| **Actor(es)**      | Usuario Premium (`ACT-03`)                                                                       |
| **Precondiciones** | El usuario tiene suscripción Premium activa. El dispositivo tiene Google Fit o Apple Health instalado. |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Premium [P]                                                                                      |

**Flujo Principal:**

1. El usuario accede a Configuración > Integraciones > Wearables.
2. El sistema muestra las opciones disponibles: Google Fit (Android) o Apple HealthKit (iOS).
3. El usuario selecciona la plataforma deseada.
4. El sistema solicita permisos de lectura de datos de salud al sistema operativo.
5. El usuario acepta los permisos de acceso a: pasos, ritmo cardíaco, calorías activas, datos de sueño.
6. El sistema establece la conexión con la API correspondiente (`SYS-03` o `SYS-04`).
7. El sistema realiza una primera sincronización importando los datos disponibles.
8. Se muestra un mensaje de confirmación con un resumen de los datos importados.

**Flujos Alternativos:**

- **FA-1 — Permisos denegados:** Si el usuario deniega los permisos, el sistema explica la importancia de los datos y ofrece la opción de concederlos desde la configuración del sistema operativo.
- **FA-2 — App de salud no instalada:** El sistema informa que la aplicación de salud no está instalada y redirige a la tienda correspondiente.
- **FA-3 — Error de sincronización:** Si falla la conexión, el sistema permite reintentar y muestra los datos importados parcialmente.

**Postcondiciones:**

- El wearable ha sido vinculado al perfil del usuario.
- Se ha configurado la sincronización automática periódica.

---

#### UC-019 — Sincronizar Datos de Wearable Automáticamente

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-019                                                                                           |
| **Nombre**         | Sincronizar Datos de Wearable Automáticamente                                                    |
| **Actor(es)**      | Usuario Premium (`ACT-03`), Google Fit API (`SYS-03`), Apple HealthKit (`SYS-04`)                |
| **Precondiciones** | El wearable ha sido conectado exitosamente (UC-018).                                             |
| **Prioridad**      | Media                                                                                            |
| **Plan**           | Premium [P]                                                                                      |

**Flujo Principal:**

1. El sistema ejecuta periódicamente (en segundo plano) la lectura de nuevos datos desde la API de salud conectada.
2. Se importan los datos nuevos: pasos, distancia, ritmo cardíaco, calorías activas y fases de sueño.
3. El sistema normaliza los datos al formato interno de NutriApp.
4. Los datos se integran en el dashboard consolidado del usuario: pasos en el módulo de actividad, sueño en el módulo de Sueño, calorías en el balance diario.
5. Si hay datos conflictivos (ej. calorías de ejercicio duplicadas), el sistema prioriza los datos del wearable.

**Flujos Alternativos:**

- **FA-1 — Sin datos nuevos:** Si no hay datos nuevos desde la última sincronización, el sistema no realiza cambios.
- **FA-2 — Error de API:** Si la API de salud no está disponible, el sistema registra el error y reintenta en la siguiente ejecución programada.

**Postcondiciones:**

- Los datos del wearable están integrados en el perfil y dashboard del usuario.
- El historial de sincronización queda registrado.

---

### 4.8 Suscripción

---

#### UC-020 — Visualizar Planes de Suscripción

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-020                                                                                           |
| **Nombre**         | Visualizar Planes de Suscripción                                                                 |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`)                                                                      |
| **Precondiciones** | El usuario ha iniciado sesión y tiene plan Gratuito.                                             |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Gratuito [G]                                                                                     |

**Flujo Principal:**

1. El usuario accede a la sección de suscripción (desde el menú, un *paywall* o la configuración).
2. El sistema muestra una comparativa entre el plan Gratuito y el plan Premium.
3. Se detallan las funcionalidades exclusivas Premium: IA para reconocimiento de alimentos, entrenamiento adaptativo, sincronización con wearables, analíticas avanzadas.
4. Se muestran los precios y opciones de suscripción (mensual, anual).
5. El usuario puede seleccionar un plan para proceder a la suscripción (UC-021).

**Flujos Alternativos:**

- **FA-1 — Usuario ya Premium:** Si el usuario ya tiene suscripción activa, el sistema muestra la información de su plan actual en lugar de la comparativa.

**Postcondiciones:**

- El usuario ha visualizado los planes disponibles y sus beneficios.

---

#### UC-021 — Suscribirse a Plan Premium

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-021                                                                                           |
| **Nombre**         | Suscribirse a Plan Premium                                                                       |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Pasarela de Pago (`SYS-05`)                                         |
| **Precondiciones** | El usuario ha visualizado los planes (UC-020) y desea suscribirse.                               |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | Gratuito [G]                                                                                     |

**Flujo Principal:**

1. El usuario selecciona el plan Premium deseado (mensual o anual).
2. El sistema inicia el flujo de la pasarela de pago nativa (App Store / Google Play Billing — `SYS-05`).
3. El usuario confirma el pago mediante la autenticación biométrica o contraseña de la tienda.
4. La pasarela de pago procesa la transacción y notifica al backend.
5. El backend actualiza el rol del usuario de Gratuito a Premium en la base de datos.
6. El sistema desbloquea inmediatamente todas las funcionalidades Premium.
7. Se muestra una pantalla de bienvenida Premium con las nuevas funcionalidades disponibles.
8. Se envía un correo de confirmación de la suscripción.

**Flujos Alternativos:**

- **FA-1 — Pago rechazado:** La pasarela rechaza la transacción. Se muestra un mensaje de error y se sugiere verificar el método de pago.
- **FA-2 — Cancelación del usuario:** Si el usuario cancela el flujo de pago, se retorna a la pantalla de planes sin cambios.
- **FA-3 — Error de comunicación con la pasarela:** El sistema muestra un mensaje de error temporal y permite reintentar.

**Postcondiciones:**

- La suscripción Premium ha sido activada.
- El rol del usuario se ha actualizado a Premium.
- Todas las funcionalidades Premium están desbloqueadas.

---

#### UC-022 — Cancelar Suscripción Premium

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-022                                                                                           |
| **Nombre**         | Cancelar Suscripción Premium                                                                     |
| **Actor(es)**      | Usuario Premium (`ACT-03`), Pasarela de Pago (`SYS-05`)                                          |
| **Precondiciones** | El usuario tiene una suscripción Premium activa.                                                 |
| **Prioridad**      | Media                                                                                            |
| **Plan**           | Premium [P]                                                                                      |

**Flujo Principal:**

1. El usuario accede a Configuración > Mi Suscripción.
2. El sistema muestra los detalles de la suscripción actual (plan, fecha de renovación, precio).
3. El usuario selecciona "Cancelar suscripción".
4. El sistema muestra un diálogo de confirmación con: motivo de cancelación (encuesta opcional), beneficios que perderá, fecha hasta la que mantendrá el acceso Premium.
5. El usuario confirma la cancelación.
6. El sistema procesa la cancelación a través de la pasarela de pago (`SYS-05`).
7. El backend marca la suscripción como "cancelada — activa hasta [fecha de expiración]".
8. El usuario mantiene acceso Premium hasta el final del período pagado.
9. Al vencer el período, el sistema revierte automáticamente el rol a Usuario Gratuito.

**Flujos Alternativos:**

- **FA-1 — Retención:** Antes de confirmar, el sistema ofrece una alternativa (descuento, pausa temporal) para retener al usuario.
- **FA-2 — Cancelación desde la tienda:** Si el usuario cancela directamente desde App Store o Google Play, el backend recibe la notificación vía webhook y actualiza el estado internamente.

**Postcondiciones:**

- La suscripción ha sido marcada para cancelación al final del período.
- El usuario mantiene acceso Premium hasta la fecha de expiración.

---

### 4.9 Backoffice

---

#### UC-023 — Gestionar Biblioteca de Ejercicios (CMS)

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-023                                                                                           |
| **Nombre**         | Gestionar Biblioteca de Ejercicios (CMS)                                                         |
| **Actor(es)**      | Administrador de Contenido (`ACT-04`)                                                            |
| **Precondiciones** | El administrador ha iniciado sesión en el backoffice con los permisos de rol correspondientes.    |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | N/A (Backoffice)                                                                                 |

**Flujo Principal:**

1. El administrador accede al módulo CMS > Ejercicios en el backoffice (Next.js).
2. El sistema muestra la lista de ejercicios existentes con filtros (grupo muscular, dificultad, estado).
3. El administrador selecciona "Crear nuevo ejercicio".
4. El administrador completa el formulario: nombre, descripción, grupo muscular, dificultad, tipo de plan (Gratuito/Premium).
5. El administrador sube el video demostrativo. El sistema comprime y sube el video a Azure Blob Storage (`SYS-07`).
6. El administrador asigna etiquetas de metadatos (las que utiliza el motor adaptativo para armar rutinas Premium).
7. El administrador revisa la vista previa y publica el ejercicio.
8. El sistema guarda el ejercicio en la base de datos y genera la URL de streaming del video.

**Flujos Alternativos:**

- **FA-1 — Editar ejercicio existente:** El administrador selecciona un ejercicio existente, modifica sus datos y publica los cambios.
- **FA-2 — Eliminar ejercicio:** El administrador elimina un ejercicio (soft delete). El sistema verifica que no esté siendo utilizado en rutinas activas antes de permitir la eliminación.
- **FA-3 — Error de subida de video:** Si falla la subida a Azure Blob Storage, el sistema permite reintentar y muestra el progreso de la carga.

**Postcondiciones:**

- El ejercicio ha sido creado/actualizado en la base de datos con su video asociado en Azure Blob Storage.
- El ejercicio está disponible para los usuarios según el plan asignado.

---

#### UC-024 — Curar Base de Datos de Nutrición

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-024                                                                                           |
| **Nombre**         | Curar Base de Datos de Nutrición                                                                 |
| **Actor(es)**      | Administrador de Contenido (`ACT-04`)                                                            |
| **Precondiciones** | El administrador ha iniciado sesión en el backoffice con permisos de gestión nutricional.          |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | N/A (Backoffice)                                                                                 |

**Flujo Principal:**

1. El administrador accede al módulo Nutrición > Catálogo de Alimentos en el backoffice.
2. El sistema muestra la base de datos de alimentos con búsqueda y filtros.
3. El administrador puede: buscar alimentos existentes, crear nuevos alimentos locales no presentes en Open Food Facts, editar los valores nutricionales de alimentos existentes (corregir macros erróneos), importar datos masivos desde un archivo CSV.
4. Para cada alimento, el administrador ingresa o corrige: nombre, categoría, calorías por 100g, proteínas, carbohidratos, grasas, fibra, sodio y otros micronutrientes.
5. El sistema valida los rangos de valores nutricionales (ej. no puede haber más de 100g de proteínas en 100g de alimento).
6. El administrador guarda los cambios.

**Flujos Alternativos:**

- **FA-1 — Conflicto con Open Food Facts:** Si el alimento existe en Open Food Facts con valores diferentes, el sistema muestra ambas versiones y el administrador decide cuál priorizar para NutriApp.
- **FA-2 — Validación fallida:** Si los valores nutricionales no pasan la validación, el sistema resalta los campos erróneos.

**Postcondiciones:**

- La base de datos nutricional ha sido actualizada y curada.
- Los cambios se reflejan inmediatamente en la aplicación móvil para los usuarios.

---

#### UC-025 — Auditar Reconocimiento de IA (Gemini)

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-025                                                                                           |
| **Nombre**         | Auditar Reconocimiento de IA (Gemini)                                                            |
| **Actor(es)**      | Administrador de Contenido (`ACT-04`)                                                            |
| **Precondiciones** | Existen registros de reconocimientos de IA almacenados en el sistema.                            |
| **Prioridad**      | Media                                                                                            |
| **Plan**           | N/A (Backoffice)                                                                                 |

**Flujo Principal:**

1. El administrador accede al módulo IA > Auditoría en el backoffice.
2. El sistema muestra una lista paginada de reconocimientos recientes con: imagen anonimizada del plato, respuesta JSON de Gemini, nivel de confianza, estado de validación.
3. El administrador selecciona un registro para revisar en detalle.
4. El sistema muestra lado a lado: la foto del plato (anonimizada) y la respuesta JSON estructurada de Gemini (alimentos identificados, gramos, macros, confianza).
5. El administrador evalúa la precisión del reconocimiento y lo marca como: correcto, parcialmente correcto o incorrecto.
6. Si es incorrecto, el administrador documenta los errores específicos y las correcciones sugeridas.
7. El sistema almacena la evaluación para análisis de tendencias de precisión de la IA.

**Flujos Alternativos:**

- **FA-1 — Filtrar por confianza baja:** El administrador filtra registros con nivel de confianza bajo (< 80%) para priorizar la revisión de casos problemáticos.
- **FA-2 — Sugerir mejora de prompts:** Basándose en patrones de error recurrentes (ej. platos regionales mal identificados), el administrador puede documentar sugerencias de mejora para los *system prompts* en el código NestJS.

**Postcondiciones:**

- Los registros de reconocimiento IA han sido evaluados y etiquetados.
- Se han generado datos para mejorar la precisión de los prompts de Gemini.

---

#### UC-026 — Consultar Dashboard de Analíticas y KPIs

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-026                                                                                           |
| **Nombre**         | Consultar Dashboard de Analíticas y KPIs                                                         |
| **Actor(es)**      | Analista de Datos (`ACT-06`)                                                                     |
| **Precondiciones** | El analista ha iniciado sesión en el backoffice con permisos de analítica.                        |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | N/A (Backoffice)                                                                                 |

**Flujo Principal:**

1. El analista accede al módulo Dashboard > Analíticas en el backoffice.
2. El sistema muestra el panel principal con KPIs en tiempo real:
   - **Métricas de Uso:** DAU (Usuarios Activos Diarios), MAU (Usuarios Activos Mensuales), sesiones promedio.
   - **Métricas de Negocio:** Tasa de conversión (Gratuito → Premium), tasa de retención, tasa de churn, ingresos recurrentes mensuales (MRR).
   - **Métricas de Infraestructura:** Volumen de peticiones a la API de Gemini, costos de IA, latencia promedio de las APIs.
3. El analista puede filtrar por rango de fechas, plataforma (iOS/Android) o cohorte de usuarios.
4. El analista puede exportar los datos en formato CSV o PDF.

**Flujos Alternativos:**

- **FA-1 — Alerta de costos:** Si el volumen de peticiones a Gemini supera un umbral definido, el sistema muestra una alerta visual destacada.
- **FA-2 — Datos insuficientes:** Para períodos recientes, algunos KPIs podrían no estar disponibles. El sistema muestra una leyenda explicativa.

**Postcondiciones:**

- El analista ha consultado los KPIs y puede tomar decisiones basadas en datos.

---

#### UC-027 — Gestionar Usuarios y Soporte

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-027                                                                                           |
| **Nombre**         | Gestionar Usuarios y Soporte                                                                     |
| **Actor(es)**      | Administrador de Sistema (`ACT-05`)                                                              |
| **Precondiciones** | El administrador ha iniciado sesión en el backoffice con permisos de gestión de usuarios.          |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | N/A (Backoffice)                                                                                 |

**Flujo Principal:**

1. El administrador accede al módulo Usuarios > Gestión en el backoffice.
2. El sistema muestra una tabla con la lista de usuarios registrados con búsqueda y filtros (por nombre, email, plan, estado).
3. El administrador busca un usuario específico.
4. El sistema muestra el perfil detallado del usuario: datos personales, plan activo, historial de actividad, fechas de registro y último acceso.
5. El administrador puede realizar las siguientes acciones: resetear la contraseña del usuario, cambiar el plan del usuario (aplicar cortesía Premium), suspender o reactivar la cuenta, responder a tickets de soporte asociados.
6. El sistema registra cada acción administrativa en un log de auditoría.

**Flujos Alternativos:**

- **FA-1 — Usuario no encontrado:** La búsqueda no devuelve resultados. El sistema muestra un mensaje indicativo.
- **FA-2 — Acción irreversible:** Para acciones como suspensión de cuenta, el sistema solicita doble confirmación y un motivo obligatorio.

**Postcondiciones:**

- Las acciones administrativas se han ejecutado y registrado en el log de auditoría.
- El usuario afectado recibe una notificación por correo si corresponde.

---

#### UC-028 — Iniciar Sesión en Backoffice

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-028                                                                                           |
| **Nombre**         | Iniciar Sesión en Backoffice                                                                     |
| **Actor(es)**      | Administrador de Contenido (`ACT-04`), Administrador de Sistema (`ACT-05`), Analista de Datos (`ACT-06`) |
| **Precondiciones** | El actor tiene credenciales válidas para el backoffice con un rol asignado (RBAC).                |
| **Prioridad**      | Alta                                                                                             |
| **Plan**           | N/A (Backoffice)                                                                                 |

**Flujo Principal:**

1. El actor accede a la URL del backoffice (Next.js).
2. El sistema muestra la pantalla de inicio de sesión.
3. El actor ingresa su correo electrónico corporativo y contraseña.
4. El sistema valida las credenciales y verifica el rol asignado (RBAC).
5. El sistema genera un token JWT con los permisos del rol correspondiente.
6. El sistema redirige al panel principal del backoffice, mostrando únicamente los módulos accesibles según el rol.

**Flujos Alternativos:**

- **FA-1 — Credenciales inválidas:** El sistema muestra un error genérico. Tras 5 intentos fallidos, la cuenta se bloquea temporalmente.
- **FA-2 — Autenticación de doble factor (2FA):** Si 2FA está habilitada, el sistema solicita el código de verificación después del paso 4.

**Postcondiciones:**

- El actor ha iniciado sesión con acceso restringido según su rol RBAC.

---

### 4.10 Notificaciones

---

#### UC-029 — Recibir Recordatorio de Hidratación

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-029                                                                                           |
| **Nombre**         | Recibir Recordatorio de Hidratación                                                              |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`), Servicio de Notificaciones Push (`SYS-06`) |
| **Precondiciones** | El usuario ha activado las notificaciones push en su dispositivo y las tiene habilitadas en la configuración de la app. |
| **Prioridad**      | Media                                                                                            |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El sistema evalúa periódicamente (cada 2 horas durante el horario activo del usuario) si el usuario ha registrado consumo de agua.
2. Si no se detecta registro reciente, el backend envía una notificación push a través del Servicio de Notificaciones Push (`SYS-06`).
3. El dispositivo del usuario muestra la notificación con un mensaje motivacional (ej. "¡Es hora de hidratarte! 💧 Llevas 3 vasos de 8.").
4. El usuario puede actuar desde la notificación: registrar un vaso de agua directamente (acción rápida) o abrir la app en el módulo de hidratación.

**Flujos Alternativos:**

- **FA-1 — Notificaciones deshabilitadas:** Si el usuario ha desactivado las notificaciones, el sistema no envía recordatorios pero muestra un banner sutil al abrir la app.
- **FA-2 — Meta ya alcanzada:** Si el usuario ya alcanzó su meta diaria, no se envían más recordatorios ese día.

**Postcondiciones:**

- El usuario ha recibido un recordatorio oportuno de hidratación.

---

#### UC-030 — Configurar Preferencias de Notificaciones

| Campo              | Detalle                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **ID**             | UC-030                                                                                           |
| **Nombre**         | Configurar Preferencias de Notificaciones                                                        |
| **Actor(es)**      | Usuario Gratuito (`ACT-02`), Usuario Premium (`ACT-03`)                                          |
| **Precondiciones** | El usuario ha iniciado sesión.                                                                   |
| **Prioridad**      | Baja                                                                                             |
| **Plan**           | Ambos [A]                                                                                        |

**Flujo Principal:**

1. El usuario accede a Configuración > Notificaciones.
2. El sistema muestra las categorías de notificaciones disponibles:
   - Recordatorios de hidratación.
   - Recordatorios de registro de comidas.
   - Recordatorios de ejercicio.
   - Recordatorios de registro de sueño.
   - Notificaciones de logros y metas alcanzadas.
   - Actualizaciones y novedades de la app.
3. El usuario activa o desactiva cada categoría individualmente.
4. El usuario configura la frecuencia y el horario preferido para los recordatorios.
5. El sistema guarda las preferencias y ajusta la programación de notificaciones.

**Flujos Alternativos:**

- **FA-1 — Desactivar todas:** El usuario puede desactivar todas las notificaciones con un solo toggle. El sistema muestra una advertencia sobre la importancia de los recordatorios.

**Postcondiciones:**

- Las preferencias de notificaciones del usuario han sido guardadas.
- El sistema respetará las preferencias configuradas en futuros envíos.

---

## 5. Diagrama General de Casos de Uso

```mermaid
graph LR
    subgraph "Actores Primarios"
        UNR["👤 Usuario No Registrado"]
        UG["👤 Usuario Gratuito"]
        UP["👤 Usuario Premium"]
    end

    subgraph "Autenticación y Onboarding"
        UC001["UC-001<br/>Registrar Cuenta"]
        UC002["UC-002<br/>Completar Onboarding"]
        UC003["UC-003<br/>Iniciar Sesión"]
        UC004["UC-004<br/>Recuperar Contraseña"]
    end

    subgraph "Nutrición"
        UC005["UC-005<br/>Registrar Alimento Manual"]
        UC006["UC-006<br/>Escanear Código de Barras"]
        UC007["UC-007<br/>Escanear Plato con IA"]
        UC008["UC-008<br/>Dashboard Nutricional"]
    end

    subgraph "Hidratación"
        UC009["UC-009<br/>Registrar Consumo de Agua"]
        UC010["UC-010<br/>Configurar Meta Hidratación"]
    end

    subgraph "Ejercicio"
        UC011["UC-011<br/>Explorar Biblioteca"]
        UC012["UC-012<br/>Iniciar Rutina"]
        UC013["UC-013<br/>Calendario Adaptativo"]
    end

    subgraph "Running / GPS"
        UC014["UC-014<br/>Running con GPS"]
        UC015["UC-015<br/>Historial de Carreras"]
    end

    subgraph "Sueño"
        UC016["UC-016<br/>Registrar Sueño"]
        UC017["UC-017<br/>Estadísticas de Sueño"]
    end

    subgraph "Wearables"
        UC018["UC-018<br/>Conectar Wearable"]
        UC019["UC-019<br/>Sincronización Automática"]
    end

    subgraph "Suscripción"
        UC020["UC-020<br/>Visualizar Planes"]
        UC021["UC-021<br/>Suscribirse Premium"]
        UC022["UC-022<br/>Cancelar Suscripción"]
    end

    subgraph "Backoffice"
        UC023["UC-023<br/>Gestionar Ejercicios CMS"]
        UC024["UC-024<br/>Curar DB Nutrición"]
        UC025["UC-025<br/>Auditar IA Gemini"]
        UC026["UC-026<br/>Dashboard Analíticas"]
        UC027["UC-027<br/>Gestionar Usuarios"]
        UC028["UC-028<br/>Login Backoffice"]
    end

    subgraph "Notificaciones"
        UC029["UC-029<br/>Recordatorio Hidratación"]
        UC030["UC-030<br/>Configurar Notificaciones"]
    end

    subgraph "Actores Secundarios"
        AC["👔 Admin Contenido"]
        AS["👔 Admin Sistema"]
        AD["👔 Analista Datos"]
    end

    UNR --> UC001
    UG --> UC002
    UG --> UC003
    UG --> UC004
    UG --> UC005
    UG --> UC006
    UG --> UC008
    UG --> UC009
    UG --> UC010
    UG --> UC011
    UG --> UC012
    UG --> UC014
    UG --> UC015
    UG --> UC016
    UG --> UC017
    UG --> UC020
    UG --> UC021
    UG --> UC029
    UG --> UC030

    UP --> UC003
    UP --> UC005
    UP --> UC006
    UP --> UC007
    UP --> UC008
    UP --> UC009
    UP --> UC010
    UP --> UC011
    UP --> UC012
    UP --> UC013
    UP --> UC014
    UP --> UC015
    UP --> UC016
    UP --> UC017
    UP --> UC018
    UP --> UC019
    UP --> UC022
    UP --> UC029
    UP --> UC030

    AC --> UC023
    AC --> UC024
    AC --> UC025
    AC --> UC028

    AS --> UC027
    AS --> UC028

    AD --> UC026
    AD --> UC028
```

---

## 6. Matriz de Trazabilidad

La siguiente tabla mapea cada caso de uso con la sección correspondiente del PRD y la fase del roadmap de lanzamiento.

| ID       | Nombre del Caso de Uso                          | Sección PRD    | Fase MVP       | Prioridad | Plan          |
| -------- | ----------------------------------------------- | -------------- | -------------- | --------- | ------------- |
| UC-001   | Registrar Cuenta de Usuario                     | PRD-4.1        | Fase 1 (MVP)   | Alta      | Ambos [A]     |
| UC-002   | Completar Onboarding y Perfilado                | PRD-4.1        | Fase 1 (MVP)   | Alta      | Ambos [A]     |
| UC-003   | Iniciar Sesión                                  | PRD-4.1        | Fase 1 (MVP)   | Alta      | Ambos [A]     |
| UC-004   | Recuperar Contraseña                            | PRD-4.1        | Fase 1 (MVP)   | Alta      | Ambos [A]     |
| UC-005   | Registrar Alimento Manualmente                  | PRD-4.2        | Fase 1 (MVP)   | Alta      | Ambos [A]     |
| UC-006   | Escanear Código de Barras de Producto           | PRD-4.2        | Fase 1 (MVP)   | Alta      | Ambos [A]     |
| UC-007   | Escanear Plato con IA (Reconocimiento Visual)   | PRD-4.2        | Fase 3 (IA)    | Alta      | Premium [P]   |
| UC-008   | Consultar Dashboard de Progreso Nutricional     | PRD-4.2        | Fase 1 (MVP)   | Alta      | Ambos [A]     |
| UC-009   | Registrar Consumo de Agua                       | PRD-4.3        | Fase 1 (MVP)   | Alta      | Ambos [A]     |
| UC-010   | Configurar Meta de Hidratación Personalizada    | PRD-4.3        | Fase 1 (MVP)   | Media     | Ambos [A]     |
| UC-011   | Explorar Biblioteca de Ejercicios               | PRD-4.5        | Fase 1 (MVP)   | Alta      | Ambos [A]     |
| UC-012   | Iniciar Rutina de Ejercicio                     | PRD-4.5        | Fase 1 (MVP)   | Alta      | Ambos [A]     |
| UC-013   | Consultar Calendario de Entrenamiento Adaptativo| PRD-4.5        | Fase 3 (IA)    | Media     | Premium [P]   |
| UC-014   | Iniciar Sesión de Running con GPS               | PRD-4.6        | Fase 2 (Inter) | Alta      | Ambos [A]     |
| UC-015   | Consultar Historial de Carreras                 | PRD-4.6        | Fase 2 (Inter) | Media     | Ambos [A]     |
| UC-016   | Registrar Horas de Sueño Manualmente            | PRD-4.7        | Fase 2 (Inter) | Media     | Ambos [A]     |
| UC-017   | Consultar Estadísticas de Sueño                 | PRD-4.7        | Fase 2 (Inter) | Media     | Ambos [A]     |
| UC-018   | Conectar Wearable (Google Fit / Apple HealthKit)| PRD-4.4        | Fase 2 (Inter) | Alta      | Premium [P]   |
| UC-019   | Sincronizar Datos de Wearable Automáticamente   | PRD-4.4        | Fase 2 (Inter) | Media     | Premium [P]   |
| UC-020   | Visualizar Planes de Suscripción                | PRD-2          | Fase 2 (Inter) | Alta      | Gratuito [G]  |
| UC-021   | Suscribirse a Plan Premium                      | PRD-2          | Fase 2 (Inter) | Alta      | Gratuito [G]  |
| UC-022   | Cancelar Suscripción Premium                    | PRD-2          | Fase 2 (Inter) | Media     | Premium [P]   |
| UC-023   | Gestionar Biblioteca de Ejercicios (CMS)        | PRD-5.1        | Fase 1 (MVP)   | Alta      | Backoffice    |
| UC-024   | Curar Base de Datos de Nutrición                | PRD-5.2        | Fase 1 (MVP)   | Alta      | Backoffice    |
| UC-025   | Auditar Reconocimiento de IA (Gemini)           | PRD-5.2        | Fase 3 (IA)    | Media     | Backoffice    |
| UC-026   | Consultar Dashboard de Analíticas y KPIs        | PRD-5.3        | Fase 2 (Inter) | Alta      | Backoffice    |
| UC-027   | Gestionar Usuarios y Soporte                    | PRD-5.4        | Fase 1 (MVP)   | Alta      | Backoffice    |
| UC-028   | Iniciar Sesión en Backoffice                    | PRD-5          | Fase 1 (MVP)   | Alta      | Backoffice    |
| UC-029   | Recibir Recordatorio de Hidratación             | PRD-4.3        | Fase 1 (MVP)   | Media     | Ambos [A]     |
| UC-030   | Configurar Preferencias de Notificaciones       | PRD-4.3        | Fase 1 (MVP)   | Baja      | Ambos [A]     |

### Resumen por Fase

| Fase                    | Cantidad de Casos de Uso | IDs                                                                                                 |
| ----------------------- | ------------------------ | --------------------------------------------------------------------------------------------------- |
| **Fase 1 — MVP**        | 16                       | UC-001 a UC-006, UC-008 a UC-012, UC-023, UC-024, UC-027 a UC-030                                  |
| **Fase 2 — Intermedia** | 10                       | UC-014 a UC-022, UC-026                                                                             |
| **Fase 3 — Premium/IA** | 4                        | UC-007, UC-013, UC-025                                                                              |

### Resumen por Plan

| Plan              | Cantidad | IDs                                                                                          |
| ----------------- | -------- | -------------------------------------------------------------------------------------------- |
| **Ambos [A]**     | 18       | UC-001 a UC-006, UC-008 a UC-012, UC-014 a UC-017, UC-029, UC-030                           |
| **Premium [P]**   | 5        | UC-007, UC-013, UC-018, UC-019, UC-022                                                      |
| **Gratuito [G]**  | 2        | UC-020, UC-021                                                                               |
| **Backoffice**    | 5        | UC-023 a UC-028                                                                              |

---

> [!NOTE]
> Este documento es un artefacto vivo que se actualizará conforme avancen las fases de desarrollo. Cualquier cambio en los requisitos del PRD debe reflejarse en la actualización correspondiente de los casos de uso y la matriz de trazabilidad.

---

*Documento generado para el proyecto NutriApp — Versión 1.0 — Borrador*
