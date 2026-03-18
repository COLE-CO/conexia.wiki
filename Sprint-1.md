# Conexia: LegalTech Solutions

## 1. Descripción del Negocio
Conexia es un proyecto de software tipo SaaS (Software as a Service) enfocado en el sector LegalTech. Nuestra meta es automatizar el flujo de trabajo de las firmas de abogados mediante una plataforma que centraliza expedientes, contratos y procesos legales. No estamos haciendo un CRUD básico; estamos montando una solución que garantiza la integridad de la data y la trazabilidad de cada movimiento jurídico en un entorno web seguro.

A diferencia de otros sistemas viejos o genéricos, Conexia está optimizado para el flujo real de un abogado, priorizando la seguridad de la información y una experiencia de usuario que no sea un dolor de cabeza para gente que no es del área técnica.

---

### Misión
Desarrollar herramientas de software con estándares de alta ingeniería para que las firmas de abogados dejen de depender de procesos manuales, asegurando que su información esté protegida, disponible y siempre sea precisa.

### Visión
Para el 2030, queremos que la arquitectura de Conexia sea el estándar tecnológico en el sector legal de la región, liderando la transición de las firmas tradicionales hacia una verdadera infraestructura digital escalable.

### Propuesta de Valor
Nuestra ventaja competitiva es el stack: usamos FastAPI y PostgreSQL para blindar la seguridad y el manejo de los datos, junto con React para entregar una interfaz rápida y reactiva. Básicamente, resolvemos el problema de las fugas de información y el desorden administrativo con una plataforma robusta y fácil de usar.

---

## 2. Análisis del Mercado

### Investigación de Mercado
El sector LegalTech está en su mejor momento debido a la digitalización de los procesos judiciales. Investigamos y la demanda de software que cumpla con seguridad de datos y disponibilidad en la nube ha subido casi un 18%. Las firmas ya se dieron cuenta de que los sistemas locales están mandados a recoger y están buscando migrar a la nube.
* Fuentes: Reportes de Justicia Digital 2025 y datos de servicios digitales de la Cámara de Comercio.

### Segmentación del Mercado
* Firmas Boutique: Despachos pequeños pero con casos pesados que necesitan seguridad nivel pro y control de acceso por roles (que nadie vea lo que no le toca).
* Abogados Independientes: Profesionales que necesitan tener toda su oficina en el navegador para trabajar desde cualquier lado.
* Departamentos Jurídicos de Empresas: Equipos que necesitan auditar procesos y sacar reportes de cumplimiento sin dar tantas vueltas.

### Clientes Objetivo 
* El Socio de la Firma: Es el que toma la decisión. Le preocupa el cumplimiento legal y que no se le pierda la data. Valora que el sistema sea estable y no se caiga.
* El Abogado que opera el sistema: Es el que lo usa todo el día. Quiere que el sistema sea rápido, que encuentre los documentos de una y que la interfaz sea limpia para no perder tiempo.
* Comportamiento: Son clientes que no perdonan errores técnicos. Valoran mucho las búsquedas rápidas y que la plataforma responda bien incluso con miles de registros en la base de datos.

# Casos de Pruebas (CP) – Sprint 1

## Diseño de Casos de Prueba

