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

# 2. Análisis del Mercado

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

---

# Sección 3. Producto o Servicio
### Descripción del Producto / Servicio

Durante el Sprint 1 se desarrolló una primera versión funcional de una aplicación orientada a la gestión financiera y administrativa para el área de Family Office y el área interna de Cole&Co.

Esta versión inicial se enfoca en resolver el problema de la dispersión y desorganización de la información contable, centralizando los datos clave en un solo sistema.

Las funcionalidades implementadas en este sprint incluyen:

* Carga de balances generales, permitiendo registrar la información contable de las empresas cliente.
* Organización de la información por empresa, facilitando la gestión independiente de cada cliente.
* Visualización del historial de balances, permitiendo consultar registros previamente cargados.
* Gestión de vencimientos y obligaciones, para llevar control de fechas importantes y reducir el riesgo de incumplimientos.
* Dashboard de resumen operativo, que presenta información general de manera clara e intuitiva.
* Barra lateral de navegación, que facilita el acceso a los distintos módulos del sistema.
* Acceso al sistema con autenticación, garantizando control básico de usuarios.

Estas funcionalidades permiten, desde el Sprint 1:

* Centralizar información financiera previamente dispersa.
* Reducir el uso de herramientas externas como hojas de cálculo.
* Tener una visión organizada de balances y vencimientos.
* Mejorar el acceso y consulta de información por empresa.

Aunque el sistema aún se encuentra en una etapa inicial, esta versión ya aporta valor al usuario al establecer una base sólida para la gestión estructurada de la información financiera.

### Propuesta de Valor

La propuesta de valor de esta primera versión del producto se basa en la centralización y organización de la información financiera, reduciendo la complejidad operativa del proceso actual.

En este Sprint 1, el sistema ofrece:

* Un único punto de acceso a la información contable, eliminando la dispersión de datos.
* Mayor organización por empresa, facilitando la gestión de múltiples clientes.
* Mejor control de vencimientos, reduciendo riesgos asociados a olvidos o desorden.
* Interfaz clara e intuitiva, que permite una rápida adopción por parte de los usuarios.

Adicionalmente, el sistema sienta las bases para su principal diferenciador futuro:

* La generación de reportes financieros mediante inteligencia artificial, que permitirá automatizar el análisis de información y reducir significativamente el trabajo manual.

De esta manera, incluso en su primera versión, la solución comienza a transformar la forma en que se gestionan los procesos financieros, mejorando la eficiencia y preparando el camino para funcionalidades más avanzadas en siguientes sprints.

---
# CONTRARO CON COLE&CO
https://eafit-my.sharepoint.com/:w:/g/personal/sramirez3_eafit_edu_co/IQAtDGdjMZTPSJJapXHL9bKcAdl9zfUWI7Z9gw10AZMLbgw?e=ca60pB

---

# Plan de Casos de Prueba — COLE-CO / conexia

