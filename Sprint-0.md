# Definición del Producto

---

## 1. Generalidades del Proyecto

### 1.1 Descripción del Problema y su Solución Software
El buffet cuenta con distintas áreas encargadas de la gestión administrativa, contable y financiera de sus clientes, entre ellas el Family Office y el área interna de Cole&Co. Actualmente, gran parte de estos procesos se realizan de manera manual mediante hojas de cálculo, correos electrónicos y documentos dispersos, lo que dificulta la trazabilidad, el control de vencimientos y la reutilización eficiente de la información financiera.

La falta de una plataforma centralizada genera reprocesos frecuentes, dependencia del trabajo manual y un alto riesgo de errores u omisiones, especialmente en el seguimiento de obligaciones, la consolidación de información financiera y la elaboración de informes para la toma de decisiones.

Como solución, se propone el desarrollo de una plataforma web que centralice y automatice los procesos administrativos y financieros, permitiendo la gestión organizada de tareas, obligaciones y datos financieros por empresa. El sistema facilitará la carga y procesamiento de información contable, la generación de alertas y recordatorios, y el análisis de datos mediante reportes y visualizaciones, apoyando la eficiencia operativa y la toma de decisiones tanto en el Family Office como en el área financiera de Cole&Co.


### 1.2 Personas y Roles del Proyecto

| Nombre                         | Correo institucional        |  Rol dentro del proyecto                     |
|--------------------------------|-----------------------------|---------------------------------------------|
| Santiago Ramírez Ramírez       | sramirez3@eafit.edu.co    | Pendiente      |
| Samuel Herrera Hoyos           | sherrerah3@eafit.edu.co    |  Pendiente                       |
| Mateo Villada Higuita          | mvilladah@eafit.edu.co    |     Pendiente                     |
| Juan Carlos Fernández Vanoy    | jcfernandv@eafit.edu.co    |  Pendiente                  |


### 1.3 Público Objetivo y Contexto
- Contadores  
- Personal administrativo  
- Administradores del sistema

### Características del público objetivo

- Profesionales del área administrativa, contable y financiera.
- Uso frecuente de hojas de cálculo y documentos financieros.
- Requieren acceso rápido y organizado a la información.
- Necesitan seguimiento de tareas, recordatorios y control de vencimientos.
- Buscan optimizar el tiempo y reducir errores operativos.- Sistemas de software y hardware con los que interactuará el sistema

### Sistemas de software y hardware involucrados

**Software:**
- Base de datos centralizada
- Archivos Excel para carga de información financiera

**Hardware:**
- Computadores de escritorio o portátiles
- Dispositivos móviles 
- Servidor en la nube o infraestructura local

Elaborar un diagrama de contexto(Viernes).

### 1.4 Descripción del Proceso de Interacción
El sistema permite la interacción de los usuarios de acuerdo con su rol operativo, separando claramente los procesos del Family Office y del Flujo de Caja. Para efectos de visualización y claridad, el proceso de interacción se describe únicamente para los dos perfiles de contadores, dado que el rol administrador cuenta con acceso completo a todos los módulos del sistema.

El flujo de interacción inicia con la autenticación del usuario y continúa a través del Dashboard, desde donde el contador accede únicamente a los módulos relacionados con su área de responsabilidad.

<img width="1500" height="550" alt="diagrama-flujo" src="https://github.com/user-attachments/assets/5d5f8a92-5207-4df6-9a6a-668795228bf3" />


### 1.5 Glosario de Términos
| Término | Definición |
|-----------|-----------|
| Family Office | Área encargada de la gestión administrativa, contable y financiera de los clientes |
| Caso | Conjunto de actividades o gestiones asociadas a un cliente |
| Obligación recurrente | Pago o trámite que se repite periódicamente |
| Vencimiento | Fecha límite para cumplir una obligación |
| Estado financiero | Documento contable que refleja la situación económica de una entidad |
| Papel de trabajo | Documento auxiliar utilizado para análisis o preparación de declaraciones |
| Tesorería | Gestión de pagos, cobros y flujo de efectivo |
| Trazabilidad | Capacidad de rastrear el historial de una actividad o proceso |

