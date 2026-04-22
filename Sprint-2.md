# Caso de Negocio (Versión 2)

---
## Finanzas - Conexia

## Presupuesto Pre-Operación

Costos incurridos durante la fase de desarrollo del proyecto (3 meses).

| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|--------|--------|----------------|----------|----------|
| **PERSONAL** | Inversión de tiempo no remunerado | $0 | 4 desarrolladores × 3 meses | $0 COP |
| **EQUIPOS** | Equipos propios | $0 | — | $0 COP |
| **LICENCIAS / ACTIVOS DIGITALES** | GitHub Team | $20,000 COP/usuario/mes | 4 usuarios × 3 meses | $240,000 COP |
| **LICENCIAS / ACTIVOS DIGITALES** | Dominio .com | $60,000 COP/año | 1 dominio | $60,000 COP |
| **TRANSPORTE** | Reunión presencial | $15,000 COP/persona | 4 personas × 3 reuniones | $180,000 COP |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | Registro de marca (SIC) | $1,200,000 COP | 1 | $1,200,000 COP |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | Asesoría legal | $2,000,000 COP | 1 | $2,000,000 COP |
| **PUBLICIDAD** | Diseño de branding | $800,000 COP | 1 | $800,000 COP |
| **PUBLICIDAD** | Campaña redes sociales | $200,000 COP | 1 | $200,000 COP |
| **TOTAL** | | | | **$4,680,000 COP** |

---

## Presupuesto de Operación

### Costos Fijos

Costos que se mantienen independientes del número de productos o clientes.

| Rubro | Valor mensual |
|-------|---------------|
| Personal — 1 desarrollador mantenimiento (medio tiempo) | $1,750,000 COP |
| AWS S3 — almacenamiento de documentos (estimado 100 GB) | $11,500 COP |
| Neon PostgreSQL — base de datos producción | $95,000 COP |
| Railway — hosting backend | $50,000 COP |
| Vercel — hosting frontend | $50,000 COP |
| GitHub Team — 4 usuarios | $80,000 COP |
| Dominio — prorrateado anual | $5,000 COP |
| **Total Costos Fijos** | **$2,041,500 COP/mes** |

### Costos Variables

Son costos asociados a la cantidad de productos o clientes.

| Rubro | Valor por unidad o cliente |
|-------|---------------------------|
| Almacenamiento adicional S3 (por cada 50 GB extra) | $5,750 COP/cliente/mes |
| Transferencia de datos (egress S3) | $10,000 COP/cliente/mes |
| Soporte y atención al cliente | $10,000 COP/cliente/mes |
| **Total Costo Variable estimado** | **$25,750 COP/cliente/mes** |

---

## Proyección Financiera a 3 Años

### Supuestos
- Precio de venta: $250,000 COP/cliente/mes
- Año 1: 4 clientes
- Año 2: 10 clientes
- Año 3: 25 clientes
- Costos operativos escalan con el crecimiento de clientes

### Año 1

| Concepto | Monto (COP) |
|----------|-------------|
| Ingresos (4 clientes × $250,000 × 12) | $12,000,000 |
| Costos fijos (12 meses) | $24,498,000 |
| Costos variables (4 clientes × $25,750 × 12) | $1,236,000 |
| **Balance** | **-$13,734,000** |

### Año 2

| Concepto | Monto (COP) |
|----------|-------------|
| Ingresos (10 clientes × $250,000 × 12) | $30,000,000 |
| Costos fijos (12 meses) | $24,498,000 |
| Costos variables (10 clientes × $25,750 × 12) | $3,090,000 |
| **Balance** | **+$2,412,000** |

### Año 3

| Concepto | Monto (COP) |
|----------|-------------|
| Ingresos (25 clientes × $250,000 × 12) | $75,000,000 |
| Costos fijos (12 meses) | $28,000,000 |
| Costos variables (25 clientes × $25,750 × 12) | $7,725,000 |
| **Balance** | **+$39,275,000** |

---

## Resumen Ejecutivo

| Concepto | Monto (COP) |
|----------|-------------|
| Inversión Inicial (Pre-Operación) | $4,680,000 |
| Costo Operativo Mensual | $2,041,500 |
| Proyección Total Ingresos 3 Años | $117,000,000 |
| Proyección Total Costos 3 Años | $89,047,000 |
| **Utilidad Proyectada 3 Años** | **+$27,953,000** |

### Punto de Equilibrio (Break-even)
- Se requieren mínimo **9 clientes activos** para cubrir costos fijos mensuales
- Según la proyección, el break-even se alcanza durante el **Año 2**


---
# Riesgos

### Inventario de Riesgos

| Código | Riesgo | Descripción |
|--------|--------|-------------|
| R1 | Baja adquisición de clientes | No alcanzar el mínimo de 9 clientes necesarios para cubrir el punto de equilibrio, afectando la viabilidad financiera del proyecto. |
| R2 | Funcionalidades incompletas | Existencia de casos de prueba pendientes en módulos críticos (notificaciones, clientes, filtros), lo que puede generar errores en producción. |
| R3 | Dependencia de servicios externos | Fallas, cambios de precio o limitaciones en servicios cloud (hosting, base de datos, almacenamiento). |
| R4 | Sobrecarga del equipo técnico | Limitación de recursos (1 desarrollador en operación), lo que puede retrasar mantenimiento y soporte. |
| R5 | Riesgos de seguridad de la información | Posibles accesos no autorizados o filtración de datos financieros sensibles de clientes. |


### Matriz de Probabilidad e Impacto