**Convenciones de Estado:**
|  Aprobado |  Fallido |  Pendiente |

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
- [Conexión HU — CP — Errores](#conexión-hu--cp--errores)

---

## Módulo de Autenticación

### HU-AUTH: Login y Control de Acceso

> *Como Usuario, quiero poder ingresar a la plataforma con mi correo y contraseña para acceder a mis funciones y asegurar que mi información esté protegida.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-AUTH-01 | Validación de credenciales | Login exitoso como Administrador | Correo y contraseña válidos de perfil Administrador | Se produce el acceso al dashboard con permisos de Administrador cuando las credenciales son correctas | El sistema autentica al usuario y redirige al dashboard con permisos de Administrador | Aprobado |
| CP-AUTH-02 | Validación de credenciales | Login exitoso como Contador | Correo y contraseña válidos de perfil Contador | Se produce el acceso al dashboard con permisos de Contador cuando las credenciales son correctas | El sistema autentica al usuario y redirige al dashboard con permisos de Contador | Aprobado |
| CP-AUTH-03 | Control de errores | Login con contraseña incorrecta | Correo válido, contraseña incorrecta | Se produce el mensaje de error de credenciales cuando se ingresa una contraseña incorrecta | Se muestra mensaje de error indicando que las credenciales no coinciden y el acceso es denegado | Aprobado |
| CP-AUTH-04 | Control de errores | Login con correo no registrado | Correo no registrado en el sistema | Se produce el mensaje de error de credenciales cuando el correo no existe en el sistema | Se muestra mensaje de error indicando que las credenciales no coinciden y el acceso es denegado | Aprobado |
| CP-AUTH-05 | Cierre de sesión seguro | Cerrar sesión restringe acceso posterior | Usuario autenticado selecciona "Salir" | Se produce el cierre de sesión y restricción de acceso cuando el usuario selecciona Salir | La sesión se cierra correctamente y al intentar acceder por URL directa el sistema redirige al login | Aprobado |

![Evidencia HU-AUTH](https://github.com/user-attachments/assets/690ef74d-d74c-42c5-9ecf-02f87659aede)

---

## EPIC: Experiencia de Usuario y Visualización de Información

### HU-014: Barra Lateral de Navegación Principal

> *Como Usuario, quiero una barra lateral desplegable con acceso a todas las secciones de la aplicación, para navegar rápidamente entre tareas contables y de tesorería.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-014-01 | Ubicación y estado inicial | Barra lateral carga persistente al izquierdo al iniciar sesión | Usuario inicia sesión exitosamente | Se produce la carga de la barra lateral en el costado izquierdo cuando el usuario inicia sesión | La barra lateral se carga correctamente en el costado izquierdo de la interfaz de forma persistente al iniciar sesión | Aprobado |
| CP-014-02 | Control de visualización | Minimizar barra lateral con botón dedicado | Usuario hace clic en botón de minimizar barra | Se produce el colapso de la barra lateral y expansión del área de trabajo cuando se presiona el botón de minimizar | Al hacer clic en el botón la barra lateral se colapsa y el área de trabajo ocupa el espacio liberado | Aprobado |
| CP-014-03 | Control de visualización | Expandir barra lateral minimizada | Barra colapsada, usuario hace clic en botón de expandir | Se produce la expansión de la barra lateral con todos sus ítems cuando se presiona el botón de expandir | Al hacer clic en el botón la barra lateral se expande mostrando todos los ítems del menú correctamente | Aprobado |
| CP-014-04 | Indicador de sección activa | Sección activa resaltada visualmente en el menú | Usuario navega a la sección de Vencimientos | Se produce el resaltado visual del ícono y nombre de la sección cuando el usuario se encuentra en ella | No se ve el ícono y nombre de la sección activa resaltado en el menú | Pendiente |

![Evidencia HU-014](https://github.com/user-attachments/assets/d5bf8bb9-2b81-4442-85dc-cde1379a2248)

---

### HU-015: Paleta de Colores Consistente

> *Como usuario, quiero que la aplicación utilice una paleta de colores consistente y bien definida, para que la interfaz tenga una apariencia profesional y coherente.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-015-01 | Uniformidad en acciones | Todos los botones principales comparten el mismo color | Navegación por todos los módulos de la aplicación | Se produce la visualización de color idéntico en todos los botones de acción principal cuando se navega por los módulos | Se verifica que todos los botones de acción principal (Guardar, Confirmar, Crear) comparten el mismo color en todos los módulos | Aprobado |
| CP-015-02 | Legibilidad y contraste | Fondos neutros garantizan legibilidad del texto | Revisión visual de áreas de trabajo y fondos de módulos | Se produce una visualización legible del texto contable cuando los fondos están en tonos neutros | El texto en todas las vistas es legible, con fondos en tonos neutros que no generan problemas de contraste | Aprobado |

---

### HU-017: Dashboard de Resumen Operativo

> *Como Usuario, quiero una pantalla principal que centralice los conteos de tareas, obligaciones y pagos, para tener una visión rápida de los pendientes más urgentes.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-017-01 | Métricas clave — Vencimientos próximos | Tarjeta de vencimientos próximos muestra total correcto | Sistema con obligaciones próximas a vencer registradas | Se produce el cálculo y muestra del conteo de vencimientos próximos cuando se carga el Dashboard | La tarjeta refleja correctamente el número de obligaciones próximas a vencer registradas en el sistema | Aprobado |
| CP-017-02 | Métricas clave — Pagos pendientes | Tarjeta de pagos pendientes muestra total correcto | Sistema con pagos pendientes registrados | Se produce el cálculo y muestra del conteo de pagos pendientes cuando se carga el Dashboard | La tarjeta refleja correctamente el número de pagos pendientes registrados en el sistema | Aprobado |
| CP-017-03 | Métricas clave — Alertas vencidas | Tarjeta de alertas vencidas muestra total correcto | Sistema con alertas vencidas registradas | Se produce el cálculo y muestra del conteo de alertas vencidas cuando se carga el Dashboard | La tarjeta refleja correctamente el número de alertas vencidas registradas en el sistema | Aprobado |
| CP-017-04 | Navegación contextual — Obligación | Botón de creación redirige a formulario de Obligación | Usuario hace clic en botón "Nueva Obligación" en Dashboard | Se produce la redirección al formulario de Obligación cuando se hace clic en el botón correspondiente | Al hacer clic el sistema redirige correctamente al formulario de creación del módulo de Obligación | Aprobado |
| CP-017-05 | Navegación contextual — Pago | Botón de creación redirige a formulario de Pago | Usuario hace clic en botón "Nuevo Pago" en Dashboard | Se produce la redirección al formulario de Pago cuando se hace clic en el botón correspondiente | Al hacer clic el sistema redirige correctamente al formulario de creación del módulo de Pago | Aprobado |

![Evidencia HU-017](https://github.com/user-attachments/assets/79853364-889c-4c51-a9e9-9ce9efbd1590)

---

### HU-019: Módulo de Configuración de Perfil y Preferencias

> *Como Usuario, quiero tener un módulo de configuración para actualizar mis datos personales y personalizar qué tipo de alertas quiero recibir.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-019-01 | Visualización de perfil | Sección de Configuración muestra datos del usuario activo | Usuario autenticado accede a Configuración | Se produce la visualización del Nombre, Correo y Rol cuando el usuario accede a la sección de Configuración | La sección muestra correctamente el Nombre, Correo y Rol del usuario que tiene la sesión activa | Aprobado |
| CP-019-02 | Personalización de alertas — desactivar | Desactivar un tipo de alerta oculta elementos relacionados | Usuario desactiva alerta de "Vencimientos próximos" | Se produce el ocultamiento inmediato de los elementos de interfaz relacionados cuando se desactiva la alerta | Al desactivar la alerta, los elementos visuales relacionados desaparecen de la interfaz de forma inmediata | Aprobado |
| CP-019-03 | Personalización de alertas — activar | Reactivar un tipo de alerta muestra elementos relacionados | Usuario activa nuevamente alerta de "Vencimientos próximos" | Se produce la visualización de los elementos de interfaz relacionados cuando se reactiva la alerta | Al reactivar la alerta, los elementos visuales relacionados vuelven a mostrarse en la interfaz | Aprobado |
| CP-019-04 | Aplicación de cambios | Guardar cambios persiste la configuración | Usuario modifica preferencias y presiona "Guardar cambios" | Se produce el guardado y actualización de la configuración cuando se presiona el botón Guardar cambios | El sistema guarda los cambios y muestra confirmación de actualización exitosa | Aprobado |
| CP-019-05 | Aplicación de cambios | Configuración persistente tras cerrar y reabrir sesión | Usuario guarda cambios, cierra sesión y vuelve a ingresar | Se produce la persistencia de las preferencias configuradas cuando el usuario vuelve a iniciar sesión | Al volver a iniciar sesión las preferencias configuradas anteriormente se mantienen sin cambios | Aprobado |

![Evidencia HU-019](https://github.com/user-attachments/assets/19890415-5577-4a5d-b15f-8c7b56ee71d6)

---

## EPIC: Gestión Contable Family Office

### HU-001: Subir Balance de las Empresas Clientes

> *Como contador del Family Office, quiero subir el balance general de cada empresa cliente, para centralizar su información contable.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-001-01 | Selección de entidad | Listado desplegable para seleccionar empresa disponible | Usuario autenticado accede al módulo de subida de balance | Se produce la visualización del desplegable con empresas cliente cuando se accede al módulo de subida | El módulo muestra un desplegable con todas las empresas cliente disponibles para seleccionar | Aprobado |
| CP-001-02 | Validación de selección | Intentar subir archivo sin empresa seleccionada | Ninguna empresa seleccionada, archivo .pdf adjunto | Se produce el mensaje "Se debe seleccionar una empresa antes" cuando se intenta subir sin empresa seleccionada | Pendiente de ejecución | Pendiente |
| CP-001-03 | Restricción de formato | Subir archivo con formato no permitido (.docx) | Empresa seleccionada, archivo .docx adjunto | Se produce el rechazo del archivo con mensaje de error cuando el formato no es .pdf ni .xlsx | El sistema rechaza el archivo y muestra mensaje indicando que solo se aceptan formatos .pdf y .xlsx | Aprobado |
| CP-001-04 | Restricción de formato | Subir archivo con formato permitido (.pdf) | Empresa seleccionada, archivo .pdf válido adjunto | Se produce la aceptación del archivo e inicio del proceso de carga cuando el formato es .pdf | El sistema acepta el archivo .pdf y da inicio al proceso de carga correctamente | Aprobado |
| CP-001-05 | Feedback de carga | Barra de progreso visible durante la carga | Empresa seleccionada, archivo .pdf en proceso de subida | Se produce el indicador "Carga exitosa" al finalizar el proceso de subida | Al finalizar aparece el indicador "Carga exitosa". Nota: barra de progreso no implementada | Aprobado |
| CP-001-06 | Manejo de errores | Subir archivo corrupto o demasiado pesado | Archivo .pdf dañado o que excede el límite de 15MB | Se produce el bloqueo de la subida con mensaje de error descriptivo cuando el archivo está dañado o supera el límite | El sistema detecta el problema y bloquea la subida. Nota: mensaje de error descriptivo pendiente de implementar | Aprobado |

---

### HU-004: Organización de Información Contable por Empresa

> *Como Contador del Family Office, quiero que toda la información contable esté organizada por empresa cliente, para evitar mezclar datos entre diferentes compañías.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-004-01 | Contexto de trabajo inicial | Selección obligatoria de empresa al iniciar sesión | Usuario autenticado intenta acceder a módulos sin empresa seleccionada | Se produce el bloqueo de acceso a módulos y la presentación del selector de empresa cuando no hay empresa seleccionada | El sistema impide el acceso a los módulos operativos y presenta el selector de empresa obligatorio | Aprobado |
| CP-004-02 | Identificador visual | Nombre de empresa permanece visible en encabezado | Empresa "ABC S.A." seleccionada, navegación entre módulos | Se produce la visualización persistente del nombre de empresa en el encabezado cuando se navega entre módulos | Al navegar entre módulos el nombre de la empresa seleccionada permanece visible en el encabezado de la interfaz | Aprobado |
| CP-004-03 | Selector de cliente rápido | Cambiar empresa sin cerrar sesión | Empresa activa, usuario abre desplegable y selecciona otra empresa | Se produce el cambio de empresa y actualización de datos sin cerrar sesión cuando se selecciona otra empresa | Al seleccionar otra empresa desde el desplegable la sesión se mantiene activa y los datos se actualizan automáticamente | Aprobado |
| CP-004-04 | Personalización de documentos | PDF generado incluye nombre y logo de empresa | Empresa con logo seleccionada, usuario genera reporte | Se produce la inclusión del nombre y logo de la empresa en el encabezado cuando se genera el PDF | El PDF generado contiene en su encabezado el nombre y logo correspondiente a la empresa cliente seleccionada | Aprobado |

---

### HU-005: Historial de Balances por Empresa Cliente

> *Como Contador del Family Office, quiero tener una lista de todos los balances que he subido anteriormente para cada empresa, para poder ver las fechas y descargar los archivos si necesito revisar algo del pasado.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-005-01 | Orden cronológico | Balances ordenados de más reciente a más antiguo | Empresa con múltiples balances cargados en diferentes fechas | Se produce la visualización en orden descendente por fecha cuando se accede al historial de balances | La lista muestra los balances en orden descendente por fecha, con el más reciente en la parte superior | Aprobado |
| CP-005-02 | Sistema de filtros — por año | Filtrar balances por año específico | Filtro: año 2024 | Se produce la visualización exclusiva de balances del año 2024 cuando se aplica el filtro por ese año | Pendiente de ejecución | Pendiente |
| CP-005-03 | Sistema de filtros — por mes | Filtrar balances por mes | Filtro: mes Marzo | Se produce la visualización exclusiva de balances de Marzo cuando se aplica el filtro por ese mes | Pendiente de ejecución | Pendiente |
| CP-005-04 | Sistema de filtros — búsqueda | Buscar balance por palabra clave | Texto de búsqueda: "balance_general_2024" | Se produce la visualización del balance coincidente cuando se ingresa el término de búsqueda | Pendiente de ejecución | Pendiente |
| CP-005-05 | Gestión de errores y borrado | Eliminar balance solicita confirmación previa | Usuario selecciona eliminar un balance del historial | Se produce la solicitud de confirmación cuando el usuario intenta eliminar un balance del historial | El sistema muestra un modal de confirmación antes de proceder con la eliminación | Aprobado |
| CP-005-06 | Gestión de errores y borrado | Cancelar eliminación conserva el balance | Usuario selecciona eliminar y cancela en confirmación | Se produce la conservación del balance en el historial cuando el usuario cancela la acción de eliminación | Al cancelar la acción de eliminación el balance permanece en el historial sin ninguna modificación | Aprobado |

![Evidencia HU-005 — Frontend](https://github.com/user-attachments/assets/9be9abe9-b92a-4ef4-9e6d-1c06304d5c73)

![Evidencia HU-005 — Backend](https://github.com/user-attachments/assets/dabf7a31-7b7e-4b0a-9ec5-b62416a95e6e)

---

### HU-010: Gestión de Vencimientos

> *Como Contador, quiero ver una lista de todas mis obligaciones pendientes, con colores que me avisen cuáles son urgentes, y poder cambiarlas, borrarlas o confirmarlas, para evitar sanciones por vencimiento.*

| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-010-01 | Semaforización — rojo | Obligación vencida se marca en rojo | Obligación con fecha de vencimiento pasada | Se produce la asignación automática del color rojo cuando la fecha de vencimiento de la obligación ya pasó | El sistema asigna automáticamente el color rojo a la obligación cuya fecha de vencimiento ya pasó | Aprobado |
| CP-010-02 | Semaforización — amarillo | Obligación con vencimiento en 5-7 días se marca en amarillo | Obligación con vencimiento en 6 días | Se produce la asignación automática del color amarillo cuando el vencimiento está entre 5 y 7 días | El sistema asigna automáticamente el color amarillo a la obligación con vencimiento dentro del rango de 5 a 7 días | Aprobado |
| CP-010-03 | Semaforización — gris/azul | Obligación a tiempo se marca en gris/azul | Obligación con vencimiento en 30 días | Se produce la asignación automática del color gris/azul cuando el vencimiento es lejano | El sistema asigna automáticamente el color gris/azul a la obligación con vencimiento lejano | Aprobado |
| CP-010-04 | Agrupación por empresa | Registros agrupados por empresa cliente | Múltiples obligaciones de distintas empresas | Se produce la agrupación visual por empresa cliente cuando existen obligaciones de distintas compañías | Las obligaciones se presentan agrupadas visualmente por empresa, diferenciando claramente cada cliente | Aprobado |
| CP-010-05 | Validación de creación | Nueva obligación asignada estado Pendiente por defecto | Creación de nueva obligación sin definir estado | Se produce la asignación automática del estado Pendiente cuando se crea una obligación sin definir estado | Al crear una nueva obligación sin definir estado, el sistema asigna automáticamente el estado "Pendiente" | Aprobado |
| CP-010-06 | Validación de creación | Guardado bloqueado con campos obligatorios vacíos | Formulario con campos obligatorios sin completar | Se produce el bloqueo del guardado y señalización de campos faltantes cuando hay campos obligatorios vacíos | El sistema impide guardar la obligación y resalta visualmente los campos obligatorios que están vacíos | Aprobado |
| CP-010-07 | Flujo de cumplimiento | Confirmar obligación cambia estado a Cumplido | Obligación pendiente, usuario presiona Confirmar | Se produce el cambio a estado Cumplido, color gris y desplazamiento al final de la lista cuando se confirma la obligación | La obligación cambia a estado "Cumplido", su color pasa a gris y se desplaza al final de la lista | Aprobado |

---

## Resumen de Ejecución

> Resumen de cómo se hizo el diseño de casos de prueba, cuáles casos se diseñaron por cada historia de usuario, y cuántos errores se reportaron por todos los casos de prueba ejecutados.

| Historia de Usuario | CPs Diseñados | Aprobados | Fallidos | Pendientes | Errores Reportados |
|--------------------|:------------:|:---------:|:--------:|:----------:|:-----------------:|
| HU-AUTH: Login y Control de Acceso | 5 | 5 | 0 | 0 | 0 |
| HU-014: Barra Lateral de Navegación | 4 | 3 | 0 | 1 | 0 |
| HU-015: Paleta de Colores Consistente | 2 | 2 | 0 | 0 | 0 |
| HU-017: Dashboard de Resumen Operativo | 5 | 5 | 0 | 0 | 0 |
| HU-019: Configuración de Perfil | 5 | 5 | 0 | 0 | 0 |
| HU-001: Subir Balance de Empresas | 6 | 5 | 0 | 1 | 0 |
| HU-004: Organización por Empresa | 4 | 4 | 0 | 0 | 0 |
| HU-005: Historial de Balances | 6 | 3 | 0 | 3 | 0 |
| HU-010: Gestión de Vencimientos | 7 | 7 | 0 | 0 | 1 posible mejora |
| **TOTAL** | **44** | **39** | **0** | **5** | **0** |

---

## Conexión HU — CP — Errores

> Se evidencia conexión lógica entre historia de usuario, caso de prueba y reporte de error. Los casos de prueba están asociados a los requisitos y no prueban cualquier cosa solo por probar.

| Historia de Usuario | Caso de Prueba | Criterio de Aceptación vinculado | Estado | Reporte de Error |
|--------------------|---------------|----------------------------------|--------|-----------------|
| HU-AUTH: Login y Control de Acceso | CP-AUTH-01 | Validación de credenciales | Aprobado | — |
| HU-AUTH: Login y Control de Acceso | CP-AUTH-02 | Validación de credenciales | Aprobado | — |
| HU-AUTH: Login y Control de Acceso | CP-AUTH-03 | Control de errores | Aprobado | — |
| HU-AUTH: Login y Control de Acceso | CP-AUTH-04 | Control de errores | Aprobado | — |
| HU-AUTH: Login y Control de Acceso | CP-AUTH-05 | Cierre de sesión seguro | Aprobado | — |
| HU-014: Barra Lateral de Navegación | CP-014-01 | Ubicación y estado inicial | Aprobado | — |
| HU-014: Barra Lateral de Navegación | CP-014-02 | Control de visualización | Aprobado | — |
| HU-014: Barra Lateral de Navegación | CP-014-03 | Control de visualización | Aprobado | — |
| HU-014: Barra Lateral de Navegación | CP-014-04 | Indicador de sección activa | Pendiente | Pendiente de reporte |
| HU-015: Paleta de Colores Consistente | CP-015-01 | Uniformidad en acciones | Aprobado | — |
| HU-015: Paleta de Colores Consistente | CP-015-02 | Legibilidad y contraste | Aprobado | — |
| HU-017: Dashboard de Resumen Operativo | CP-017-01 | Métricas clave — Vencimientos próximos | Aprobado | — |
| HU-017: Dashboard de Resumen Operativo | CP-017-02 | Métricas clave — Pagos pendientes | Aprobado | — |
| HU-017: Dashboard de Resumen Operativo | CP-017-03 | Métricas clave — Alertas vencidas | Aprobado | — |
| HU-017: Dashboard de Resumen Operativo | CP-017-04 | Navegación contextual — Obligación | Aprobado | — |
| HU-017: Dashboard de Resumen Operativo | CP-017-05 | Navegación contextual — Pago | Aprobado | — |
| HU-019: Configuración de Perfil | CP-019-01 | Visualización de perfil | Aprobado | — |
| HU-019: Configuración de Perfil | CP-019-02 | Personalización de alertas — desactivar | Aprobado | — |
| HU-019: Configuración de Perfil | CP-019-03 | Personalización de alertas — activar | Aprobado | — |
| HU-019: Configuración de Perfil | CP-019-04 | Aplicación de cambios | Aprobado | — |
| HU-019: Configuración de Perfil | CP-019-05 | Aplicación de cambios | Aprobado | — |
| HU-001: Subir Balance de Empresas | CP-001-01 | Selección de entidad | Aprobado | — |
| HU-001: Subir Balance de Empresas | CP-001-02 | Validación de selección | Pendiente | Pendiente de reporte |
| HU-001: Subir Balance de Empresas | CP-001-03 | Restricción de formato | Aprobado | — |
| HU-001: Subir Balance de Empresas | CP-001-04 | Restricción de formato | Aprobado | — |
| HU-001: Subir Balance de Empresas | CP-001-05 | Feedback de carga | Aprobado | — |
| HU-001: Subir Balance de Empresas | CP-001-06 | Manejo de errores | Aprobado | — |
| HU-004: Organización por Empresa | CP-004-01 | Contexto de trabajo inicial | Aprobado | — |
| HU-004: Organización por Empresa | CP-004-02 | Identificador visual | Aprobado | — |
| HU-004: Organización por Empresa | CP-004-03 | Selector de cliente rápido | Aprobado | — |
| HU-004: Organización por Empresa | CP-004-04 | Personalización de documentos | Aprobado | — |
| HU-005: Historial de Balances | CP-005-01 | Orden cronológico | Aprobado | — |
| HU-005: Historial de Balances | CP-005-02 | Sistema de filtros — por año | Pendiente | Pendiente de reporte |
| HU-005: Historial de Balances | CP-005-03 | Sistema de filtros — por mes | Pendiente | Pendiente de reporte |
| HU-005: Historial de Balances | CP-005-04 | Sistema de filtros — búsqueda | Pendiente | Pendiente de reporte |
| HU-005: Historial de Balances | CP-005-05 | Gestión de errores y borrado | Aprobado | — |
| HU-005: Historial de Balances | CP-005-06 | Gestión de errores y borrado | Aprobado | — |
| HU-010: Gestión de Vencimientos | CP-010-01 | Semaforización — rojo | Aprobado | — |
| HU-010: Gestión de Vencimientos | CP-010-02 | Semaforización — amarillo | Aprobado | — |
| HU-010: Gestión de Vencimientos | CP-010-03 | Semaforización — gris/azul | Aprobado | — |
| HU-010: Gestión de Vencimientos | CP-010-04 | Agrupación por empresa | Aprobado | — |
| HU-010: Gestión de Vencimientos | CP-010-05 | Validación de creación | Aprobado | — |
| HU-010: Gestión de Vencimientos | CP-010-06 | Validación de creación | Aprobado | — |
| HU-010: Gestión de Vencimientos | CP-010-07 | Flujo de cumplimiento | Aprobado | — |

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