---

## 2. Determinación de Necesidades

### 2.1 Requisitos Funcionales

### 1. Gestión de Usuarios y Accesos
* **RF-01: Autenticación de Usuarios:** El sistema debe permitir el ingreso seguro mediante credenciales (usuario y contraseña) diferenciando los roles de Administrador, Contador y Personal Administrativo.
* **RF-02: Control de Permisos por Rol:** El sistema debe restringir el acceso a módulos específicos según el perfil del usuario (ej. solo administradores o contadores pueden cargar información financiera).
* **RF-03: Registro de Actividad (Log):** El sistema debe registrar automáticamente qué usuario realizó cada acción (carga de archivo, creación de alerta, modificación de datos) con fecha y hora exacta para garantizar la trazabilidad.

### 2. Administración de Empresas y Archivos
* **RF-04: Gestión de Perfiles de Empresa:** El sistema debe permitir la creación, edición y visualización de empresas de forma independiente, asegurando que la información de una empresa no se mezcle con otra.
* **RF-05: Carga y Almacenamiento de Documentos:** El sistema debe permitir a los usuarios subir archivos (Excel, PDF, documentos) vinculándolos directamente a una empresa específica.
* **RF-06: Repositorio Centralizado por Empresa:** El sistema debe listar y organizar cronológicamente todos los archivos cargados para permitir su consulta y descarga por los usuarios autorizados.
* **RF-07: Categorización de Documentos:** El sistema debe permitir etiquetar los archivos cargados por categorías (ej: Impuestos, Nómina, Bancos, Legal) para organizar el repositorio de cada empresa.

### 3. Módulo de Obligaciones y Alertas
* **RF-08: Configuración Personalizada de Vencimientos:** El sistema debe permitir al usuario crear recordatorios de obligaciones asignando fechas y plazos específicos según la necesidad de cada empresa.
* **RF-09: Sistema de Notificaciones:** El sistema debe generar alertas visuales dentro de la plataforma o correos electrónicos automáticos basados en los plazos configurados por el usuario.
* **RF-10: Indicadores de Urgencia:** El sistema debe resaltar visualmente (mediante colores como rojo, amarillo o verde) el nivel de urgencia de las obligaciones según la proximidad de la fecha límite.

### 4. Análisis y Reportes
* **RF-11: Generación de Reportes en PDF:** El sistema debe permitir la exportación de informes sobre el estado de las tareas y obligaciones cargadas exclusivamente en **formato PDF**.
* **RF-12: Seguimiento de Estatus:** El sistema debe permitir marcar las obligaciones o tareas como "Pendiente", "En Proceso" o "Finalizada" para conocer el avance real de cada gestión.
* **RF-13: Tablero de Control (Dashboard):** El sistema debe ofrecer un panel principal donde se muestre de forma gráfica el resumen de la información cargada y los hitos financieros próximos.