| Riesgo | Probabilidad | Impacto | Nivel de Riesgo |
|--------|-------------|---------|-----------------|
| R1 | Muy Probable | Crítico | Riesgo Extremo |
| R2 | Muy Probable | Moderado | Riesgo Moderado |
| R3 | Posible | Crítico | Riesgo Alto |
| R4 | Muy Probable | Moderado | Riesgo Moderado |
| R5 | Poco Probable | Catastrófico | Riesgo Alto |


### Matriz RACI

| Actividad | PO | SM | TL | Stakeholders |
|-----------|----|----|-----|--------------|
| 1. Identificar riesgos | A | R | C | I |
| 2. Analizar probabilidad e impacto | A | R | C | I |
| 3. Definir estrategias de mitigación | A | R | R | C |
| 4. Monitorear riesgos | I | R | R | C |
| 5. Tomar decisiones ante riesgos críticos | A | C | R | C |

**Leyenda:**
- **R** (Responsible): Ejecuta la tarea
- **A** (Accountable): Responsable final / toma decisiones
- **C** (Consulted): Es consultado
- **I** (Informed): Es informado


### Estrategias de Mitigación

| Riesgo | Estrategia |
|--------|------------|
| R1: Baja adquisición de clientes | Validar el producto con usuarios reales (buffet) mediante pilotos y ajustar la propuesta de valor antes de escalar comercialmente. |
| R2: Funcionalidades incompletas | Priorizar el cierre de casos de prueba pendientes y asegurar pruebas en funcionalidades críticas antes del despliegue. |
| R3: Dependencia de servicios externos | Seleccionar proveedores confiables y diseñar la arquitectura para permitir cambios de proveedor sin afectar el sistema. |
| R4: Sobrecarga del equipo técnico | Documentar el sistema, automatizar procesos y planificar la ampliación del equipo según el crecimiento. |
| R5: Seguridad de la información | Implementar autenticación robusta, control de acceso por roles, cifrado de datos y auditoría de acciones. |

---

# Plan de Casos de Prueba — Sprint 2 / COLE-CO / conexia
 
**Convenciones de Estado:**
| Aprobado | Fallido | Pendiente |
 
---
 
## Índice
 
