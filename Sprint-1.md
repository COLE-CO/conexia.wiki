# Conexia

# 1. Descripción del Negocio

### ¿Qué es Conexia?
Conexia es una plataforma SaaS de gestión financiera especializada para el sector LegalTech. Está diseñada para los equipos contables y financieros que operan dentro de las firmas de abogados, permitiéndoles centralizar, auditar y gestionar la información económica de sus portafolios de clientes y de la propia firma en un solo lugar.

A diferencia de un software contable genérico, Conexia entiende el flujo de una firma jurídica. Facilita la administración de estructuras complejas como Family Offices y la trazabilidad de balances, garantizando que el contador de la firma tenga control total sobre la data financiera sin depender de procesos manuales o correos dispersos.

### **Misión**

Dotar a los departamentos contables de las firmas de abogados con herramientas de alta ingeniería que automaticen la gestión de balances y reportes, asegurando la integridad de la información financiera y optimizando los tiempos de respuesta ante socios y clientes.

### **Visión**

Para el 2030, ser la infraestructura SaaS estándar para la gestión financiera en el sector legal, permitiendo que las firmas de abogados operen con una precisión contable de nivel internacional.

### **Propuesta de Valor**
Optimizamos la labor del contador dentro de la firma jurídica mediante:
* **Control Especializado:** Gestión de balances por empresa o cliente (Family Office) con separación estricta de datos mediante arquitectura multi-tenant.
* **Seguridad de Grado Legal:** Almacenamiento cifrado en AWS S3 para estados financieros, protegidos por una arquitectura robusta en FastAPI.
* **Eficiencia Operativa:** Eliminación del desorden de archivos mediante una interfaz moderna en React que centraliza toda la "fuente de verdad" financiera de la firma.

---

## 2. Análisis del Mercado

### **Contexto y Oportunidad**
Las firmas legales que administran patrimonios de terceros (ej. Family Offices) exigen una trazabilidad contable impecable. Actualmente, los departamentos contables de estas firmas dependen de herramientas genéricas, hojas de cálculo y correos dispersos, lo que eleva el riesgo de errores y exposición de datos sensibles. Conexia nace para llenar esta brecha, ofreciendo una infraestructura donde la seguridad jurídica se encuentra con la precisión financiera.

### Segmentación del Mercado
El mercado objetivo se concentra en organizaciones que requieren aislamiento estricto de datos financieros:
* ****Firmas Boutique (Wealth Management):**** Despachos especializados en clientes de alto patrimonio que requieren confidencialidad absoluta y separación de bases de datos por cada grupo familiar o empresa.
* ****Firmas Corporativas (Mid-Market):**** Organizaciones con múltiples áreas de práctica (ej. Cole&Co y Family Office) que necesitan centralizar a sus distintos equipos contables bajo una misma plataforma con control de acceso por roles (RBAC).
* ****Abogados Independientes:**** Profesionales que necesitan tener toda su oficina en el navegador para trabajar desde cualquier lado.

## Clientes Objetivo 
### **Perfiles de Usuario (Insights)**
* ****Administrador Financiero / Contador Jefe (admin):****

****Rol:**** Supervisa la infraestructura del sistema. Es el único autorizado para crear cuentas de otros empleados y definir a qué vertical de negocio pertenecen.

****Prioridad:**** Control absoluto sobre quién entra al sistema y garantía de que las políticas de seguridad (como el cambio obligatorio de contraseñas) se cumplan.

* ****Contador Especializado (contador_family_office / contador_cole_co):****

**** Rol: **** El operador diario. Entra al sistema, selecciona la empresa/cliente sobre la que va a trabajar y gestiona sus estados financieros (mensuales y anuales).

****Prioridad:**** Carga rápida de balances, interfaz sin fricciones que le permita cambiar fácilmente de cliente y certeza de que el historial documental no se perderá ni se mezclará con el de otras áreas.

### Casos de Pruebas (CP) – Sprint 1

## Diseño de Casos de Prueba

Las historias de usuario (HU) del Sprint 1 cuentan con criterios de aceptación definidos en el [backlog](https://github.com/orgs/COLE-CO/projects/4/views/1?filterQuery=label%3A%22Sprint+1%22).  
A partir de dichos criterios se diseñaron los casos de prueba funcionales (CP) con el objetivo de validar que el sistema cumpla con los requisitos definidos.

Cada caso de prueba está asociado a:

- Una **Historia de Usuario (HU)**
- Un **Criterio de Aceptación (CA)**
- Un **resultado esperado**

---

# HU-001 – Subir balance de las empresas clientes

## Historia de Usuario

Como usuario del módulo **Family Office**  
Quiero subir balances financieros de las empresas clientes  
Para gestionar y registrar la información financiera dentro del sistema.

---

## Criterios de aceptación

### CA-01 Selección de entidad

El sistema debe mostrar un listado desplegable para seleccionar la empresa cliente antes de habilitar la carga.

### CA-02 Validación de selección

Se debe impedir la subida de archivos si no hay una empresa seleccionada, mostrando el mensaje: "Se debe seleccionar una empresa antes".

---

## Casos de prueba

### CP-01 Selección de entidad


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