### 2.2 Análisis de la Competencia
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-024dcd57-7fff-2792-5615-c33e13160461"><div dir="ltr" style="margin-left:0pt;" align="left">
Criterios | Holded | QuickBooks | Agicap
-- | -- | -- | --
Funcionalidad | Plataforma de gestión empresarial con facturación, contabilidad automatizada y conciliación bancaria. | Contabilidad en la nube con facturación, gastos, informes y visibilidad de flujo de caja. | Software especializado de gestión y previsión de tesorería y flujo de caja en tiempo real.
UX | Interfaz intuitiva y fácil de usar para pymes y autónomos. | Interfaz funcional con acceso en la nube y uso colaborativo para pymes. | Interfaz clara centrada en datos de tesorería con panel conectado a bancos.
Tecnologías | SaaS en la nube con integraciones a bancos y terceros (ERP en la nube). | SaaS en la nube con almacenamiento y acceso remoto a datos contables. | SaaS en la nube con sincronización bancaria y análisis financiero.
Modelo de Negocio | Suscripción de software en la nube. | Suscripción de contabilidad en la nube (planes escalables por tamaño de empresa). | SaaS de gestión de tesorería con licencias pagadas generalmente por empresa/usuario.
Seguridad | Datos en la nube con medidas estándar de cifrado y protección (propias de SaaS). | Contabilidad en la nube con seguridad de nivel bancario y acceso protegido. | Plataforma segura en la nube para datos financieros y acceso multiusuario.
Rendimiento | Rendimiento estable para pymes con paneles, automatización e informes en tiempo real. | Rendimiento fiable con capacidad de procesamiento de informes y tareas contables en la nube. | Alto rendimiento en procesamiento de flujo de caja y previsiones financieras.

</div><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">(Informacion tomada de </span><a href="https://www.holded.com/es/blog/software-cash-flow?utm_source=chatgpt.com" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">holded.com</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">, </span><a href="https://quickbooks.intuit.com/global/es/features/?utm_source=chatgpt.com" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">quickbooks.intuit.com</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> y </span><a href="https://agicap.com/es/articulo/software-gestion-tesoreria/?utm_source=chatgpt.com" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">agicap.com</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">)</span></b><!--EndFragment-->
</body>
</html>Criterios
Holded
QuickBooks
Agicap
Funcionalidad
Plataforma de gestión empresarial con facturación, contabilidad automatizada y conciliación bancaria. 
Contabilidad en la nube con facturación, gastos, informes y visibilidad de flujo de caja. 
Software especializado de gestión y previsión de tesorería y flujo de caja en tiempo real. 
UX
Interfaz intuitiva y fácil de usar para pymes y autónomos. 
Interfaz funcional con acceso en la nube y uso colaborativo para pymes. 
Interfaz clara centrada en datos de tesorería con panel conectado a bancos. 
Tecnologías
SaaS en la nube con integraciones a bancos y terceros (ERP en la nube). 
SaaS en la nube con almacenamiento y acceso remoto a datos contables. 
SaaS en la nube con sincronización bancaria y análisis financiero. 
Modelo de Negocio
Suscripción de software en la nube. 
Suscripción de contabilidad en la nube (planes escalables por tamaño de empresa). 
SaaS de gestión de tesorería con licencias pagadas generalmente por empresa/usuario. 
Seguridad
Datos en la nube con medidas estándar de cifrado y protección (propias de SaaS). 
Contabilidad en la nube con seguridad de nivel bancario y acceso protegido. 
Plataforma segura en la nube para datos financieros y acceso multiusuario. 
Rendimiento
Rendimiento estable para pymes con paneles, automatización e informes en tiempo real. 
Rendimiento fiable con capacidad de procesamiento de informes y tareas contables en la nube. 
Alto rendimiento en procesamiento de flujo de caja y previsiones financieras. 