- [EPIC: Experiencia de Usuario y Visualización de Información](#epic-experiencia-de-usuario-y-visualización-de-información)
  - [HU-016: Centro de Notificaciones](#hu-016-centro-de-notificaciones)
  - [HU-007: Alertas Automáticas por Correo](#hu-007-alertas-automáticas-por-correo)
- [EPIC: Gestión de Flujo de Caja y Cartera](#epic-gestión-de-flujo-de-caja-y-cartera)
  - [HU-012: Registro y Control de Movimientos de Caja](#hu-012-registro-y-control-de-movimientos-de-caja)
  - [HU-009: Automatización del Flujo de Caja Mensual](#hu-009-automatización-del-flujo-de-caja-mensual)
- [EPIC: Gestión Contable Family Office](#epic-gestión-contable-family-office)
  - [HU-002: Reportes con IA](#hu-002-reportes-con-ia)
  - [HU-005: Historial de Balances — Filtros (Pendientes Sprint 1)](#hu-005-historial-de-balances--filtros-pendientes-sprint-1)
  - [HU-010: Gestión de Vencimientos — Acciones de Edición](#hu-010-gestión-de-vencimientos--acciones-de-edición)
  - [HU-008: Creación y Perfil Centralizado de Clientes](#hu-008-creación-y-perfil-centralizado-de-clientes)
- [Resumen de Ejecución](#resumen-de-ejecución)
- [Conexión HU — CP — Errores](#conexión-hu--cp--errores)
---
 
## EPIC: Experiencia de Usuario y Visualización de Información
 
### HU-016: Centro de Notificaciones
 
> *Como Usuario, quiero tener una sección de notificaciones visible en la aplicación, para enterarme de vencimientos, recordatorios, pagos y alertas importantes.*
 
| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-016-01 | Indicador de pendientes | Contador numérico visible junto al acceso de Notificaciones | Sistema con eventos pendientes sin revisar | Se produce la visualización del contador numérico en color llamativo junto al acceso de Notificaciones indicando la cantidad de eventos pendientes por revisar | Pendiente de ejecución | Pendiente |
| CP-016-02 | Indicador de pendientes | Contador se actualiza al marcar una notificación como leída | Usuario marca una notificación como Leída | Se produce la reducción del contador numérico en una unidad cuando el usuario marca una notificación como Leída | El sistema actualiza el contador correctamente al marcar una notificación como Leída | Aprobado |
| CP-016-03 | Panel de resumen | Panel lateral se despliega al abrir la sección de Notificaciones | Usuario hace clic en el acceso a Notificaciones | Se produce el despliegue del panel lateral o ventana con la lista organizada de avisos y alertas más recientes cuando el usuario abre la sección | El panel lateral se despliega correctamente mostrando la lista organizada de avisos y alertas al abrir la sección | Aprobado |
| CP-016-04 | Panel de resumen | Panel muestra notificaciones ordenadas por recencia | Sistema con múltiples notificaciones de distintas fechas | Se produce la visualización de los avisos ordenados de más reciente a más antiguo dentro del panel lateral | Las notificaciones se presentan en orden descendente por fecha dentro del panel lateral | Aprobado |
| CP-016-05 | Gestión de lectura | Marcar notificación como Leída opaca su tono visual y desactiva su interacción | Notificación sin leer, usuario la marca como Leída | Se produce el cambio visual de la notificación opacando su tono y desactivando su interacción para diferenciarla de los eventos nuevos | La notificación marcada como Leída cambia visualmente opacando su tono y desactivando su interacción correctamente | Aprobado |
 
---
 
### HU-007: Alertas Automáticas por Correo
 
> *Como Administrador, quiero que el sistema notifique automáticamente por correo sobre deadlines próximos, con una ventana de días configurable para recibir recordatorios.*
 
| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-007-01 | Ventana de recordatorios configurable | Usuario configura días mínimos y máximos para recibir recordatorios | Usuario accede a Configuración y ajusta los sliders de ventana de recordatorios (min/max días) | Se produce el guardado de los valores configurados en los campos reminder_window_min_days y reminder_window_max_days cuando el usuario guarda la configuración | El sistema guarda correctamente los valores de la ventana de recordatorios configurados por el usuario | Aprobado |
| CP-007-02 | Envío de alerta por correo | Sistema envía correo cuando una obligación entra en la ventana configurada | Obligación con fecha de vencimiento dentro del rango de días configurado por el usuario | Se produce el envío automático del correo de recordatorio al usuario cuando la obligación ingresa en la ventana de días configurada | Pendiente de ejecución | Pendiente |
| CP-007-03 | Envío de alerta por correo | Sistema no envía correo cuando la obligación está fuera de la ventana configurada | Obligación con vencimiento fuera del rango de días configurado | Se produce la omisión del envío del correo cuando la fecha de vencimiento de la obligación está fuera del rango de días configurado | Pendiente de ejecución | Pendiente |
| CP-007-04 | Registro de envío | Campo reminder_sent_at se registra al enviar el correo | Correo de recordatorio enviado exitosamente para una obligación | Se produce el registro de la fecha y hora en el campo reminder_sent_at de la tabla deadlines cuando el correo es enviado | Pendiente de ejecución | Pendiente |
| CP-007-05 | Estado de la obligación | Estado de la obligación se actualiza tras envío del recordatorio | Obligación con recordatorio enviado | Se produce la actualización del campo status en la tabla deadlines reflejando que el recordatorio fue enviado | Pendiente de ejecución | Pendiente |
 
---
 
## EPIC: Gestión de Flujo de Caja y Cartera
 
### HU-012: Registro y Control de Movimientos de Caja
 
> *Como Administrador y Contador de COLE&CO, quiero un módulo para registrar y visualizar todos los movimientos de dinero (ingresos y egresos), para mantener el flujo de caja actualizado y saber exactamente en qué cuenta está el dinero.*
 
| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-012-01 | Formulario de registro | Formulario despliega todos los campos obligatorios al acceder al módulo | Usuario accede al módulo de registro de movimientos | Se produce el despliegue del formulario con los campos obligatorios Concepto, Descripción, Monto, Fecha, Tipo y Cuenta para capturar la transacción | El módulo despliega correctamente el formulario con todos los campos obligatorios requeridos | Aprobado |
| CP-012-02 | Formulario de registro | Guardado bloqueado con campos obligatorios vacíos | Formulario con uno o más campos obligatorios sin completar | Se produce el bloqueo del guardado y la señalización visual de los campos faltantes cuando no todos los campos requeridos han sido completados | El sistema bloquea el guardado y resalta visualmente los campos obligatorios que están vacíos | Aprobado |
| CP-012-03 | Visualización y semántica | Ingresos se identifican con color claro en la lista cronológica | Movimiento de tipo Ingreso registrado | Se produce la visualización del movimiento de ingreso con color claro en la lista cronológica especificando la cuenta afectada | Los movimientos de tipo Ingreso se visualizan con color claro especificando la cuenta afectada en la lista | Aprobado |
| CP-012-04 | Visualización y semántica | Egresos se identifican con color rojo en la lista cronológica | Movimiento de tipo Egreso registrado | Se produce la visualización del movimiento de egreso con color rojo en la lista cronológica especificando la cuenta afectada | Los movimientos de tipo Egreso se visualizan con color rojo especificando la cuenta afectada en la lista | Aprobado |
| CP-012-05 | Visualización y semántica | Lista muestra movimientos en orden cronológico | Múltiples movimientos registrados en distintas fechas | Se produce la visualización de los movimientos ordenados cronológicamente en la lista del módulo | Los movimientos se presentan correctamente en orden cronológico en la lista del módulo | Aprobado |
| CP-012-06 | Validación de integridad | Guardado exitoso cuando todos los campos están completos | Formulario con todos los campos obligatorios completados correctamente por el administrador | Se produce el guardado del movimiento y su aparición en la lista cuando todos los campos han sido completados correctamente | El sistema guarda el movimiento exitosamente y lo refleja en la lista al completar todos los campos requeridos | Aprobado |
 
---
 
### HU-009: Automatización del Flujo de Caja Mensual
 
> *Como Administrador, quiero que el sistema calcule automáticamente el saldo de mis cuentas cada mes, arrastrando el dinero que quedó del mes anterior, para tener un control exacto que coincida con mis reportes bancarios y fiscales.*
 
| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-009-01 | Arrastre de saldos | Saldo Final del mes anterior se asigna automáticamente como Saldo Inicial del mes siguiente | Cierre de mes con saldo final registrado | Se produce la asignación automática del Saldo Final del último día del mes como el Saldo Inicial del primer día del mes siguiente sin intervención manual | El sistema asigna automáticamente el Saldo Final del mes anterior como Saldo Inicial del mes siguiente sin intervención manual | Aprobado |
| CP-009-02 | Cálculo en tiempo real | Ingreso registrado se suma inmediatamente al saldo acumulado | Registro de un movimiento de tipo Ingreso en el período actual | Se produce la suma inmediata del ingreso al saldo acumulado del período actual al momento de registrar el movimiento | El ingreso se suma inmediatamente al saldo acumulado del período al momento de ser registrado | Aprobado |
| CP-009-03 | Cálculo en tiempo real | Egreso registrado se resta inmediatamente al saldo acumulado | Registro de un movimiento de tipo Egreso en el período actual | Se produce la resta inmediata del egreso al saldo acumulado del período actual al momento de registrar el movimiento | El egreso se resta inmediatamente al saldo acumulado del período al momento de ser registrado | Aprobado |
| CP-009-04 | Cierre y bloqueo mensual | Al finalizar el mes se genera resumen para comparación bancaria y fiscal | Fin del período mensual con movimientos registrados | Se produce la generación automática del resumen del período para comparación bancaria y fiscal al finalizar el mes | El sistema genera automáticamente el resumen del período al finalizar el mes para comparación bancaria y fiscal | Aprobado |
| CP-009-05 | Cierre y bloqueo mensual | Saldo final queda bloqueado al cerrar el mes | Mes cerrado con resumen generado | Se produce el bloqueo del saldo final del período cerrado para asegurar la base del mes siguiente y evitar modificaciones | El saldo final del período cerrado queda bloqueado correctamente impidiendo modificaciones posteriores | Aprobado |
 
---
 
## EPIC: Gestión Contable Family Office
 
### HU-002: Reportes con IA
 
> *Como usuario autorizado, quiero que el sistema procese automáticamente balances financieros con IA para clasificar ingresos/gastos y generar reportes PDF profesionales.*
 
| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-002-01 | Procesamiento de archivo | Sistema clasifica ingresos y gastos al subir balance PDF o XLSX | Archivo PDF o XLSX con datos de balance financiero subido al módulo | Se produce la clasificación automática de ingresos y gastos por IA al procesar el archivo de balance financiero | El sistema clasifica correctamente los ingresos y gastos mediante IA al procesar el archivo de balance financiero | Aprobado |
| CP-002-02 | Procesamiento de archivo | Sistema rechaza archivo con formato no soportado | Archivo de formato inválido (ej. .docx) subido al módulo de reportes | Se produce el mensaje de error adecuado indicando que el formato no es soportado cuando se intenta procesar un archivo inválido | El sistema rechaza el archivo y muestra el mensaje de error adecuado indicando que el formato no es soportado | Aprobado |
| CP-002-03 | Edición de resultados | Usuario puede editar ítems del reporte antes de exportar | Reporte generado por IA con ítems clasificados | Se produce la habilitación de la edición de los ítems del reporte generado antes de proceder con la exportación | El sistema habilita la edición de los ítems del reporte generado por IA antes de la exportación | Aprobado |
| CP-002-04 | Exportación PDF | Reporte exportado tiene formato profesional en PDF | Usuario confirma exportación del reporte editado | Se produce la generación del PDF con formato profesional cuando el usuario exporta el reporte procesado por IA | El sistema genera el PDF con formato profesional al confirmar la exportación del reporte | Aprobado |
| CP-002-05 | Control de acceso | Solo usuarios con roles autorizados pueden acceder al módulo de reportes IA | Usuario sin rol autorizado intenta acceder al módulo de reportes | Se produce la restricción de acceso al módulo de reportes IA cuando el usuario no tiene el rol requerido | El sistema restringe correctamente el acceso al módulo de reportes IA a usuarios sin el rol autorizado | Aprobado |
 
---
 
### HU-005: Historial de Balances — Filtros (Pendientes Sprint 1)
 
> *Como Contador del Family Office, quiero filtrar el historial de balances por año, mes o palabra clave para localizar rápidamente documentos específicos del pasado.*
 
| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-005-02 | Sistema de filtros — por año | Filtrar balances por año específico muestra solo registros de ese año | Filtro: año 2024 aplicado en el historial de balances | Se produce la visualización exclusiva de los balances del año 2024 cuando se aplica el filtro por ese año | Pendiente de ejecución | Pendiente |
| CP-005-03 | Sistema de filtros — por mes | Filtrar balances por mes muestra solo registros de ese mes | Filtro: mes Marzo aplicado en el historial de balances | Se produce la visualización exclusiva de los balances de Marzo cuando se aplica el filtro por ese mes | Pendiente de ejecución | Pendiente |
| CP-005-04 | Sistema de filtros — búsqueda | Buscar por palabra clave muestra solo el balance coincidente | Texto de búsqueda: "balance_general_2024" ingresado en el buscador | Se produce la visualización del balance coincidente cuando se ingresa el término de búsqueda en el campo de búsqueda | Pendiente de ejecución | Pendiente |
 
---
 
### HU-010: Gestión de Vencimientos — Acciones de Edición
 
> *Como Contador, quiero poder editar o eliminar una obligación existente desde un icono de opciones, para corregir errores o remover registros que ya no aplican.*
 
| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-010-08 | Acciones de edición | Icono de opciones habilita la edición de datos de la obligación | Obligación existente, usuario hace clic en el icono de opciones y selecciona editar | Se produce la habilitación de la edición de cualquier dato del registro de la obligación cuando el usuario selecciona la opción de editar | Pendiente de ejecución | Pendiente |
| CP-010-09 | Acciones de edición | Eliminar obligación desde el icono de opciones borra el registro definitivamente | Obligación existente, usuario selecciona eliminar desde el icono de opciones | Se produce la eliminación definitiva del registro de la obligación cuando el usuario confirma la acción desde el icono de opciones | El sistema elimina definitivamente el registro de la obligación al confirmar la acción desde el icono de opciones | Aprobado |
 
---
 
### HU-008: Creación y Perfil Centralizado de Clientes
 
> *Como Administrador, quiero registrar a cada cliente con su nombre, NIT/Documento e información de contacto, para asociar todas las facturas, balances y deudas a un perfil específico y no solo ver fechas aisladas.*
 
| ID | Criterio de Aceptación | Descripción del Caso | Datos de Entrada | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------------|---------------------|-----------------|-------------------|-------------------|--------|
| CP-008-01 | Formulario de registro | Al presionar Nuevo Cliente se despliega formulario con campos requeridos | Usuario accede al módulo de Cartera y presiona "Nuevo Cliente" | Se produce el despliegue del formulario con los campos Nombre, NIT, Correo y Teléfono cuando el usuario presiona el botón Nuevo Cliente | Pendiente de ejecución | Pendiente|
| CP-008-02 | Campos obligatorios | Guardado bloqueado si algún campo requerido está vacío | Formulario con uno o más campos obligatorios sin completar | Se produce el bloqueo del proceso de guardado hasta que todos los campos requeridos hayan sido completados correctamente | Pendiente de ejecución | Pendiente |
| CP-008-03 | Validación de unicidad | Sistema impide crear cliente con NIT o Cédula ya registrado | NIT o Cédula de un cliente ya existente ingresado en el formulario | Se produce el mensaje de error indicando que el NIT o Cédula ya existe en la base de datos cuando el usuario intenta guardar un registro duplicado | Pendiente de ejecución | Pendiente  |
| CP-008-04 | Validación de unicidad | Sistema permite crear cliente con NIT o Cédula único | NIT o Cédula nuevo no registrado previamente en el sistema | Se produce el guardado exitoso del nuevo cliente cuando el NIT o Cédula ingresado no existe en la base de datos | Pendiente de ejecución | Pendiente  |
 
---
 
## Resumen de Ejecución
 
> Resumen de cómo se hizo el diseño de casos de prueba, cuáles casos se diseñaron por cada historia de usuario, y cuántos errores se reportaron por todos los casos de prueba ejecutados.
 
| Historia de Usuario | CPs Diseñados | Aprobados | Fallidos | Pendientes | Errores Reportados |
|--------------------|:------------:|:---------:|:--------:|:----------:|:-----------------:|
| HU-016: Centro de Notificaciones | 5 | 4 | 0 | 1 | 0 |
| HU-007: Alertas Automáticas por Correo | 5 | 1 | 0 | 4 | 0 |
| HU-012: Registro y Control de Movimientos de Caja | 6 | 6 | 0 | 0 | 0 |
| HU-009: Automatización del Flujo de Caja Mensual | 5 | 5 | 0 | 0 | 0 |
| HU-002: Reportes con IA | 5 | 5 | 0 | 0 | 0 |
| HU-005: Historial de Balances — Filtros | 3 | 0 | 0 | 3 | 0 |
| HU-010: Gestión de Vencimientos — Edición | 2 | 1 | 0 | 1 | 0 |
| HU-008: Creación y Perfil de Clientes | 4 | 0 | 0 | 4 | 0 |
| **TOTAL** | **35** | **22** | **0** | **13** | **0** |
 
---
 
## Conexión HU — CP — Errores
 
> Se evidencia conexión lógica entre historia de usuario, caso de prueba y reporte de error. Los casos de prueba están asociados a los requisitos y no prueban cualquier cosa solo por probar.
 
| Historia de Usuario | Caso de Prueba | Criterio de Aceptación vinculado | Estado | Reporte de Error |
|--------------------|---------------|----------------------------------|--------|-----------------|
| HU-016: Centro de Notificaciones | CP-016-01 | Indicador de pendientes | Pendiente | Pendiente de reporte |
| HU-016: Centro de Notificaciones | CP-016-02 | Indicador de pendientes | Aprobado | — |
| HU-016: Centro de Notificaciones | CP-016-03 | Panel de resumen | Aprobado | — |
| HU-016: Centro de Notificaciones | CP-016-04 | Panel de resumen | Aprobado | — |
| HU-016: Centro de Notificaciones | CP-016-05 | Gestión de lectura | Aprobado | — |
| HU-007: Alertas Automáticas por Correo | CP-007-01 | Ventana de recordatorios configurable | Aprobado | — |
| HU-007: Alertas Automáticas por Correo | CP-007-02 | Envío de alerta por correo | Pendiente | Pendiente de reporte |
| HU-007: Alertas Automáticas por Correo | CP-007-03 | Envío de alerta por correo | Pendiente | Pendiente de reporte |
| HU-007: Alertas Automáticas por Correo | CP-007-04 | Registro de envío | Pendiente | Pendiente de reporte |
| HU-007: Alertas Automáticas por Correo | CP-007-05 | Estado de la obligación | Pendiente | Pendiente de reporte |
| HU-012: Registro y Control de Movimientos de Caja | CP-012-01 | Formulario de registro | Aprobado | — |
| HU-012: Registro y Control de Movimientos de Caja | CP-012-02 | Formulario de registro | Aprobado | — |
| HU-012: Registro y Control de Movimientos de Caja | CP-012-03 | Visualización y semántica | Aprobado | — |
| HU-012: Registro y Control de Movimientos de Caja | CP-012-04 | Visualización y semántica | Aprobado | — |
| HU-012: Registro y Control de Movimientos de Caja | CP-012-05 | Visualización y semántica | Aprobado | — |
| HU-012: Registro y Control de Movimientos de Caja | CP-012-06 | Validación de integridad | Aprobado | — |
| HU-009: Automatización del Flujo de Caja Mensual | CP-009-01 | Arrastre de saldos | Aprobado | — |
| HU-009: Automatización del Flujo de Caja Mensual | CP-009-02 | Cálculo en tiempo real | Aprobado | — |
| HU-009: Automatización del Flujo de Caja Mensual | CP-009-03 | Cálculo en tiempo real | Aprobado | — |
| HU-009: Automatización del Flujo de Caja Mensual | CP-009-04 | Cierre y bloqueo mensual | Aprobado | — |
| HU-009: Automatización del Flujo de Caja Mensual | CP-009-05 | Cierre y bloqueo mensual | Aprobado | — |
| HU-002: Reportes con IA | CP-002-01 | Procesamiento de archivo | Aprobado | — |
| HU-002: Reportes con IA | CP-002-02 | Procesamiento de archivo | Aprobado | — |
| HU-002: Reportes con IA | CP-002-03 | Edición de resultados | Aprobado | — |
| HU-002: Reportes con IA | CP-002-04 | Exportación PDF | Aprobado | — |
| HU-002: Reportes con IA | CP-002-05 | Control de acceso | Aprobado | — |
| HU-005: Historial de Balances | CP-005-02 | Sistema de filtros — por año | Pendiente | Pendiente de reporte |
| HU-005: Historial de Balances | CP-005-03 | Sistema de filtros — por mes | Pendiente | Pendiente de reporte |
| HU-005: Historial de Balances | CP-005-04 | Sistema de filtros — búsqueda | Pendiente | Pendiente de reporte |
| HU-010: Gestión de Vencimientos | CP-010-08 | Acciones de edición | Pendiente | Pendiente de reporte |
| HU-010: Gestión de Vencimientos | CP-010-09 | Acciones de edición | Aprobado | — |
| HU-008: Creación y Perfil de Clientes | CP-008-01 | Formulario de registro | Pendiente| Pendiente de reporte|
| HU-008: Creación y Perfil de Clientes | CP-008-02 | Campos obligatorios | Pendiente| Pendiente de reporte|
| HU-008: Creación y Perfil de Clientes | CP-008-03 | Validación de unicidad | Pendiente| Pendiente de reporte|
| HU-008: Creación y Perfil de Clientes | CP-008-04 | Validación de unicidad | Pendiente | Pendiente de reporte|

### Backend
<img width="1050" height="270" alt="image" src="https://github.com/user-attachments/assets/f6bbab62-0994-4a9b-8026-dab053f91256" />


### Frontend
<img width="1048" height="742" alt="image" src="https://github.com/user-attachments/assets/a1f36a39-1534-43db-be44-43dfb4968c4c" />


Funcionalidad | Archivos y Líneas | Casos Cubiertos | Completo | Observación
-- | -- | -- | -- | --
Login | LoginPage.test.tsx (line 57), LoginPage.test.tsx (line 73) | Inicio de sesión exitoso y redirección — Credenciales inválidas muestran error | Sí | Cumple bien
Cambio de contraseña | ChangePasswordPage.test.tsx (line 51), ChangePasswordPage.test.tsx (line 72), ChangePasswordPage.test.tsx (line 89) | Actualiza contraseña y redirige al dashboard — Bloquea contraseñas distintas y muestra error del backend | Sí | Antes faltaba; ahora ya queda cubierta
Protección por rol | ProtectedRoute.test.tsx (line 54), ProtectedRoute.test.tsx (line 61) | Usuario autorizado entra — Usuario sin permiso es redirigido | Sí | Cumple
Dashboard | DashboardPage.test.tsx (line 150), DashboardPage.test.tsx (line 167) | Navega a crear obligación — Rol sin dashboard ve acceso restringido | Sí | Cumple
Sidebar / navegación lateral | Sidebar.test.tsx (line 40), Sidebar.test.tsx (line 83) | Muestra opciones según rol — Oculta/muestra opciones según alertas y minimización | Sí | Tiene varios escenarios
Family Office: eliminación de balances | FamilyOfficePage.test.tsx (line 209), FamilyOfficePage.test.tsx (line 226) | Confirma y elimina balance — Cancela y conserva balance | Sí | Buen ejemplo de happy path + alternativo
Family Office: obligaciones | FamilyOfficePage.test.tsx (line 240), FamilyOfficePage.test.tsx (line 274) | Edita obligación — Elimina obligación | Parcial | Hay dos pruebas, pero no son la dupla clásica de la misma acción
Family Office: reportes IA | FamilyOfficePage.test.tsx (line 294) | Genera y exporta PDF — No se ve caso alternativo explícito | No | Sigue faltando prueba de error/cancelación
Family Office: carga de balances | FamilyOfficePage.test.tsx (line 324) | No se ve caso exitoso de carga — Rechaza formato no permitido | No | Sigue faltando el happy path
Ajustes / perfil | SettingsPage.test.tsx (line 78), SettingsPage.test.tsx (line 147), SettingsPage.test.tsx (line 172) | Guarda cambios correctamente — Rango inválido y fallo al guardar | Sí | Muy bien cubierta
Notificaciones | NotificationsPage.test.tsx (line 128), NotificationsPage.test.tsx (line 140) | Lista y ordena notificaciones — Marca como leída y cambia estado | Sí | Cumple
Flujo de caja: registrar movimiento | CashFlowPage.test.tsx (line 160), CashFlowPage.test.tsx (line 186) | Guarda movimiento válido — Bloquea guardado por campos faltantes | Sí | Cumple
Flujo de caja: cierre mensual | CashFlowPage.test.tsx (line 231), CashFlowPage.test.tsx (line 259) | Confirma cierre de mes — Cancela antes de confirmar | Sí | Ya quedó con happy path y alternativo
Facturas | Ruta en App.tsx (line 76) | No se encontraron pruebas | No | Falta cobertura
Reportes | Ruta en App.tsx (line 86) | No se encontraron pruebas | No | Falta cobertura
Backend auth: actualizar perfil | test_auth_router.py (line 11), test_auth_router.py (line 30) | Actualiza perfil válido — Rechaza cambio de email | Sí | Cumple
Backend balances: consulta con filtros | test_balance_service.py (line 20), test_balance_service.py (line 29) | Consulta base ordenada — Consulta con filtros | Sí | Aceptable para sustentar servicio
Backend cash flow: creación de movimiento | test_cash_flow_service.py (line 31), test_cash_flow_service.py (line 46) | Crea movimiento válido y actualiza saldo — Rechaza egreso por saldo insuficiente | Sí | Mucho mejor que antes
Backend cash flow: cierre mensual | test_cash_flow_service.py (line 79), test_cash_flow_service.py (line 110) | Cierra el mes correctamente — Rechaza si falta cerrar el mes anterior | Sí | Ya tiene la dupla esperada
Backend cash flow: roles permitidos | test_cash_flow_router.py (line 7) | Valida roles permitidos — No hay alternativo | No | Sigue siendo una prueba puntual




## Protocolo de Pruebas de Usabilidad
### Conexia 

### Objetivo Principal

Evaluar la usabilidad de la plataforma Conexia para garantizar una
experiencia eficaz, eficiente y satisfactoria para los usuarios finales
(administradores y contadores del módulo Family Office).

---

### Logística de la Prueba

- **Lugar**: Virtual (Google Meet) o presencial en instalaciones de la firma
- **Fecha**: Sprint 3 — Mayo 2026
- **Duración**: 20-25 minutos por sesión
- **Personas**:
  - 1 Facilitador — guía al usuario durante la sesión
  - 1 Observador — toma notas de comportamiento y tiempos
  - 1 Usuario por sesión (administrador o contador de la firma)
- **Equipos**:
  - Computador con acceso al sistema desplegado
  - Cronómetro para registro de tiempos
  - Formulario de registro de observaciones

---

### Flujo de Actividades de una Sesión

1. Adecuación del equipo para la prueba
2. Contextualización del usuario: explicar que se evalúa el sistema,
   no al usuario, y solicitar que piense en voz alta durante la sesión
3. Ejecución de la sesión (realización de tareas y preguntas)
4. Aplicación del cuestionario SUS (System Usability Scale)
5. Agradecimiento al usuario por su participación

---

## Hipótesis, Tareas y Preguntas

---

#### H1 — Registro de Empresa Cliente

**Hipótesis**: Los usuarios podrán crear y gestionar una empresa cliente
en el módulo Family Office sin asistencia, completando la tarea en menos
de 3 minutos.

**Fundamentación**: El sistema está diseñado con un flujo intuitivo de
CRUD para entidades empresariales. Si la interfaz es clara y los campos
están bien etiquetados, los usuarios deberían completar esta tarea sin
dificultades.

**Escenario**: Usted es un administrador del Family Office y necesita
registrar una nueva empresa cliente que acaba de contratar los servicios
de gestión patrimonial.

**Tarea**:
1. Ingresar al módulo Family Office
2. Crear una nueva empresa cliente con los siguientes datos:
   - Nombre: "Inversiones Delta S.A.S."
   - NIT: 900.123.456-7
3. Verificar que la empresa quedó registrada correctamente

**Criterios de éxito**:
- El usuario encuentra la opción para crear empresa en menos de 30 segundos
- Completa el formulario sin errores de validación
- La empresa aparece correctamente en el listado
- Tiempo total menor a 3 minutos

**Preguntas**:

*Antes*: ¿Ha utilizado anteriormente sistemas de gestión empresarial o CRM?
- Sí, frecuentemente
- Sí, ocasionalmente
- No, nunca

*Después*: Del 1 al 5, ¿qué tan fácil fue completar esta tarea?
- 1: Muy difícil — 2: Difícil — 3: Neutral — 4: Fácil — 5: Muy fácil

---

#### H2 — Carga de Balances Financieros

**Hipótesis**: Los usuarios podrán cargar un balance financiero y
clasificarlo correctamente (por empresa, año y mes) sin cometer errores,
en menos de 4 minutos.

**Fundamentación**: La carga de documentos es una funcionalidad crítica
del sistema. Si los campos de clasificación están claramente identificados
y el proceso de upload es estándar, los usuarios deberían completarlo sin
dificultades aunque sea su primera vez.

**Escenario**: Usted recibió el balance financiero de diciembre 2025 de
"Inversiones Delta S.A.S." y necesita cargarlo al sistema para mantener
la trazabilidad financiera.

**Tarea**:
1. Seleccionar la empresa "Inversiones Delta S.A.S."
2. Cargar el archivo de balance financiero (se proporcionará un PDF de prueba)
3. Clasificar el documento como balance mensual, año 2025, mes Diciembre
4. Confirmar que el archivo quedó guardado y visible en el historial

**Criterios de éxito**:
- El usuario navega a la sección correcta de la empresa
- Carga el archivo sin errores
- Clasifica correctamente año y mes
- El documento queda almacenado y visible
- Tiempo total menor a 4 minutos

**Preguntas**:

*Antes*: ¿Con qué frecuencia trabaja con documentos financieros?
- Diariamente
- Semanalmente
- Mensualmente
- Rara vez

*Después*: ¿Qué tan confiado está de que el documento quedó guardado
correctamente?
- Muy confiado
- Moderadamente confiado
- Poco confiado
- Nada confiado

---

#### H3 — Búsqueda y Descarga de Documentos

**Hipótesis**: Los usuarios podrán encontrar y descargar un balance
financiero específico utilizando filtros de búsqueda en menos de
2 minutos.

**Fundamentación**: La búsqueda y recuperación de documentos es una de
las principales razones de uso del sistema. Si los filtros son visibles
e intuitivos, los usuarios deberían localizar documentos específicos
rápidamente, demostrando la eficiencia del sistema frente a la gestión
tradicional en hojas de cálculo.

**Escenario**: El equipo legal necesita revisar el balance de diciembre
2025 de "Inversiones Delta S.A.S." Necesita descargarlo para enviárselo
por correo.

**Tarea**:
1. Buscar el balance de "Inversiones Delta S.A.S." de diciembre 2025
2. Descargar el archivo
3. Verificar que el archivo descargado es el correcto

**Criterios de éxito**:
- El usuario identifica dónde están los filtros de búsqueda
- Aplica correctamente los filtros disponibles
- Encuentra el documento en la primera búsqueda
- Descarga exitosamente el archivo
- Tiempo total menor a 2 minutos

**Preguntas**:

*Antes*: ¿Actualmente cómo busca documentos financieros en su trabajo?
- En carpetas físicas
- En carpetas del computador
- En Google Drive / OneDrive
- En un sistema especializado

*Después*: Comparado con su método actual, este sistema es:
- Mucho más rápido
- Más rápido
- Igual
- Más lento

---

#### H4 — Control de Acceso por Roles

**Hipótesis**: Los usuarios comprenderán las restricciones de acceso
basadas en roles (RBAC) sin frustrarse, percibiendo las restricciones
como una característica de seguridad positiva.

**Fundamentación**: El sistema implementa aislamiento estricto entre
módulos. Los usuarios deberían percibir claramente a qué secciones
tienen acceso y entender por qué no pueden ver información de otras
verticales.

**Escenario**: Usted es un contador con permisos solo para el módulo
Family Office. Explore el sistema libremente.

**Tarea**:
1. Navegar por las diferentes secciones disponibles
2. Intentar acceder a módulos restringidos para su rol
3. Observar qué información puede y no puede ver

**Criterios de éxito**:
- El usuario identifica claramente su nivel de acceso
- Entiende por qué no puede acceder a ciertas secciones
- No se frustra por las restricciones
- Percibe las restricciones como una característica de seguridad

**Preguntas**:

*Antes*: ¿Qué tan importante es para usted que la información financiera
esté protegida y segmentada por permisos?
- Extremadamente importante
- Muy importante
- Moderadamente importante
- Poco importante

*Después*: ¿Las restricciones de acceso le generan confianza en la
seguridad del sistema?
- Sí, mucha confianza
- Sí, algo de confianza
- Es indiferente
- No, me genera desconfianza

---

#### H5 — Creación de Vencimiento para una Empresa

**Hipótesis**: Los usuarios podrán registrar un vencimiento fiscal
asociado a una empresa cliente sin asistencia, completando la tarea
en menos de 2 minutos.

**Fundamentación**: El control de vencimientos es una funcionalidad
crítica del módulo Family Office. Si el formulario de creación es claro
y el flujo de selección de empresa es intuitivo, los usuarios deberían
poder registrar una obligación fiscal sin dificultades.

**Escenario**: Usted necesita registrar una obligación de declaración
de renta para la empresa "Inversiones Delta S.A.S." con vencimiento
el 30 de junio de 2026.

**Tarea**:
1. Seleccionar la empresa "Inversiones Delta S.A.S."
2. Crear un nuevo vencimiento con los siguientes datos:
   - Nombre: "Declaración de Renta 2025"
   - Descripción: "Presentación y pago declaración de renta persona jurídica"
   - Fecha de vencimiento: 30 de junio de 2026
   - Correo del cliente: cliente@inversionesdelta.com
3. Verificar que el vencimiento quedó registrado y aparece en el listado
   ordenado por fecha

**Criterios de éxito**:
- El usuario encuentra la opción para crear vencimiento en menos de
  30 segundos
- Completa el formulario sin errores de validación
- El vencimiento aparece correctamente en el listado
- Tiempo total menor a 2 minutos

**Preguntas**:

*Antes*: ¿Actualmente cómo lleva el control de vencimientos fiscales
de sus clientes?
- En un calendario físico o digital
- En hojas de cálculo (Excel, Google Sheets)
- En un software especializado
- No llevo un control formal

*Después*: ¿Este sistema le parece más eficiente que su método actual
para controlar vencimientos?
- Definitivamente sí
- Probablemente sí
- No estoy seguro
- Probablemente no

---

### Métricas a Recolectar

**Cuantitativas**:
- Tiempo de completación por tarea
- Tasa de éxito (completó la tarea: Sí / No)
- Número de errores cometidos
- Número de veces que solicitó ayuda

**Cualitativas**:
- Satisfacción general (escala 1-5)
- Comentarios espontáneos durante la prueba
- Puntos de confusión y frustración observados
- Sugerencias de mejora

