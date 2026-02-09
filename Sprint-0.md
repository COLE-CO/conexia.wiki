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
Identificación de al menos **tres (3) aplicaciones** que tengan funcionalidades similares a las que se planea implementar en el proyecto.

Para cada aplicación se debe indicar:
- Empresa que la ofrece
- Costo
- Breve descripción
- Factor diferenciador frente a la solución propuesta

---

## 3. User Story Mapping y Backlog del Producto

### 3.1 Story Mapping
[User story mapping](https://miro.com/welcomeonboard/a212alNEeUdhbHRzei9TNHpreEtRTm5LcDhPOTF1b0YxY0hWcldXSmdKWnoxcFNaT3FXNkxYZmJVOC85K0FwMDBFc3laZ1RFMnlMMXFaZ0RWQXVjelRzNW5JaTh5RDhXUG1rbmdvZi9CaVlDWU5EOTM5U0N1dDRXc2xxWW9BRU9Bd044SHFHaVlWYWk0d3NxeHNmeG9BPT0hdjE=?share_link_id=407320791556)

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
El presente proyecto tiene como objetivo el desarrollo de una plataforma web de gestión administrativa, contable y de tesorería orientada a las áreas de Family Office y gestión financiera interna de un buffet de abogados, con el fin de centralizar y optimizar procesos operativos que actualmente se realizan de forma manual.

El alcance del sistema, en su primera versión (MVP), se enfoca en la organización, seguimiento y control de tareas administrativas, obligaciones recurrentes, vencimientos legales y pagos, permitiendo reducir reprocesos, mejorar la trazabilidad de la información y disminuir el riesgo de errores u omisiones.

La plataforma permitirá:

- Registrar y gestionar tareas administrativas y operativas.
- Asignar fechas de vencimiento y realizar seguimiento del estado de las tareas.
- Configurar tareas y obligaciones recurrentes.
- Gestionar obligaciones legales y administrativas mediante alertas y recordatorios automáticos.
- Enviar notificaciones por correo electrónico asociadas a recordatorios y vencimientos, dirigidas tanto a los responsables internos (contadores y administradores) como a las empresas o clientes correspondientes.
- Registrar y hacer seguimiento a pagos y facturas por pagar.
- Cargar documentos financieros por empresa (por ejemplo, balances generales en formatos como PDF o Excel).
- Procesar y normalizar la información financiera contenida en los documentos cargados para su reutilización interna.
- Generar informes descriptivos y analíticos apoyados en servicios de inteligencia artificial a partir de la información financiera cargada, sin almacenar los informes generados, permitiendo su regeneración cuando sea necesario.
- Visualizar de forma consolidada las tareas, obligaciones, pagos pendientes y reportes básicos mediante tableros y gráficos.

El sistema contará con diferentes roles de usuario, permitiendo que los usuarios autorizados registren, consulten y actualicen la información de acuerdo con sus responsabilidades operativas y el módulo al que pertenezcan.

El desarrollo del sistema se realizará bajo una arquitectura basada en microservicios, iniciando con una implementación funcional que permita su evolución futura, escalabilidad e integración con otros sistemas conforme a nuevas necesidades del negocio.

### 4.2 Dimensiones del Sistema y Requisitos No Funcionales
#### Dimensiones del Sistema

El sistema está diseñado para soportar inicialmente una carga operativa moderada, acorde con las necesidades actuales de las áreas de Family Office y gestión financiera interna, con posibilidad de crecimiento progresivo.

**Usuarios**
* Uso inicial por:
  - 1 o 2 administradores generales.
  - Entre 5 y 10 usuarios operativos (contadores y responsables de módulos).
* Posibilidad de crecimiento moderado en número de usuarios y empresas gestionadas sin requerir rediseños estructurales.

**Carga del Sistema**
* Registro y consulta frecuente de:
  - Tareas administrativas.
  - Obligaciones recurrentes y vencimientos.
  - Pagos y facturas por pagar.
* Generación diaria de alertas y recordatorios automáticos, incluyendo notificaciones por correo electrónico.
* Carga ocasional de documentos financieros (PDF y Excel) para procesamiento, normalización y generación de informes apoyados en IA.
* Consultas periódicas a tableros y gráficos para visualización de información operativa y financiera.

**Tiempos de Respuesta Esperados**
* Operaciones de registro y actualización de información: ≤ 2 segundos.
* Consultas, listados y visualización de tableros: ≤ 5 segundos.
* Generación de alertas y recordatorios: En tiempo real o mediante procesos programados en segundo plano.
* Procesamiento de documentos financieros y generación de informes con IA: Ejecución asíncrona, sin afectar la experiencia de uso del sistema.

#### Requisitos No Funcionales

**Usabilidad**
* La plataforma debe ser intuitiva y de fácil uso.
* No debe requerir capacitaciones complejas para los usuarios finales.
* Las funcionalidades principales deben ser accesibles desde un tablero central.
* La navegación debe permitir cambiar fácilmente entre empresas y módulos según el rol del usuario.

**Seguridad**
* El sistema debe contar con autenticación de usuarios.
* El acceso a funcionalidades y datos debe estar controlado por roles.
* La información financiera y administrativa debe estar protegida frente a accesos no autorizados.
* Los datos deben mantenerse segregados por empresa para evitar cruces de información entre clientes.

**Disponibilidad**
* El sistema debe estar disponible durante el horario laboral.
* Las interrupciones del servicio deben minimizarse y gestionarse de forma controlada.
* Los procesos críticos (alertas y vencimientos) no deben verse afectados por fallos temporales de otros componentes.

**Rendimiento**
* El sistema debe responder de manera eficiente ante las operaciones diarias del usuario.
* Debe soportar múltiples consultas concurrentes sin degradación perceptible del desempeño.
* Los procesos intensivos (envío de correos, generación de informes, procesamiento de archivos) deben ejecutarse de forma desacoplada.

**Escalabilidad**
* La arquitectura debe permitir la incorporación de nuevos módulos y servicios en el futuro.
* El sistema debe poder escalar en número de usuarios, empresas y volumen de información sin afectar su estabilidad.
* La adopción de microservicios permitirá escalar componentes específicos según la demanda.

**Mantenibilidad**
* El diseño debe facilitar el mantenimiento y la evolución del sistema.
* La separación de responsabilidades entre componentes debe permitir cambios controlados y aislados.
* El sistema debe permitir ajustes funcionales y técnicos sin impactar el funcionamiento global.

### 4.3 Modelado del Dominio

![Diagrama Entidad Relacion](https://github.com/user-attachments/assets/f1443ec0-ad65-4c42-9ce1-7ac7e1569804)

Enumeración y descripción de las principales entidades que componen el dominio del negocio y la solución propuesta.

Incluir al menos un diagrama, por ejemplo:
- Diagrama de clases
- Diagrama entidad–relación
- Diagrama de contexto acotado

### 4.4 Descripción de los Componentes
Enumeración y descripción de los componentes y subsistemas de la arquitectura del proyecto.

Para cada componente:
- Función dentro del sistema
- Tecnologías a utilizar

Un componente es una parte modular del sistema que interactúa con otros componentes a través de interfaces.

### 4.5 Diagrama de Componentes del Sistema
Diagrama que muestre la solución arquitectónica propuesta.

Justificación del diseño de acuerdo con:
- Tipo de aplicación
- Requisitos no funcionales prioritarios

---

## 5. Diseño de Interfaces

### 5.1 Prototipo
[Prototipo](https://v0-cole-and-co.vercel.app/)

_(Como es un prototipo el login sirve con cualquier credencial pero debe tener @)_

### 5.2 Prueba de Prototipo
Inclusión de una sección con **casos de prueba iniciales** para la aplicación.

# Pruebas de Prototipo: Cole&CO - Plataforma de Control Operativo

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HU-01-CP1** | Acceso seguro al sistema. | 1. Ingresar credenciales en el Login.<br>2. Presionar 'Iniciar sesión'. | Validación de perfil y acceso al Dashboard. | El sistema mostró "Ingresando..." y redirigió correctamente. | **Aprobado** | Autenticación fluida. |
| **HU-02-CP1** | Resumen operativo en Dashboard. | 1. Visualizar contadores superiores. | Métricas visibles de vencimientos, pagos y alertas. | Se observan indicadores numéricos dinámicos. | **Aprobado** | Visión general clara de la operación. |
| **HU-03-CP1** | Gestión de obligaciones. | 1. Ir a 'Obligaciones'.<br>2. Confirmar cumplimiento de una pendiente. | Cambio de estado a 'Cumplido' y actualización de contador. | La etiqueta cambió de color y el sistema registró el cumplimiento. | **Aprobado** | Control eficiente de plazos. |
| **HU-04-CP1** | Control de pagos y tesorería. | 1. Ir a 'Pagos'.<br>2. Marcar un ítem como pagado. | El monto pendiente debe bajar y el pagado subir. | Los totales en S/. se recalcularon inmediatamente. | **Aprobado** | Actualización de saldos precisa. |
| **HU-05-CP1** | Visualización de notificaciones. | 1. Abrir el panel lateral de notificaciones. | Listado de alertas recientes y eventos críticos. | Se despliega el historial de alertas leídas y no leídas. | **Aprobado** | Seguimiento de hitos en tiempo real. |
| **HU-06-CP1** | Configuración de alertas. | 1. Ir a 'Ajustes'.<br>2. Modificar switches de notificación. | Personalización de las alertas que recibe el usuario. | Los controles de configuración responden correctamente. | **Aprobado** | Cumple con la personalización de usuario. |
| **HU-08-CP1** | Filtros en Reportes. | 1. Navegar a 'Reportes'.<br>2. Cambiar entre Vencimientos/Pagos. | La tabla debe actualizarse según la categoría. | Cambio instantáneo de datos según la pestaña seleccionada. | **Aprobado** | Segmentación de datos intuitiva. |