(Informacion tomada de [holded.com](https://www.holded.com/es/blog/software-cash-flow?utm_source=chatgpt.com), [quickbooks.intuit.com](https://quickbooks.intuit.com/global/es/features/?utm_source=chatgpt.com) y [agicap.com](https://agicap.com/es/articulo/software-gestion-tesoreria/?utm_source=chatgpt.com))
---

Nuestra solución se diferenciará porque está pensada **a partir de las necesidades reales y puntuales de la empresa**, no como un software genérico para todo tipo de negocios. A diferencia de plataformas como Holded, QuickBooks o Agicap, que ofrecen muchas funcionalidades avanzadas pero a costa de una mayor complejidad y **costos mensuales elevados**, la propuesta se enfocará en **resolver problemas concretos del día a día**, como la **generación automática de reportes del Family Office**, el control claro de vencimientos y pagos, y la gestión del flujo de caja. Esto permitirá que los usuarios trabajen de forma más eficiente con una herramienta más simple, directa y accesible en precio, alineada con la operación real de la empresa y no con un modelo “todo en uno” sobredimensionado. 

## 3. User Story Mapping y Backlog del Producto

### 3.1 Story Mapping
[User story mapping](https://miro.com/app/board/uXjVGDe1HAc=/?share_link_id=831456044089)

### 3.2 Backlog del Producto
Diligenciamiento del **Backlog del Producto** en la plataforma de gestión de proyectos.

Condiciones:
- Mínimo **20 historias de usuario**
- Agrupadas en al menos **3 épicas**
- Incluir enlace al backlog en la Wiki del proyecto

### 3.3 Sprint 1 Planning
Detalle de las historias de usuario asignadas para el **Sprint 1**.

Cada historia debe incluir:
- Lista de tareas
- Criterios de aceptación
- Estimación de esfuerzo
- Responsable

---

## 4. Diseño de la Arquitectura

### 4.1 Alcance

El presente proyecto tiene como objetivo el desarrollo de una plataforma web de gestión administrativa, contable y financiera, orientada a las áreas de Family Office y gestión financiera interna (Cole&Co) de un buffet de abogados, con el fin de centralizar y optimizar procesos operativos que actualmente se realizan de forma manual mediante hojas de cálculo y documentos dispersos.

El alcance del sistema, en su primera versión (MVP), se enfoca en la centralización, organización y análisis de información financiera, así como en la automatización de procesos clave relacionados con el seguimiento financiero, la cartera y la generación de reportes, permitiendo reducir reprocesos, mejorar la trazabilidad de la información y disminuir el riesgo de errores u omisiones.

La plataforma permitirá:

* Gestionar información financiera organizada por empresa, manteniendo separación lógica entre clientes y módulos.
* Cargar documentos financieros por empresa (por ejemplo, balances generales en formatos como PDF o Excel).
* Procesar, limpiar y normalizar la información financiera contenida en los documentos cargados para su reutilización interna.
* Generar informes descriptivos y analíticos apoyados en servicios de inteligencia artificial, a partir de la información financiera cargada, sin almacenar los informes generados, permitiendo su regeneración bajo demanda.
* Consolidar información financiera histórica para facilitar análisis comparativos y validaciones internas.
* Gestionar información relacionada con flujo de caja, incluyendo ingresos, egresos y cartera, permitiendo el cálculo de saldos mensuales y acumulados.
* Visualizar la información financiera mediante tableros y gráficos, con reportes diferenciados según el rol del usuario.
* Enviar notificaciones y alertas por correo electrónico asociadas a eventos relevantes del sistema, dirigidas a los responsables internos según su rol.

El sistema contará con diferentes roles de usuario, permitiendo que los usuarios autorizados registren, consulten y visualicen la información de acuerdo con sus responsabilidades operativas y el módulo al que pertenezcan, garantizando el aislamiento de la información entre módulos y empresas.

El desarrollo del sistema se realizará bajo una arquitectura basada en microservicios, iniciando con una implementación funcional que permita su evolución futura, escalabilidad y adaptación a nuevas necesidades del negocio, así como la incorporación de funcionalidades adicionales en etapas posteriores.

### 4.2 Dimensiones del Sistema y Requisitos No Funcionales
#### 4.2.1 Dimensiones del Sistema

El sistema está diseñado como una plataforma web modular, orientada a la gestión financiera y contable, con separación lógica por módulos funcionales, roles y empresas, permitiendo su evolución futura hacia un modelo SaaS.

**Usuarios**
* Administrador general
  - Acceso completo a todos los módulos.
  - Visualización de información consolidada.
* Contador Family Office
  - Acceso exclusivo al módulo Family Office.
  - Consulta de información financiera, balances, reportes y dashboards.
* Contador Cole&Co
  - Acceso exclusivo al módulo de flujo de caja y cartera.

**Escalabilidad de usuarios:**

* Uso inicial por:
  - 1 o 2 administradores generales.
  - Entre 4 y 6 usuarios operativos (contadores y responsables de módulos).
* Posibilidad de crecimiento moderado en número de usuarios y empresas gestionadas sin requerir rediseños estructurales.

**Carga del Sistema**
* Carga y almacenamiento de:
  - Balances generales (PDF y Excel).
  - Información financiera normalizada.
* Procesamiento asistido por IA para:
  - Limpieza y estructuración de datos financieros.
  - Generación de informes analíticos bajo demanda.
* Consultas frecuentes de:
  - Dashboards financieros.
  - Flujos de caja mensuales y diarios.
  - Cartera y saldos.

**Separación de la Información**
* La información se organiza por empresa, no por usuario.
* Un mismo usuario puede estar asociado a múltiples empresas sin duplicar información crítica.
* Cada empresa actúa como una unidad lógica aislada dentro del sistema.
* Los módulos de Family Office y Cole&Co mantienen independencia funcional y de datos, aunque puedan compartir conceptos financieros comunes.

**Tiempos de Respuesta Esperados**
* Operaciones CRUD básicas: < 2 segundos
* Consultas de dashboards y reportes: < 5 segundos
* Procesos con IA (análisis y generación de informes): Procesamiento asíncrono con notificación al usuario.
* Envío de alertas y correos: Ejecución mediante jobs programados.

#### 4.2.2 Requisitos No Funcionales
**Usabilidad**
* Interfaz clara, profesional y orientada a usuarios no técnicos.
* Navegación basada en módulos:
  - Family Office
  - Cole&Co (flujo de caja y cartera)
* Dashboards con:
  - Máximo 3 visualizaciones clave por rol contador.
  - 1–2 visualizaciones adicionales para el administrador.
* No se requiere capacitación técnica para su uso básico.

**Seguridad**
* Autenticación basada en credenciales de usuario.
* Autorización por roles y módulos.
* Aislamiento de datos por empresa.
* Protección de archivos financieros cargados.
* Registro de acciones relevantes para trazabilidad (auditoría básica).

**Disponibilidad**
* Disponibilidad garantizada durante horario laboral.
* Arquitectura preparada para despliegue en infraestructura en la nube.
* Soporte para procesos asíncronos sin afectar la experiencia del usuario.

**Rendimiento**
* Manejo eficiente de consultas concurrentes.
* Separación de servicios críticos (IA, reportes, notificaciones).
* No bloqueo del sistema durante procesos de análisis pesado.

**Escalabilidad**
* Arquitectura basada en microservicios, permitiendo:
  - Escalar módulos de forma independiente.
  - Incorporar nuevos clientes y empresas sin impacto global.
* Preparado para:
  - Nuevos módulos.
  - Nuevas integraciones futuras.
  - Evolución a un producto SaaS.

**Mantenibilidad**
* Separación clara de responsabilidades:
  - Gestión de empresas
  - Family Office
  - Flujo de caja y cartera
  - IA y análisis
  - Notificaciones y correos
* Código desacoplado y orientado a microservicios.
* Posibilidad de modificar o reemplazar el componente de IA sin afectar el núcleo del sistema.

**Integración y Procesamiento Inteligent**e
* El sistema permitirá:
  - Cargar balances generales externos.
  - Normalizar y estructurar la información financiera.
  - Generar informes asistidos por IA sin almacenar el informe final, solo los datos base.
* Comparación futura entre:
  - Información financiera anual consolidada.
  - Documentos oficiales (ej. informes tributarios).
 
### 4.3 Modelado del Dominio
#### 4.3.1 Dominio del Negocio (Conceptual)

El dominio del sistema corresponde a la gestión financiera y contable operativa de un buffet de abogados, con énfasis en los procesos desarrollados por el área de Family Office y la gestión financiera interna (Cole&Co).
El sistema se estructura alrededor de los siguientes conceptos clave:

**Usuario**
Representa a las personas que interactúan con la plataforma.
* Se clasifican por rol, lo que determina el acceso a los distintos módulos del sistema.
* Un usuario puede estar asociado a una o varias empresas, dependiendo de su responsabilidad operativa.

**Rol**
Define los permisos y alcances dentro del sistema.
* Administrador general
* Contador Family Office
* Administrador / Contador Cole&Co
El rol controla:
**Acceso a módulos.**
**Visualización de información financiera.**
**Acceso a reportes y dashboards.**

**Empresa**
Representa cada entidad jurídica gestionada por el buffet.
* Es la unidad central de organización de la información.
* Toda la información financiera, documental y analítica se encuentra asociada a una empresa.
* Una empresa puede tener múltiples documentos financieros y registros históricos.

**Módulo**
Corresponde a una división funcional del sistema.
* Family Office
* Gestión financiera interna (Cole&Co)
Cada módulo:
* Maneja su propia lógica de negocio.
* Define qué información es accesible según el rol del usuario.
* Puede evolucionar de forma independiente.

**Documento Financiero**
Representa los archivos cargados al sistema con información contable.
* Ejemplos: balances generales, estados financieros.
* Puede estar en formatos como PDF o Excel.
* Se asocia a una empresa y a un periodo específico.

**Información Financiera Normalizada**
Corresponde a los datos estructurados obtenidos a partir del procesamiento de los documentos financieros.
* Se utiliza para análisis, comparaciones y generación de reportes.
* Se almacena de forma persistente.
* Es independiente del formato original del documento.

**Informe Analítico**
Resultado de un proceso de análisis apoyado en servicios de inteligencia artificial.
* Se genera bajo demanda.
* No se almacena de forma persistente.
* Se basa en la información financiera normalizada.
* Su objetivo es apoyar la toma de decisiones internas.

**Flujo de Caja**
Representa la información financiera relacionada con la gestión interna del buffet.
Incluye:
* Ingresos
* Egresos
* Saldo inicial
* Saldo final
Se organiza por periodos (mensual y diario) y se asocia al módulo Cole&Co.

**Cartera**
Corresponde a los valores pendientes de cobro por parte del buffet.
* No se considera como ingreso efectivo hasta su recaudo.
* Se gestiona de forma independiente al flujo de caja.
* Se utiliza para análisis financiero y toma de decisiones.

**Dashboard y Reportes**
Conjunto de visualizaciones que presentan información financiera relevante.
* Gráficos y reportes diferenciados por rol.
* Máximo de visualizaciones definidas para contadores y administradores.
* Basados en información histórica y consolidada.

**Notificación**
Representa los eventos de comunicación generados por el sistema.
* Envío de correos electrónicos.
* Asociados a eventos relevantes del negocio.
* Dirigidos a usuarios internos según su rol.

**Relaciones Clave del Dominio (visión conceptual)**
* Un usuario tiene uno o varios roles.
* Un usuario puede estar asociado a múltiples empresas.
* Una empresa posee múltiples documentos financieros.
* Un documento financiero genera información financiera normalizada.
* La información financiera normalizada puede ser utilizada para:
  - Dashboards
  - Reportes
  - Informes analíticos con IA
* El flujo de caja y la cartera pertenecen al módulo Cole&Co.
* Las notificaciones se disparan por eventos del sistema.

[Diagrama Entidad Relación](https://miro.com/app/board/uXjVGDdvNKI=/?focusWidget=3458764644104707977)

### 4.4 Descripción de los Componentes
Arquitectura orientada a microservicios, implementada inicialmente bajo un enfoque modular desacoplado, permitiendo una evolución progresiva hacia microservicios completos, donde cada componente representa una unidad funcional independiente, con responsabilidades claras y comunicación mediante interfaces bien definidas (APIs).

Esta separación permite mejorar la mantenibilidad, escalabilidad y evolución futura del sistema.

**Componentes del Sistema**
1. Frontend Web (User Interface)
  * Función dentro del sistema:
    * Proveer la interfaz gráfica para la interacción de los usuarios.
    * Permitir el acceso a los distintos módulos según el rol del usuario.
    * Visualizar dashboards, reportes y resultados de análisis.
    * Gestionar carga de documentos financieros.
  * Tecnologías a utilizar:
    * React (SPA).
    * Consumo de APIs REST.
    * Librerías de visualización de datos (por ejemplo, Chart.js o Recharts).
    * Manejo de estado (Context API o Redux).

2. Servicio de Autenticación y Autorización
  * Función dentro del sistema:
    * Gestionar el inicio de sesión de los usuarios.
    * Validar credenciales.
    * Controlar el acceso a funcionalidades según el rol del usuario.
    * Garantizar el aislamiento de información por empresa.
  * Tecnologías a utilizar:
    * FastAPI como framework backend.
    * Autenticación basada en JWT.
    * Hash de contraseñas (bcrypt).
    * Validación de datos con Pydantic.

3. Servicio de Gestión de Empresas y Usuarios
  * Función dentro del sistema:
    * Administrar la información de empresas.
    * Gestionar la relación entre usuarios y empresas.
    * Controlar qué usuarios pueden acceder a qué empresas.
  * Tecnologías a utilizar:
    * FastAPI.
    * PostgreSQL como base de datos principal.
    * SQLAlchemy como ORM.
    * Alembic para migraciones de esquema.

4. Servicio Family Office
  *Función dentro del sistema:
    * Gestionar documentos financieros por empresa.
    * Permitir la carga de balances generales y estados financieros.
    * Coordinar el procesamiento y normalización de información financiera.
    * Exponer información estructurada para análisis y reportes.
  * Tecnologías a utilizar:
    * FastAPI.
    * Procesamiento de archivos PDF y Excel (por ejemplo, pandas, openpyxl).
    * PostgreSQL para información financiera normalizada.
    * Almacenamiento de archivos en sistema de archivos o almacenamiento tipo S3-compatible.
    * Procesos asíncronos para carga y preprocesamiento.

5. Servicio de Flujo de Caja y Cartera (Cole&Co)
  * Función dentro del sistema:
    * Registrar ingresos, egresos y saldos.
    * Gestionar cartera (cuentas por cobrar).
    * Calcular saldos iniciales y finales por periodo.
    * Proveer información para dashboards financieros internos.
  * Tecnologías a utilizar:
    * FastAPI.
    * PostgreSQL.
    * Lógica de negocio para cálculos financieros.
    * Consultas agregadas para dashboards.

6. Servicio de Análisis e Inteligencia Artificial
  * Función dentro del sistema:
    * Procesar información financiera normalizada.
    * Generar informes analíticos bajo demanda.
    * Realizar comparaciones entre información financiera histórica y documentos externos.
    * No almacenar los informes generados, solo los datos base.
  * Tecnologías a utilizar:
    * FastAPI.
    * Integración con APIs externas de IA.
    * Procesamiento asíncrono (Background Tasks o Celery).
    * MongoDB (opcional) para almacenar resultados intermedios o datos no estructurados.

7. Servicio de Notificaciones
  * Función dentro del sistema:
    * Gestionar el envío de notificaciones por correo electrónico.
    * Notificar eventos relevantes del sistema a usuarios internos.
    * Ejecutar envíos programados o bajo demanda.
  * Tecnologías a utilizar:
    * FastAPI.
    * Envío de correos mediante SMTP o proveedor externo.
    * Tareas programadas (jobs asíncronos).

8. Base de Datos
  * Función dentro del sistema:
    * Almacenar información de usuarios, empresas y roles.
    * Persistir información financiera normalizada.
    * Guardar datos de flujo de caja y cartera.
  * Tecnologías a utilizar:
    * PostgreSQL como base de datos relacional principal.
    * Separación lógica por módulos y servicios.
    * Soporte para consultas analíticas básicas.

9. Almacenamiento de Archivos
  * Función dentro del sistema:
    * Almacenar documentos financieros cargados por los usuarios.
    * Garantizar disponibilidad y seguridad de los archivos.
  * Tecnologías a utilizar:
    * Sistema de archivos gestionado o almacenamiento en la nube tipo S3-compatible.
    * Control de acceso y validación de archivos.
    * Integración directa con el Servicio Family Office.

### 4.5 Diagrama de Componentes del Sistema

[Diagrma de Componentes](https://miro.com/welcomeonboard/b0loVWlFa1JmOXJhV1VZRUl2M3ZZVTlYdVYrem5RcHNxbzFtc3kxSEVjaVdWZlVFSGhKcmpVZHBLaks4Vlp4N0J1SStBak8vS2Y0VUtIeE1UT0UzNXVhSGRQSW15a0dYTUdwSWM5RTFhUkdHS0RJRTJpUFB0YW1FbWlaK1BFcVFBd044SHFHaVlWYWk0d3NxeHNmeG9BPT0hdjE=?share_link_id=868670582662)

---

## 5. Diseño de Interfaces

### 5.1 Prototipo
[Prototipo](https://v0-cole-and-co.vercel.app/)

_(Como es un prototipo el login sirve con cualquier credencial pero debe tener @)_

### 5.2 Prueba de Prototipo


### Pruebas de Prototipo: Cole&CO - Plataforma de Control Operativo

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HU-01-CP1** | Acceso seguro al sistema. | 1. Ingresar credenciales en el Login.<br>2. Presionar 'Iniciar sesión'. | Validación de perfil y acceso al Dashboard. | El sistema mostró "Ingresando..." y redirigió correctamente. | **Aprobado** | Autenticación fluida. |
| **HU-02-CP1** | Resumen operativo en Dashboard. | 1. Visualizar contadores superiores. | Métricas visibles de vencimientos, pagos y alertas. | Se observan indicadores numéricos dinámicos. | **Aprobado** | Visión general clara de la operación. |
| **HU-03-CP1** | Gestión de obligaciones. | 1. Ir a 'Obligaciones'.<br>2. Confirmar cumplimiento de una pendiente. | Cambio de estado a 'Cumplido' y actualización de contador. | La etiqueta cambió de color y el sistema registró el cumplimiento. | **Aprobado** | Control eficiente de plazos. |
| **HU-04-CP1** | Control de pagos y tesorería. | 1. Ir a 'Pagos'.<br>2. Marcar un ítem como pagado. | El monto pendiente debe bajar y el pagado subir. | Los totales en S/. se recalcularon inmediatamente. | **Aprobado** | Actualización de saldos precisa. |
| **HU-05-CP1** | Visualización de notificaciones. | 1. Abrir el panel lateral de notificaciones. | Listado de alertas recientes y eventos críticos. | Se despliega el historial de alertas leídas y no leídas. | **Aprobado** | Seguimiento de hitos en tiempo real. |
| **HU-06-CP1** | Configuración de alertas. | 1. Ir a 'Ajustes'.<br>2. Modificar switches de notificación. | Personalización de las alertas que recibe el usuario. | Los controles de configuración responden correctamente. | **Aprobado** | Cumple con la personalización de usuario. |
| **HU-08-CP1** | Filtros en Reportes. | 1. Navegar a 'Reportes'.<br>2. Cambiar entre Vencimientos/Pagos. | La tabla debe actualizarse según la categoría. | Cambio instantáneo de datos según la pestaña seleccionada. | **Aprobado** | Segmentación de datos intuitiva. |