Las historias de usuario (HU) del Sprint 1 cuentan con criterios de aceptación definidos en el [backlog](https://github.com/orgs/COLE-CO/projects/4/views/1?filterQuery=label%3A%22Sprint+1%22).  
A partir de dichos criterios se diseñaron los casos de prueba funcionales (CP) con el objetivo de validar que el sistema cumpla con los requisitos definidos.

Cada caso de prueba está asociado a:

- Una **Historia de Usuario (HU)**
- Un **Criterio de Aceptación (CA)**
- Un **resultado esperado**

Los criterios de aceptación se redactan utilizando la estructura:

Dado que ocurre una situación inicial  
Cuando se realiza una acción  
Entonces el sistema debe producir un resultado esperado.

---

# HU-001 – Subir balance de las empresas clientes

## Historia de Usuario

Como usuario del módulo **Family Office**  
Quiero subir balances financieros de las empresas clientes  
Para gestionar y registrar la información financiera dentro del sistema.

---

## Criterios de aceptación

### CA-01 Subida de archivo

Dado que el usuario está autenticado en el sistema  
Cuando accede al módulo de balances y selecciona un archivo  
Entonces el sistema debe permitir cargar el balance correctamente.

### CA-02 Listado de balances

Dado que existen balances cargados en el sistema  
Cuando el usuario accede al listado de balances  
Entonces el sistema debe mostrar todos los balances registrados.

---

## Casos de prueba

### CP-01 Subida de balance

| Campo | Descripción |
|------|-------------|
| Historia de Usuario | HU-001 |
| Criterio de aceptación | CA-01 |
| Descripción | Verificar que el usuario puede subir un balance correctamente |
| Precondición | Usuario autenticado |
| Pasos | 1. Iniciar sesión <br> 2. Acceder al módulo Family Office <br> 3. Seleccionar empresa <br> 4. Subir archivo de balance |
| Resultado esperado | El sistema registra el balance correctamente |
| Resultado obtenido | *(Agregar después de ejecutar la prueba)* |
| Evidencia | *(Agregar captura de pantalla)* |

---

### CP-02 Visualización de balances

| Campo | Descripción |
|------|-------------|
| Historia de Usuario | HU-001 |
| Criterio de aceptación | CA-02 |
| Descripción | Verificar que los balances cargados aparecen en el listado |
| Precondición | Existe al menos un balance registrado |
| Pasos | 1. Iniciar sesión <br> 2. Acceder al módulo Family Office <br> 3. Ver listado de balances |
| Resultado esperado | Se muestran los balances cargados |
| Resultado obtenido | *(Agregar después de ejecutar la prueba)* |
| Evidencia | *(Agregar captura de pantalla)* |

---

# HU-014 – Barra lateral de navegación principal

## Historia de Usuario

Como usuario del sistema  
Quiero una barra lateral de navegación  
Para acceder rápidamente a las diferentes secciones del sistema.

---

## Criterios de aceptación

### CA-01 Visualización de sidebar

Dado que el usuario accede al sistema  
Cuando se carga la interfaz principal  
Entonces el sistema debe mostrar la barra lateral de navegación.

### CA-02 Navegación entre secciones

Dado que el usuario visualiza la barra lateral  
Cuando selecciona una opción del menú  
Entonces el sistema debe redirigir a la sección correspondiente.

---

## Casos de prueba

### CP-03 Visualización de la barra lateral

| Campo | Descripción |
|------|-------------|
| Historia de Usuario | HU-014 |
| Criterio de aceptación | CA-01 |
| Descripción | Verificar que la barra lateral aparece correctamente |
| Precondición | Usuario autenticado |
| Pasos | 1. Iniciar sesión <br> 2. Acceder al sistema |
| Resultado esperado | La barra lateral se muestra en la interfaz |
| Resultado obtenido | *(Agregar después de ejecutar la prueba)* |
| Evidencia | *(Agregar captura de pantalla)* |

---

### CP-04 Navegación entre secciones

| Campo | Descripción |
|------|-------------|
| Historia de Usuario | HU-014 |
| Criterio de aceptación | CA-02 |
| Descripción | Verificar que la navegación mediante la barra lateral funciona correctamente |
| Precondición | Usuario autenticado |
| Pasos | 1. Seleccionar una opción del menú lateral |
| Resultado esperado | El sistema redirige a la sección correspondiente |
| Resultado obtenido | *(Agregar después de ejecutar la prueba)* |
| Evidencia | *(Agregar captura de pantalla)* |

---

# HU-015 – Paleta de colores consistente

## Historia de Usuario

Como usuario del sistema  
Quiero que la interfaz mantenga una paleta de colores consistente  
Para mejorar la experiencia visual y la usabilidad.

---

## Criterios de aceptación

### CA-01 Consistencia visual

Dado que el usuario navega por el sistema  
Cuando accede a diferentes secciones de la aplicación  
Entonces la interfaz debe mantener una paleta de colores consistente.

---

## Caso de prueba

### CP-05 Consistencia de la interfaz

| Campo | Descripción |
|------|-------------|
| Historia de Usuario | HU-015 |
| Criterio de aceptación | CA-01 |
| Descripción | Verificar que la interfaz mantiene una paleta de colores consistente |
| Precondición | Aplicación en ejecución |
| Pasos | 1. Iniciar sesión <br> 2. Navegar entre diferentes módulos |
| Resultado esperado | La paleta de colores se mantiene consistente |
| Resultado obtenido | *(Agregar después de ejecutar la prueba)* |
| Evidencia | *(Agregar captura de pantalla)* |

---

# Ejecución de pruebas

La ejecución de los casos de prueba debe quedar documentada mediante evidencia visual (capturas de pantalla o videos).

| Caso de prueba | Resultado | Evidencia |
|---------------|-----------|-----------|
| CP-01 | *(Pendiente)* | *(Agregar captura)* |
| CP-02 | *(Pendiente)* | *(Agregar captura)* |
| CP-03 | *(Pendiente)* | *(Agregar captura)* |
| CP-04 | *(Pendiente)* | *(Agregar captura)* |
| CP-05 | *(Pendiente)* | *(Agregar captura)* |

---

# Reporte de errores

Si durante la ejecución de los casos de prueba se detectan fallos, estos deben registrarse como **bugs** en la herramienta de gestión del proyecto.

| Bug ID | Caso de prueba asociado | Descripción | Estado |
|-------|------------------------|-------------|-------|
| BUG-01 | *(CP relacionado)* | *(Descripción del error encontrado)* | Abierto |

En caso de no detectarse errores durante la ejecución de las pruebas se registrará lo siguiente:

"Durante la ejecución de los casos de prueba no se identificaron errores críticos en las funcionalidades implementadas."

---

# Conexión HU – CP – Bugs

Existe una relación directa entre los elementos del proceso de validación:

Historia de Usuario → Criterio de Aceptación → Caso de Prueba → Bug (en caso de error)

## Ejemplo de trazabilidad

HU-001 Subir balance de empresas clientes  
- CA-01 Subida de archivo → CP-01  
- CA-02 Listado de balances → CP-02  

HU-014 Barra lateral de navegación  
- CA-01 Visualización sidebar → CP-03  
- CA-02 Navegación entre secciones → CP-04  

HU-015 Paleta de colores consistente  
- CA-01 Consistencia visual → CP-05

# Calidad del Software

## Estándares de nombramiento
El proyecto debe de seguir un estándar de nombramiento claro y conciso.
Este debe de estar documentado en la Wiki, al igual que una justificación del mismo. Idealmente, se deberá seguir un estándar oficial del lenguaje o *framework*, o un estándar reconocido por la comunidad. Agregar las debidas referencias.

## Análisis estático de código
El proyecto debe de usar al menos una herramienta de análisis estático de código.
Se deberá configurar la herramienta al gusto del equipo de trabajo; se recomienda iniciar con un modo estricto o un modo recomendado por la comunidad.
La(s) herramienta(s) a utilizar deberá ser documentada(s) en la Wiki, al igual que una justificación de su elección y configuración.
* **Puntos adicionales** si los estándares de nombramiento son enforzados por la(s) herramienta(s) de análisis estático de código.
* **Puntos adicionales** si la herramienta soporta corrección automática de errores estéticos, también conocidos como formateadores de código.

## Extras
* Seguir un *branching strategy* para Git, como: GitFlow, Github Flow, Trunk Based Development, etc. Documentar en la Wiki la estrategia usada y su justificación.
* Tener un pipeline de integración continua que automatice el proceso de calidad. Conectar dicho pipeline con el repositorio de código, y bloquear la fusión de un pull request hasta que el pipeline este "green" y tenga un *approval* (aprobado) de revisión de pares.
* Herramientas de análisis de seguridad y vulnerabilidades.
