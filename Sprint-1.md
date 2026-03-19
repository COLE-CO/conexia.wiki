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

* ****Contador Especializado:****

****Rol:**** El operador diario. Entra al sistema, selecciona la empresa/cliente sobre la que va a trabajar y gestiona sus estados financieros (mensuales y anuales).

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

## Índice

- [Módulo de Autenticación](#módulo-de-autenticación)
  - [HU-AUTH: Login y Control de Acceso](#hu-auth-login-y-control-de-acceso)
- [EPIC: Experiencia de Usuario y Visualización de Información](#epic-experiencia-de-usuario-y-visualización-de-información)
  - [HU-014: Barra Lateral de Navegación Principal](#hu-014-barra-lateral-de-navegación-principal)
  - [HU-015: Paleta de Colores Consistente](#hu-015-paleta-de-colores-consistente)
  - [HU-017: Dashboard de Resumen Operativo](#hu-017-dashboard-de-resumen-operativo)
  - [HU-019: Módulo de Configuración de Perfil y Preferencias](#hu-019-módulo-de-configuración-de-perfil-y-preferencias)
- [EPIC: Gestión Contable Family Office](#epic-gestión-contable-family-office)
  - [HU-001: Subir Balance de las Empresas Clientes](#hu-001-subir-balance-de-las-empresas-clientes)
  - [HU-004: Organización de Información Contable por Empresa](#hu-004-organización-de-información-contable-por-empresa)
  - [HU-005: Historial de Balances por Empresa Cliente](#hu-005-historial-de-balances-por-empresa-cliente)
  - [HU-010: Gestión de Vencimientos](#hu-010-gestión-de-vencimientos)
- [Resumen de Ejecución](#resumen-de-ejecución)

---

## Módulo de Autenticación

### HU-AUTH: Login y Control de Acceso

> *Como Usuario, quiero poder ingresar a la plataforma con mi correo y contraseña para acceder a mis funciones y asegurar que mi información esté protegida.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|-----------|
| CP-AUTH-01 | Validación de credenciales | Login exitoso como Administrador | Correo y contraseña válidos de perfil Administrador | Acceso concedido, interfaz de Administrador cargada | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-AUTH-02 | Validación de credenciales | Login exitoso como Contador | Correo y contraseña válidos de perfil Contador | Acceso concedido, interfaz de Contador cargada | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-AUTH-03 | Control de errores | Login con contraseña incorrecta | Correo válido, contraseña incorrecta | Alerta clara: credenciales no coinciden, acceso denegado | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-AUTH-04 | Control de errores | Login con correo no registrado | Correo no registrado en el sistema | Alerta clara: credenciales no coinciden, acceso denegado | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-AUTH-05 | Cierre de sesión seguro | Cerrar sesión restringe acceso posterior | Usuario autenticado selecciona "Salir" | Sesión finalizada, acceso restringido hasta nueva autenticación | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |

---

## EPIC: Experiencia de Usuario y Visualización de Información

### HU-014: Barra Lateral de Navegación Principal

> *Como Usuario, quiero una barra lateral desplegable con acceso a todas las secciones de la aplicación, para navegar rápidamente entre tareas contables y de tesorería.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|-----------|
| CP-014-01 | Ubicación y estado inicial | Barra lateral carga persistente al izquierdo al iniciar sesión | Usuario inicia sesión exitosamente | Barra lateral visible en costado izquierdo desde el inicio | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-014-02 | Control de visualización | Minimizar barra lateral con botón dedicado | Usuario hace clic en botón de minimizar barra | Barra lateral se colapsa, área de trabajo se expande | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-014-03 | Control de visualización | Expandir barra lateral minimizada | Barra colapsada, usuario hace clic en botón de expandir | Barra lateral se expande mostrando todos los ítems | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-014-04 | Indicador de sección activa | Sección activa resaltada visualmente en el menú | Usuario navega a la sección de Vencimientos | Ícono/nombre de Vencimientos resaltado en el menú | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |

---

### HU-015: Paleta de Colores Consistente

> *Como usuario, quiero que la aplicación utilice una paleta de colores consistente y bien definida, para que la interfaz tenga una apariencia profesional y coherente.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|-----------|
| CP-015-01 | Uniformidad en acciones | Todos los botones principales comparten el mismo color | Navegación por todos los módulos de la aplicación | Color idéntico en todos los botones de acción principal | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-015-02 | Legibilidad y contraste | Fondos neutros garantizan legibilidad del texto | Revisión visual de áreas de trabajo y fondos de módulos | Texto contable claramente legible sobre fondos neutros | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |

---

### HU-017: Dashboard de Resumen Operativo

> *Como Usuario, quiero una pantalla principal que centralice los conteos de tareas, obligaciones y pagos, para tener una visión rápida de los pendientes más urgentes.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|-----------|
| CP-017-01 | Métricas clave — Vencimientos próximos | Tarjeta de vencimientos próximos muestra total correcto | Sistema con obligaciones próximas a vencer registradas | Tarjeta muestra conteo actualizado de vencimientos próximos | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-017-02 | Métricas clave — Pagos pendientes | Tarjeta de pagos pendientes muestra total correcto | Sistema con pagos pendientes registrados | Tarjeta muestra conteo actualizado de pagos pendientes | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-017-03 | Métricas clave — Alertas vencidas | Tarjeta de alertas vencidas muestra total correcto | Sistema con alertas vencidas registradas | Tarjeta muestra conteo actualizado de alertas vencidas | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-017-04 | Navegación contextual — Obligación | Botón de creación redirige a formulario de Obligación | Usuario hace clic en botón "Nueva Obligación" en Dashboard | Redirección automática al formulario del módulo de Obligación | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-017-05 | Navegación contextual — Pago | Botón de creación redirige a formulario de Pago | Usuario hace clic en botón "Nuevo Pago" en Dashboard | Redirección automática al formulario del módulo de Pago | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |

---

### HU-019: Módulo de Configuración de Perfil y Preferencias

> *Como Usuario, quiero tener un módulo de configuración para actualizar mis datos personales y personalizar qué tipo de alertas quiero recibir.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|-----------|
| CP-019-01 | Visualización de perfil | Sección de Configuración muestra datos del usuario activo | Usuario autenticado accede a Configuración | Nombre, Correo y Rol del usuario activo visibles | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-019-02 | Personalización de alertas — desactivar | Desactivar un tipo de alerta oculta elementos relacionados | Usuario desactiva alerta de "Vencimientos próximos" | Elementos de interfaz relacionados ocultos inmediatamente | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-019-03 | Personalización de alertas — activar | Reactivar un tipo de alerta muestra elementos relacionados | Usuario activa nuevamente alerta de "Vencimientos próximos" | Elementos de interfaz relacionados visibles de nuevo | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-019-04 | Aplicación de cambios | Guardar cambios persiste la configuración | Usuario modifica preferencias y presiona "Guardar cambios" | Cambios guardados, configuración actualizada exitosamente | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-019-05 | Aplicación de cambios | Configuración persistente tras cerrar y reabrir sesión | Usuario guarda cambios, cierra sesión y vuelve a ingresar | Preferencias guardadas se mantienen activas | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |

---

## EPIC: Gestión Contable Family Office

### HU-001: Subir Balance de las Empresas Clientes

> *Como contador del Family Office, quiero subir el balance general de cada empresa cliente, para centralizar su información contable.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|-----------|
| CP-001-01 | Selección de entidad | Listado desplegable para seleccionar empresa disponible | Usuario autenticado accede al módulo de subida de balance | Desplegable con lista de empresas cliente visible | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-001-02 | Validación de selección | Intentar subir archivo sin empresa seleccionada | Ninguna empresa seleccionada, archivo .pdf adjunto | Mensaje: "Se debe seleccionar una empresa antes" | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-001-03 | Restricción de formato | Subir archivo con formato no permitido (.docx) | Empresa seleccionada, archivo .docx adjunto | Error de validación: solo se permiten .pdf y .xlsx | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-001-04 | Restricción de formato | Subir archivo con formato permitido (.pdf) | Empresa seleccionada, archivo .pdf válido adjunto | Archivo aceptado y proceso de carga iniciado | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-001-05 | Feedback de carga | Barra de progreso visible durante la carga | Empresa seleccionada, archivo .pdf en proceso de subida | Barra de progreso visible o indicador "Carga exitosa" | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-001-06 | Manejo de errores | Subir archivo corrupto o demasiado pesado | Archivo .pdf dañado o que excede el límite de tamaño | Mensaje de error claro bloqueando la subida | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |

---

### HU-004: Organización de Información Contable por Empresa

> *Como Contador del Family Office, quiero que toda la información contable esté organizada por empresa cliente, para evitar mezclar datos entre diferentes compañías.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|-----------|
| CP-004-01 | Contexto de trabajo inicial | Selección obligatoria de empresa al iniciar sesión | Usuario autenticado intenta acceder a módulos sin empresa seleccionada | Sistema bloquea acceso y obliga a seleccionar empresa cliente | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-004-02 | Identificador visual | Nombre de empresa permanece visible en encabezado | Empresa "ABC S.A." seleccionada, navegación entre módulos | Nombre "ABC S.A." visible en encabezado en todo momento | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-004-03 | Selector de cliente rápido | Cambiar empresa sin cerrar sesión | Empresa activa, usuario abre desplegable y selecciona otra empresa | Empresa cambia sin cerrar sesión, datos actualizados | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-004-04 | Personalización de documentos | PDF generado incluye nombre y logo de empresa | Empresa con logo seleccionada, usuario genera reporte | PDF incluye nombre y logo de la empresa en encabezado | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |

---

### HU-005: Historial de Balances por Empresa Cliente

> *Como Contador del Family Office, quiero tener una lista de todos los balances que he subido anteriormente para cada empresa, para poder ver las fechas y descargar los archivos si necesito revisar algo del pasado.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|-----------|
| CP-005-01 | Orden cronológico | Balances ordenados de más reciente a más antiguo | Empresa con múltiples balances cargados en diferentes fechas | Lista ordenada de más reciente a más antiguo | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-005-02 | Sistema de filtros — por año | Filtrar balances por año específico | Filtro: año 2024 | Solo se muestran balances del año 2024 | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-005-03 | Sistema de filtros — por mes | Filtrar balances por mes | Filtro: mes Marzo | Solo se muestran balances del mes de Marzo | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-005-04 | Sistema de filtros — búsqueda | Buscar balance por palabra clave | Texto de búsqueda: "balance_general_2024" | Se muestra el balance que coincide con la búsqueda | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-005-05 | Gestión de errores y borrado | Eliminar balance solicita confirmación previa | Usuario selecciona eliminar un balance del historial | Solicitud de confirmación antes de eliminar el registro | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-005-06 | Gestión de errores y borrado | Cancelar eliminación conserva el balance | Usuario selecciona eliminar y cancela en confirmación | Balance permanece en el historial sin cambios | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |

---

### HU-010: Gestión de Vencimientos

> *Como Contador, quiero ver una lista de todas mis obligaciones pendientes, con colores que me avisen cuáles son urgentes, y poder cambiarlas, borrarlas o confirmarlas, para evitar sanciones por vencimiento.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|-----------|
| CP-010-01 | Semaforización — rojo | Obligación vencida se marca en rojo | Obligación con fecha de vencimiento pasada | Color rojo asignado automáticamente | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-010-02 | Semaforización — amarillo | Obligación con vencimiento en 5-7 días se marca en amarillo | Obligación con vencimiento en 6 días | Color amarillo asignado automáticamente | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-010-03 | Semaforización — gris/azul | Obligación a tiempo se marca en gris/azul | Obligación con vencimiento en 30 días | Color gris o azul asignado automáticamente | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-010-04 | Agrupación por empresa | Registros agrupados por empresa cliente | Múltiples obligaciones de distintas empresas | Registros agrupados visualmente por cada empresa cliente | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-010-05 | Validación de creación | Nueva obligación asignada estado Pendiente por defecto | Creación de nueva obligación sin definir estado | Estado "Pendiente" asignado automáticamente | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-010-06 | Validación de creación | Guardado bloqueado con campos obligatorios vacíos | Formulario con campos obligatorios sin completar | Sistema bloquea el guardado y señala los campos faltantes | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |
| CP-010-07 | Flujo de cumplimiento | Confirmar obligación cambia estado a Cumplido | Obligación pendiente, usuario presiona Confirmar | Estado "Cumplido", color gris, desplazada al final de la lista | [ COMPLETAR ] | [ COMPLETAR ] | [ COMPLETAR ] |

---

## Resumen de Ejecución

| Historia de Usuario | Total Casos | ✅ Aprobados | ❌ Fallidos | ⏳ Pendientes | Observaciones |
|--------------------|:-----------:|:-----------:|:----------:|:-------------:|---------------|
| HU-AUTH: Login y Control de Acceso | 5 | | | | |
| HU-014: Barra Lateral de Navegación | 4 | | | | |
| HU-015: Paleta de Colores Consistente | 2 | | | | |
| HU-017: Dashboard de Resumen Operativo | 5 | | | | |
| HU-019: Configuración de Perfil | 5 | | | | |
| HU-001: Subir Balance de Empresas | 6 | | | | |
| HU-004: Organización por Empresa | 4 | | | | |
| HU-005: Historial de Balances | 6 | | | | |
| HU-010: Gestión de Vencimientos | 7 | | | | |
| **TOTAL** | **44** | | | | |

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

---

# Calidad del Software

## 1. Estándares de Nombramiento

El proyecto se divide en dos entornos con estándares oficiales dictados por sus respectivas comunidades. El incumplimiento de estos estándares es detectado y enforzado automáticamente por nuestras herramientas de análisis estático.

**Backend (Python):** Se sigue el estándar oficial PEP 8.
- Variables, funciones y métodos: `snake_case`
- Clases y Modelos SQLAlchemy: `PascalCase`
- Constantes: `UPPER_SNAKE_CASE`

**Frontend (React/TypeScript):** Se aplican reglas estrictas mediante `@typescript-eslint/naming-convention`.
- Variables: `camelCase` o `UPPER_CASE` (para constantes)
- Funciones: `camelCase` (funciones lógicas/servicios) o `PascalCase` (Componentes de React)
- Tipos, Interfaces y Clases: `PascalCase`

**Justificación:** Seguir las convenciones oficiales reduce la carga cognitiva al leer el código y evita inconsistencias en la base del proyecto.

---

## 2. Análisis Estático y Formateo de Código

Se emplean herramientas independientes para la lógica/estilo y para el formateo visual, evitando solapamientos y mejorando el rendimiento del tooling.

**Backend (Ruff):** Configurado como linter y formateador unificado. Aplica las siguientes familias de reglas:
- `E`, `F`: Errores lógicos y violaciones de estilo PEP8
- `N`: Verificación estricta de nomenclaturas (PEP8 Naming)
- `I`: Ordenamiento automatizado de importaciones (equivalente a isort)
- `B`: Detección de posibles errores de diseño (flake8-bugbear)
- `UP`: Actualización automática a la sintaxis más reciente de Python (pyupgrade)

**Frontend (ESLint + Prettier):** Las herramientas corren de forma separada.
- **ESLint (Flat Config):** Se encarga exclusivamente de analizar lógica, tipado estricto de TypeScript y las convenciones de nombramiento.
- **Prettier:** Se encarga exclusivamente del formateo visual del código. Se utiliza `eslint-config-prettier` para desactivar cualquier regla de ESLint que interfiera con el formato.

**Justificación:** La separación de responsabilidades en el frontend acelera el entorno de desarrollo. En el backend, Ruff centraliza el análisis en una sola herramienta escrita en Rust, optimizando los tiempos de ejecución en comparación con usar Flake8, Black e isort por separado.

---

## 3. Estrategia de Ramas (Branching Strategy)

El equipo utiliza **GitHub Flow Estricto**.

- La rama `main` es sagrada, siempre desplegable y está protegida.
- Todo desarrollo se hace en ramas de vida corta derivadas de `main` con prefijos semánticos:
  - `feature/` — nuevas características
  - `fix/` — corrección de errores
  - `hotfix/` — correcciones urgentes en producción
  - `refactor/` — mejoras internas
  - `chore/` — configuración y mantenimiento del repositorio
- La fusión a `main` se realiza exclusivamente mediante **Squash and Merge**.

**Justificación:** GitHub Flow es ideal para equipos ágiles pequeños y aplicaciones SaaS con integración continua. Evita el "Merge Hell" que suele ocurrir con estrategias más complejas como GitFlow.

---

## 4. Integración Continua y Seguridad

El proyecto cuenta con un pipeline de Integración Continua (CI) configurado en GitHub Actions. Todo Pull Request hacia la rama `main` dispara automáticamente dos jobs que corren en paralelo:

**`backend-quality` (Python 3.11)**
- Verificación de formato: `ruff format --check src/`
- Análisis estricto de código: `ruff check src/`
- Análisis de vulnerabilidades con Bandit sobre el directorio `src/`, configurado mediante `bandit.yaml` para gestionar exclusiones controladas:
  - `B101`: omitido por uso legítimo de `assert` en entornos de desarrollo y tests
  - `B105`: omitido por falso positivo del tipo de token OAuth2 estándar (`"bearer"`)

**`frontend-quality` (Node 20)**
- Instalación limpia de dependencias: `npm ci`
- Análisis lógico y de nomenclatura: `npm run lint`
- Verificación de formato visual: `npm run format:check`

**Regla de Bloqueo:** Es obligatorio que ambos jobs del pipeline estén en estado exitoso (verde) y contar con al menos 2 revisiones de pares aprobadas para poder fusionar código hacia `main`.

---

## Referencias

- [PEP 8 — Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [Ruff Documentation](https://docs.astral.sh/ruff/)
- [ESLint Flat Config](https://eslint.org/docs/latest/use/configure/configuration-files)
- [Prettier Documentation](https://prettier.io/docs/en/)
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Bandit — Python Security Linter](https://bandit.readthedocs.io/)
