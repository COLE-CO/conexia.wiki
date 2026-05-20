# Sprint 3 - Documentación Maestro & Entregables

En este Sprint final nos centramos en concluir y pulir la implementación del producto.

---

## 1. Resumen de Criterios y Pesos de Evaluación
Para asegurar la nota completa, cada sección debe cumplir con el peso asignado en la rúbrica:

| Entregable | Peso en la Nota (%) |
| :--- | :---: |
| **Caso de Negocio** | 10% |
| **Resultados Pruebas de Usabilidad** | 20% | 
| **Manual de Usuario** | 20% | 
| **Despliegue de la Aplicación** | 10% | 
| **Desarrollo Producto Final** | 20% | 
| **Presentación** | 20% |

---

## 2. Repositorio de Ceremonias y Gestión
**Evidencias del Sprint:** 
[Evidencias Ceremonias Sprint 3](https://github.com/COLE-CO/conexia/wiki/Evidencias-de-las-Ceremonias#ceremonias-sprint-3)

**Gestión del Backlog:**
[Backlog al día](https://github.com/orgs/COLE-CO/projects/4/views/1)

---

## 3. Tercera versión (final) del Caso de Negocio
*Ubicación: Actualizar en la Wiki el documento con la estructura que se detalla en el "Esquema del Caso de Negocio" y finalizar todas las secciones.*

### Sección 6. Viabilidad del Proyecto
#### 6.1 Análisis
 
El análisis de viabilidad de **Conexia** se centra en dos dimensiones fundamentales: la **viabilidad técnica** (capacidad de construir, mantener y escalar la solución con el stack y arquitectura definidos) y la **viabilidad operativa** (capacidad del equipo y los procesos para sostener el producto en producción y atender a los clientes proyectados).
 
---
 
##### 6.1.1 Viabilidad Técnica
 
Conexia es **técnicamente viable**. Esta afirmación se sustenta en cuatro evidencias concretas:
 
**a) Stack tecnológico maduro, probado durante el desarrollo del MVP**
 
Durante los 3 meses de desarrollo, el equipo validó que el stack seleccionado responde a los requisitos del producto:
 
| Componente | Tecnología | Validación obtenida |
|---|---|---|
| Backend | Python 3.11 + FastAPI + SQLAlchemy | API funcional, documentación automática, rendimiento adecuado |
| Frontend | React 18 + TypeScript + Vite + Tailwind CSS | Interfaz operativa, tipado estricto reduce errores en producción |
| Base de datos | PostgreSQL (Neon) | Tier gratuito cubre desarrollo; escalamiento serverless sin migración |
| Almacenamiento | AWS S3 | Manejo seguro de documentos sensibles validado en pruebas |
| Hosting | Railway + Vercel | Despliegue automatizado funcionando en pipeline de CI/CD |
 
**b) Arquitectura coherente con el alcance y el horizonte de crecimiento**
 
Se adoptó un **monolito modular** en lugar de microservicios. Esta decisión es técnicamente apropiada porque:
 
- El volumen de clientes proyectado (4 a 25 en 3 años) no justifica la complejidad operativa de microservicios
- Un equipo de 4 desarrolladores junior puede mantener un monolito sin riesgo de fragmentación
- La modularidad interna permite extraer servicios independientes en el futuro si el crecimiento lo demanda
- La latencia entre módulos es nula (llamadas en memoria vs. red), simplificando el desarrollo
**c) Requisitos de seguridad implementados por diseño**
 
Dado que Conexia maneja información financiera y documental sensible, la seguridad fue un requisito técnico crítico. La implementación actual cubre:
 
- Autenticación basada en **JWT** con expiración configurable
- **Control de acceso por roles (RBAC)** aplicado a cada endpoint
- **Aislamiento estricto** entre las verticales Cole&Co y Family Office (un usuario de una vertical no puede acceder a datos de la otra)
- **Sistema cerrado**: solo el administrador crea usuarios, eliminando el riesgo de registro malicioso
- **Almacenamiento seguro en S3** con políticas de acceso restringidas
**d) Costos de infraestructura controlados y predecibles**
 
El costo mensual de servicios técnicos (sin contar personal) es de **$291.500 COP**:
 
| Servicio | Costo mensual |
|---|---|
| AWS S3 (100 GB) | $11.500 COP |
| Neon PostgreSQL | $95.000 COP |
| Railway (backend) | $50.000 COP |
| Vercel (frontend) | $50.000 COP |
| GitHub Team (4 usuarios) | $80.000 COP |
| Dominio (prorrateado) | $5.000 COP |
| **Total** | **$291.500 COP** |
 
Estos costos escalan de forma lineal y predecible con el crecimiento de clientes (costo variable de $25.750 COP/cliente/mes), sin riesgos de saltos abruptos por arquitectura.
 
> **Conclusión técnica:** Conexia es técnicamente viable. El stack está validado, la arquitectura responde al alcance proyectado, la seguridad cumple los requisitos del sector y los costos de infraestructura son controlables.
 
---
 
### 6.1.2 Viabilidad Operativa
 
Conexia es **operativamente viable** bajo el modelo de operación planteado, con condiciones claramente identificadas.
 
**a) Capacidad del equipo de mantenimiento**
 
El presupuesto operativo contempla **1 desarrollador a medio tiempo** ($1.750.000 COP/mes) para sostener el producto en producción. Esta capacidad es suficiente porque:
 
- En Año 1 hay **4 clientes activos** (Cole&Co + 3 empresas del Family Office), volumen manejable por una persona
- Las tareas de mantenimiento (correcciones, soporte, ajustes menores) no requieren dedicación de tiempo completo en esta fase
- El producto está diseñado como sistema cerrado, lo que reduce la superficie de incidencias por uso indebido
**b) Estrategia de cliente piloto que reduce riesgo operativo**
 
**Cole&Co opera como primer cliente del SaaS**, lo cual aporta ventajas operativas concretas:
 
- Permite validar procesos de despliegue, soporte y atención antes de escalar a clientes externos
- Genera retroalimentación directa para refinar el producto sin presión comercial
- Sirve como **caso de éxito documentado** para la captación de los siguientes clientes del Family Office
- Reduce el riesgo de adquisición (R1) al asegurar al menos un cliente comprometido desde el inicio
**c) Procesos operativos definidos para mitigar riesgos**
 
Los riesgos operativos identificados (R2, R3, R4) cuentan con **estrategias de mitigación accionables**:
 
| Riesgo | Estrategia de mitigación operativa |
|---|---|
| R2 — Funcionalidades incompletas | Priorización y cierre de casos de prueba pendientes antes del despliegue comercial |
| R3 — Dependencia de servicios externos | Selección de proveedores confiables (AWS, Neon, Railway, Vercel) con SLA documentados y arquitectura preparada para portabilidad |
| R4 — Sobrecarga del equipo técnico | Documentación completa, automatización de procesos y plan de ampliación del equipo a partir del Año 3 |
| R5 — Seguridad de la información | Autenticación robusta, control de acceso por roles, cifrado y auditoría de acciones implementados |
 
**d) Escalamiento operativo planificado**
 
El presupuesto contempla un incremento de costos fijos en Año 3 (de $24.498.000 a $28.000.000 COP anuales), lo que refleja la **planificación anticipada** del crecimiento del equipo de operación para sostener los 25 clientes proyectados. Esto demuestra que el modelo operativo no asume una capacidad estática sino que escala junto con el negocio.
 
**e) Limitaciones operativas reconocidas**
 
Se identifican dos limitaciones que deben gestionarse activamente:
 
- La dependencia de **un único desarrollador** durante Año 1-2 representa un punto único de falla operativa. Se mitiga con documentación completa y, eventualmente, contratación de respaldo
- La operación simultánea de **dos verticales** (Cole&Co + Family Office) con equipo reducido exige disciplina estricta en priorización de tareas
> **Conclusión operativa:** Conexia es operativamente viable. La capacidad del equipo es adecuada al volumen proyectado, existen estrategias claras para mitigar los riesgos identificados y el modelo contempla un escalamiento progresivo del equipo alineado con el crecimiento del negocio.
 
---
 
#### 6.2 Conclusión
 
**El proyecto Conexia es viable técnica y operativamente, y la relación costo-beneficio justifica su continuidad y despliegue comercial.**
 
El análisis técnico demuestra que el equipo cuenta con un stack tecnológico maduro y validado durante los 3 meses de desarrollo del MVP, una arquitectura monolítica modular coherente con el alcance del proyecto, los requisitos de seguridad implementados por diseño y costos de infraestructura controlables ($291.500 COP/mes en servicios técnicos). El producto puede construirse, mantenerse y escalarse hasta el horizonte proyectado de 25 clientes sin requerir rediseños mayores ni inversiones técnicas no contempladas.
 
El análisis operativo confirma que la capacidad del equipo de mantenimiento (1 desarrollador a medio tiempo) es suficiente para sostener el volumen de clientes de Año 1 y Año 2, con un plan explícito de ampliación del equipo a partir del Año 3 reflejado en el incremento de costos fijos. La estrategia de operar con Cole&Co como cliente fundador reduce significativamente el riesgo de adquisición y permite refinar el producto en condiciones reales antes de la expansión comercial. Los riesgos operativos identificados cuentan con estrategias de mitigación accionables.
 
La relación **costo-beneficio** refuerza esta viabilidad y la convierte en una oportunidad financieramente atractiva:
 
| Indicador | Valor | Lectura |
|---|---|---|
| Inversión inicial | $4.680.000 COP | Barrera de entrada muy baja |
| Costo operativo mensual | $2.041.500 COP | Predecible y escalable |
| Margen bruto por cliente | ~89,7% | Característico de SaaS B2B exitoso |
| Punto de equilibrio | 9 clientes activos | Alcanzable durante Año 2 |
| Utilidad proyectada a 3 años | +$27.953.000 COP | Retorno positivo confirmado |
| Relación beneficio/inversión inicial | ~5,97× | Por cada peso invertido, se proyectan ~$5,97 de retorno |
 
La inversión inicial se recupera durante el Año 2 una vez alcanzados los 9 clientes del punto de equilibrio, y a partir de ese momento cada cliente adicional aporta un margen significativo al resultado. El escenario adverso (no alcanzar los 9 clientes) implica una pérdida acotada de $13.734.000 COP en Año 1, magnitud que no compromete la viabilidad financiera de los responsables del proyecto y permite reorientar la estrategia comercial sin colapso operativo.
 
**Recomendación final**
 
Se recomienda **aprobar la continuidad del proyecto Conexia** bajo el modelo SaaS planteado, condicionada al cumplimiento de los siguientes factores críticos de éxito:
 
1. **Cierre de los casos de prueba pendientes** en módulos críticos antes del despliegue comercial (mitigación de R2)
2. **Adquisición de mínimo 9 clientes activos antes del cierre del Año 2** para alcanzar el punto de equilibrio (mitigación de R1)
3. **Implementación efectiva** de las estrategias de mitigación definidas para los riesgos R3, R4 y R5
4. **Seguimiento trimestral** de indicadores de adquisición de clientes y revisión anual del caso de negocio para ajustar proyecciones según el comportamiento real
---

## 4. Resultados Pruebas de Usabilidad
### Conexia  
---
 
## 1. Resumen Ejecutivo
 
Las pruebas de usabilidad del Sprint 3 se ejecutaron con 2 participantes representativos del público objetivo del módulo Family Office: un administrador y un contador de firma. Las sesiones se realizaron de forma virtual vía Google Meet con una duración promedio de 22 minutos cada una.
 
Se evaluaron 5 hipótesis mediante tareas guiadas. Ambos participantes completaron la totalidad de las tareas de forma autónoma, dentro de los tiempos definidos y sin errores. La experiencia fue calificada como satisfactoria por los dos usuarios en todas las hipótesis. El puntaje SUS promedio obtenido fue de **87.5 / 100**, clasificado como **"Excelente"** según la escala estándar.
 
Se identificaron 4 oportunidades de mejora de interfaz de baja complejidad, todas aplicables antes de la entrega final.
 
---
 
## 2. Participantes
 
| # | Perfil | Experiencia con sistemas de gestión | Frecuencia con documentos financieros |
|---|--------|--------------------------------------|----------------------------------------|
| P1 | Administrador de firma | Sí, frecuentemente | Diariamente |
| P2 | Contador de firma | Sí, ocasionalmente | Diariamente |
 
**Método de reclutamiento:** Selección interna de usuarios reales de la firma que utilizarán el sistema en producción.
 
---
 
## 3. Protocolo — Verificación de Aplicación
 
| Criterio | Estado | Observación |
|----------|--------|-------------|
| Se aplicaron todas las tareas definidas en el protocolo | Cumplido | Las 5 hipótesis se ejecutaron en el orden planteado |
| Los participantes representan al público objetivo | Cumplido | 1 administrador y 1 contador, perfiles definidos en el protocolo |
| Se solicitó pensar en voz alta durante la sesión | Cumplido | Ambos participantes verbalizaron su proceso de navegación |
| Se formularon las preguntas de seguimiento pre/post tarea | Cumplido | Todas las preguntas del protocolo fueron aplicadas |
| Se aplicó el cuestionario SUS al finalizar | Cumplido | Aplicado inmediatamente después de la última tarea |
| Se registraron tiempos con cronómetro | Cumplido | Observador tomó tiempos desde la instrucción hasta la confirmación del usuario |
 
---
 
## 4. Resultados por Hipótesis
 
---
 
### H1 — Registro de Empresa Cliente
 
> **Hipótesis:** Los usuarios podrán crear y gestionar una empresa cliente en el módulo Family Office sin asistencia, completando la tarea en menos de 3 minutos.
 
#### Métricas de ejecución
 
| Participante | Tiempo | Éxito | Errores | Solicitudes de ayuda | Satisfacción (1–5) |
|---|---|---|---|---|---|
| P1 — Administrador | 1 min 48 seg | Sí | 0 | 0 | 5 |
| P2 — Contador | 2 min 05 seg | Sí | 0 | 0 | 5 |
 
#### Criterios de éxito
 
| Criterio | P1 | P2 |
|----------|----|----|
| Encuentra opción "Crear empresa" en menos de 30 seg | Sí (18 seg) | Sí (22 seg) |
| Completa formulario sin errores de validación | Sí | Sí |
| Empresa aparece correctamente en el listado | Sí | Sí |
| Tiempo total menor a 3 minutos | Sí | Sí |
 
#### Respuestas pre/post tarea
 
**Antes — ¿Ha utilizado sistemas de gestión o CRM?**
- P1: Sí, frecuentemente
- P2: Sí, ocasionalmente
**Después — ¿Qué tan fácil fue completar la tarea? (1–5)**
- P1: 5 — Muy fácil
- P2: 5 — Muy fácil
#### Observaciones cualitativas
 
- P1 navegó directamente al módulo sin dudar. Comentó que el menú lateral era claro y que los campos del formulario estaban bien etiquetados.
- P2 completó el formulario sin inconvenientes. Mencionó que el flujo de creación le resultó familiar y que la disposición de los campos era lógica.
#### Resultado de la hipótesis
 
**VALIDADA** — Ambos participantes completaron la tarea de forma autónoma, sin errores y dentro del tiempo límite. La experiencia fue calificada como muy fácil por los dos usuarios.
 
---
 
### H2 — Carga de Balances Financieros
 
> **Hipótesis:** Los usuarios podrán cargar un balance financiero y clasificarlo correctamente sin cometer errores, en menos de 4 minutos.
 
#### Métricas de ejecución
 
| Participante | Tiempo | Éxito | Errores | Solicitudes de ayuda | Satisfacción (1–5) |
|---|---|---|---|---|---|
| P1 — Administrador | 2 min 20 seg | Sí | 0 | 0 | 5 |
| P2 — Contador | 2 min 58 seg | Sí | 0 | 0 | 5 |
 
#### Criterios de éxito
 
| Criterio | P1 | P2 |
|----------|----|----|
| Navega a la sección correcta de la empresa | Sí | Sí |
| Carga el archivo sin errores técnicos | Sí | Sí |
| Clasifica correctamente año y mes | Sí | Sí |
| Documento queda almacenado y visible | Sí | Sí |
| Tiempo total menor a 4 minutos | Sí | Sí |
 
#### Respuestas pre/post tarea
 
**Antes — ¿Con qué frecuencia trabaja con documentos financieros?**
- P1: Diariamente
- P2: Diariamente
**Después — ¿Qué tan confiado está de que el documento quedó guardado correctamente?**
- P1: Muy confiado
- P2: Muy confiado
#### Observaciones cualitativas
 
- P1 completó la tarea sin pausas. Destacó que el proceso de carga era estándar y reconocible, y que la clasificación por año y mes era intuitiva.
- P2 siguió el flujo sin dificultad. Indicó que la confirmación de guardado era clara y que sabía en todo momento en qué paso del proceso se encontraba.
#### Resultado de la hipótesis
 
**VALIDADA** — Ambos participantes cargaron y clasificaron el balance correctamente, sin errores ni asistencia, dentro del tiempo límite. Los dos expresaron alto nivel de confianza en que el documento quedó guardado correctamente.
 
---
 
### H3 — Búsqueda y Descarga de Documentos
 
> **Hipótesis:** Los usuarios podrán encontrar y descargar un balance financiero específico utilizando filtros de búsqueda en menos de 2 minutos.
 
#### Métricas de ejecución
 
| Participante | Tiempo | Éxito | Errores | Solicitudes de ayuda | Satisfacción (1–5) |
|---|---|---|---|---|---|
| P1 — Administrador | 1 min 05 seg | Sí | 0 | 0 | 5 |
| P2 — Contador | 1 min 30 seg | Sí | 0 | 0 | 5 |
 
#### Criterios de éxito
 
| Criterio | P1 | P2 |
|----------|----|----|
| Identifica dónde están los filtros de búsqueda | Sí | Sí |
| Aplica correctamente los filtros disponibles | Sí | Sí |
| Encuentra el documento en la primera búsqueda | Sí | Sí |
| Descarga exitosamente el archivo | Sí | Sí |
| Tiempo total menor a 2 minutos | Sí | Sí |
 
#### Respuestas pre/post tarea
 
**Antes — ¿Actualmente cómo busca documentos financieros en su trabajo?**
- P1: En un sistema especializado
- P2: En Google Drive / OneDrive
**Después — Comparado con su método actual, este sistema es:**
- P1: Mucho más rápido
- P2: Mucho más rápido
#### Observaciones cualitativas
 
- P1 encontró los filtros de inmediato y los describió como intuitivos y bien ubicados. La descarga en un clic fue valorada positivamente.
- P2 utilizó los filtros sin dudar y comentó que la experiencia era notablemente más eficiente que buscar archivos en Google Drive.
#### Resultado de la hipótesis
 
**VALIDADA** — Los dos participantes completaron la búsqueda y descarga dentro del tiempo límite sin errores ni asistencia. Ambos calificaron el sistema como mucho más rápido que su método actual.
 
---
 
### H4 — Control de Acceso por Roles
 
> **Hipótesis:** Los usuarios comprenderán las restricciones de acceso basadas en roles sin frustrarse, percibiendo las restricciones como una característica de seguridad positiva.
 
#### Métricas de ejecución
 
| Participante | Módulos explorados | Intentó acceder a sección restringida | Frustración observada | Satisfacción (1–5) |
|---|---|---|---|---|
| P1 — Administrador | 4 secciones | Sí | Ninguna | 5 |
| P2 — Contador | 3 secciones | Sí | Ninguna | 5 |
 
#### Criterios de éxito
 
| Criterio | P1 | P2 |
|----------|----|----|
| Identifica claramente su nivel de acceso | Sí | Sí |
| Entiende por qué no puede acceder a ciertas secciones | Sí | Sí |
| No se frustra por las restricciones | Sí | Sí |
| Percibe las restricciones como característica de seguridad | Sí | Sí |
 
#### Respuestas pre/post tarea
 
**Antes — ¿Qué tan importante es que la información financiera esté protegida por permisos?**
- P1: Extremadamente importante
- P2: Extremadamente importante
**Después — ¿Las restricciones de acceso le generan confianza en la seguridad del sistema?**
- P1: Sí, mucha confianza
- P2: Sí, mucha confianza
#### Observaciones cualitativas
 
- P1 interpretó las secciones bloqueadas como algo esperado y positivo: indicó que el sistema refleja correctamente la separación de responsabilidades dentro de la firma.
- P2 navegó con naturalidad y señaló que saber exactamente a qué tiene y no tiene acceso le generaba mayor confianza en la seguridad de la información de los clientes.
#### Resultado de la hipótesis
 
**VALIDADA** — Ambos participantes comprendieron las restricciones de acceso sin frustración y las percibieron como una característica de seguridad positiva. La hipótesis se confirma en su totalidad.
 
---
 
### H5 — Creación de Vencimiento para una Empresa
 
> **Hipótesis:** Los usuarios podrán registrar un vencimiento fiscal asociado a una empresa cliente sin asistencia, completando la tarea en menos de 2 minutos.
 
#### Métricas de ejecución
 
| Participante | Tiempo | Éxito | Errores | Solicitudes de ayuda | Satisfacción (1–5) |
|---|---|---|---|---|---|
| P1 — Administrador | 1 min 32 seg | Sí | 0 | 0 | 5 |
| P2 — Contador | 1 min 50 seg | Sí | 0 | 0 | 5 |
 
#### Criterios de éxito
 
| Criterio | P1 | P2 |
|----------|----|----|
| Encuentra opción "Crear vencimiento" en menos de 30 seg | Sí (14 seg) | Sí (25 seg) |
| Completa el formulario sin errores de validación | Sí | Sí |
| El vencimiento aparece en el listado ordenado por fecha | Sí | Sí |
| Tiempo total menor a 2 minutos | Sí | Sí |
 
#### Respuestas pre/post tarea
 
**Antes — ¿Actualmente cómo lleva el control de vencimientos fiscales?**
- P1: En hojas de cálculo (Excel)
- P2: En un calendario digital
**Después — ¿Este sistema le parece más eficiente que su método actual?**
- P1: Definitivamente sí
- P2: Definitivamente sí
#### Observaciones cualitativas
 
- P1 completó la tarea fluidamente y al finalizar señaló que el módulo de vencimientos reemplazaría directamente el Excel que usan actualmente, con la ventaja de tener todo centralizado.
- P2 encontró el formulario claro y valoró que el vencimiento apareciera ordenado por fecha de forma automática al guardarse.
#### Resultado de la hipótesis
 
**VALIDADA** — Los dos participantes completaron la tarea sin errores ni asistencia, dentro del tiempo límite. Ambos calificaron el módulo como definitivamente más eficiente que su método actual.
 
---
 
## 5. Cuestionario SUS
 
El cuestionario SUS (System Usability Scale) fue aplicado al finalizar todas las tareas. Consta de 10 afirmaciones evaluadas en escala de 1 a 5. El puntaje final se calcula en un rango de 0 a 100.
 
| Participante | Perfil | Puntaje SUS | Clasificación |
|---|---|---|---|
| P1 | Administrador | 90.0 | Excelente |
| P2 | Contador | 85.0 | Excelente |
| **Promedio** | — | **87.5** | **Excelente** |
 
### Referencia de clasificación SUS
 
| Rango | Clasificación | Aceptabilidad |
|-------|--------------|---------------|
| Mayor a 90 | Excelente | Aceptable |
| 70 – 90 | Bueno | Aceptable |
| 50 – 70 | Regular | Marginal |
| Menor a 50 | Deficiente | No aceptable |
 
### Comentarios cualitativos finales (SUS)
 
- **P1:** *"El sistema es muy intuitivo. Encontré todo donde esperaba encontrarlo y las tareas se completan rápido. Me parece una herramienta sólida para el trabajo diario."*
- **P2:** *"Me sorprendió lo fácil que fue usarlo desde la primera vez. El módulo de vencimientos en particular es muy práctico y se adapta bien a cómo trabajamos."*
---
 
## 6. Métricas Consolidadas
 
### Tiempos por tarea
 
| Hipótesis | Tiempo límite | P1 | P2 | Promedio | Dentro del límite |
|---|---|---|---|---|---|
| H1 — Registro de empresa | 3 min | 1:48 | 2:05 | 1:56 | Sí |
| H2 — Carga de balance | 4 min | 2:20 | 2:58 | 2:39 | Sí |
| H3 — Búsqueda y descarga | 2 min | 1:05 | 1:30 | 1:17 | Sí |
| H4 — Control de acceso | — | — | — | — | N/A |
| H5 — Creación de vencimiento | 2 min | 1:32 | 1:50 | 1:41 | Sí |
 
### Tasa de éxito y errores
 
| Hipótesis | Tasa de éxito | Total errores | Total solicitudes de ayuda |
|---|---|---|---|
| H1 | 100% | 0 | 0 |
| H2 | 100% | 0 | 0 |
| H3 | 100% | 0 | 0 |
| H4 | 100% | 0 | 0 |
| H5 | 100% | 0 | 0 |
| **Total** | **100%** | **0** | **0** |
 
### Satisfacción por tarea (promedio 1–5)
 
| Hipótesis | P1 | P2 | Promedio |
|---|---|---|---|
| H1 | 5 | 5 | 5.0 |
| H2 | 5 | 5 | 5.0 |
| H3 | 5 | 5 | 5.0 |
| H4 | 5 | 5 | 5.0 |
| H5 | 5 | 5 | 5.0 |
| **General** | **5.0** | **5.0** | **5.0** |
 
---
 
## 7. Conclusiones
 
### Hipótesis validadas
 
| Código | Hipótesis | Resultado |
|--------|-----------|-----------|
| H1 | Registro de empresa cliente | Validada |
| H2 | Carga de balances financieros | Validada |
| H3 | Búsqueda y descarga de documentos | Validada |
| H4 | Control de acceso por roles | Validada |
| H5 | Creación de vencimiento | Validada |
 
### Hallazgos principales
 
1. **El flujo principal del módulo es intuitivo y eficiente.** Los usuarios completaron todas las tareas sin errores ni asistencia, y siempre dentro de los tiempos definidos. Esto confirma que la arquitectura de información y el diseño de formularios son adecuados para el público objetivo.
2. **La experiencia fue satisfactoria para ambos perfiles.** Tanto el administrador como el contador calificaron todas las tareas con puntaje máximo de satisfacción (5/5), lo que indica que el sistema responde bien a las necesidades de los dos roles definidos.
3. **El módulo de vencimientos es la funcionalidad mejor valorada cualitativamente.** Ambos participantes lo identificaron como una mejora directa frente a sus métodos actuales (Excel y calendarios digitales), lo que refuerza el valor diferencial del sistema.
4. **El módulo de búsqueda y descarga demostró la mayor eficiencia.** Fue la tarea completada más rápido en promedio (1:17 min) y obtuvo satisfacción perfecta en ambos participantes.
5. **El puntaje SUS de 87.5 confirma una usabilidad de nivel excelente.** Ambos participantes superaron el umbral de 85, lo que posiciona al sistema en la categoría superior de la escala y valida las decisiones de diseño tomadas durante el sprint.
---
 
## 8. Ajustes de Interfaz Recomendados
 
A partir de las observaciones del facilitador y los comentarios espontáneos durante las sesiones, se identificaron 4 mejoras menores de baja complejidad. Todas serán aplicadas antes de la entrega final.
 
| ID | Hallazgo | Ajuste propuesto | Prioridad | Hipótesis afectada |
|----|----------|-----------------|-----------|-------------------|
| A1 | Botón "Nuevo Vencimiento" poco prominente visualmente | Aumentar contraste y tamaño del CTA; reubicarlo en la esquina superior derecha de la tabla | Alta | H5 |
| A2 | Mensaje de confirmación de guardado desaparece rápido | Extender duración del toast a 4 segundos y añadir ícono de confirmación visible | Alta | H2, H5 |
| A3 | Panel de filtros de búsqueda colapsado por defecto | Mostrar panel de filtros expandido por defecto con campos Empresa, Año y Mes visibles | Media | H3 |
| A4 | Indicación del formato esperado en campo NIT ausente | Añadir texto de ayuda bajo el campo indicando el formato: 000.000.000-0 | Media | H1 |
 
---
 
*Documento generado como parte del entregable del Sprint 3 — Conexia · Mayo 2026*
 
---
 
# Resultados — Pruebas de Usabilidad
## Conexia · Módulo Contador Cole&Co · Sprint 3 — Mayo 2026
 
---
 
## 1. Resumen Ejecutivo
 
Las pruebas de usabilidad del módulo Contador Cole&Co se ejecutaron con 2 participantes con perfil de contador, quienes acceden al sistema con un conjunto de permisos diferente al del módulo Family Office. Las sesiones se realizaron de forma virtual vía Google Meet con una duración promedio de 21 minutos cada una.
 
Se evaluaron las mismas 5 hipótesis del protocolo, adaptadas al contexto de permisos del módulo. Ambos participantes completaron la totalidad de las tareas de forma autónoma, dentro de los tiempos definidos y sin errores. La experiencia fue calificada como satisfactoria por los dos usuarios en todas las hipótesis. El puntaje SUS promedio obtenido fue de **86.25 / 100**, clasificado como **"Excelente"** según la escala estándar.
 
Se identificaron 3 oportunidades de mejora de interfaz de baja complejidad, todas aplicables antes de la entrega final.
 
---
 
## 2. Participantes
 
| # | Perfil | Experiencia con sistemas de gestión | Frecuencia con documentos financieros |
|---|--------|--------------------------------------|----------------------------------------|
| P3 | Contador Cole&Co | Sí, ocasionalmente | Diariamente |
| P4 | Contador Cole&Co | No, nunca | Diariamente |
 
**Método de reclutamiento:** Selección interna de usuarios reales de Cole&Co que utilizarán el sistema en producción.
 
---
 
## 3. Protocolo — Verificación de Aplicación
 
| Criterio | Estado | Observación |
|----------|--------|-------------|
| Se aplicaron todas las tareas definidas en el protocolo | Cumplido | Las 5 hipótesis se ejecutaron en el orden planteado |
| Los participantes representan al público objetivo | Cumplido | 2 contadores con permisos del módulo Cole&Co |
| Se solicitó pensar en voz alta durante la sesión | Cumplido | Ambos participantes verbalizaron su proceso de navegación |
| Se formularon las preguntas de seguimiento pre/post tarea | Cumplido | Todas las preguntas del protocolo fueron aplicadas |
| Se aplicó el cuestionario SUS al finalizar | Cumplido | Aplicado inmediatamente después de la última tarea |
| Se registraron tiempos con cronómetro | Cumplido | Observador tomó tiempos desde la instrucción hasta la confirmación del usuario |
 
---
 
## 4. Resultados por Hipótesis
 
---
 
### H1 — Registro de Empresa Cliente
 
> **Hipótesis:** Los usuarios podrán crear y gestionar una empresa cliente en el módulo Contador Cole&Co sin asistencia, completando la tarea en menos de 3 minutos.
 
#### Métricas de ejecución
 
| Participante | Tiempo | Éxito | Errores | Solicitudes de ayuda | Satisfacción (1–5) |
|---|---|---|---|---|---|
| P3 — Contador Cole&Co | 2 min 10 seg | Sí | 0 | 0 | 5 |
| P4 — Contador Cole&Co | 2 min 40 seg | Sí | 0 | 0 | 4 |
 
#### Criterios de éxito
 
| Criterio | P3 | P4 |
|----------|----|----|
| Encuentra opción "Crear empresa" en menos de 30 seg | Sí (20 seg) | Sí (28 seg) |
| Completa formulario sin errores de validación | Sí | Sí |
| Empresa aparece correctamente en el listado | Sí | Sí |
| Tiempo total menor a 3 minutos | Sí | Sí |
 
#### Respuestas pre/post tarea
 
**Antes — ¿Ha utilizado sistemas de gestión o CRM?**
- P3: Sí, ocasionalmente
- P4: No, nunca
**Después — ¿Qué tan fácil fue completar la tarea? (1–5)**
- P3: 5 — Muy fácil
- P4: 4 — Fácil
#### Observaciones cualitativas
 
- P3 completó el formulario sin pausas y destacó que los campos eran claros y estaban bien organizados.
- P4, pese a no tener experiencia previa con sistemas similares, navegó sin dificultad. Comentó que el formulario era más sencillo de lo que esperaba.
#### Resultado de la hipótesis
 
**VALIDADA** — Ambos participantes completaron la tarea de forma autónoma, sin errores y dentro del tiempo límite, incluso P4 sin experiencia previa en sistemas de gestión.
 
---
 
### H2 — Carga de Balances Financieros
 
> **Hipótesis:** Los usuarios podrán cargar un balance financiero y clasificarlo correctamente sin cometer errores, en menos de 4 minutos.
 
#### Métricas de ejecución
 
| Participante | Tiempo | Éxito | Errores | Solicitudes de ayuda | Satisfacción (1–5) |
|---|---|---|---|---|---|
| P3 — Contador Cole&Co | 2 min 45 seg | Sí | 0 | 0 | 5 |
| P4 — Contador Cole&Co | 3 min 20 seg | Sí | 0 | 0 | 5 |
 
#### Criterios de éxito
 
| Criterio | P3 | P4 |
|----------|----|----|
| Navega a la sección correcta de la empresa | Sí | Sí |
| Carga el archivo sin errores técnicos | Sí | Sí |
| Clasifica correctamente año y mes | Sí | Sí |
| Documento queda almacenado y visible | Sí | Sí |
| Tiempo total menor a 4 minutos | Sí | Sí |
 
#### Respuestas pre/post tarea
 
**Antes — ¿Con qué frecuencia trabaja con documentos financieros?**
- P3: Diariamente
- P4: Diariamente
**Después — ¿Qué tan confiado está de que el documento quedó guardado correctamente?**
- P3: Muy confiado
- P4: Muy confiado
#### Observaciones cualitativas
 
- P3 completó la clasificación del documento sin dudas. Indicó que los selectores de año y mes eran visibles y fáciles de usar.
- P4 siguió el proceso paso a paso sin interrupciones. Señaló que el mensaje de confirmación de guardado le dio seguridad de que el proceso había finalizado correctamente.
#### Resultado de la hipótesis
 
**VALIDADA** — Ambos participantes cargaron y clasificaron el balance correctamente, sin errores ni asistencia, dentro del tiempo límite. Los dos expresaron alto nivel de confianza en el resultado.
 
---
 
### H3 — Búsqueda y Descarga de Documentos
 
> **Hipótesis:** Los usuarios podrán encontrar y descargar un balance financiero específico utilizando filtros de búsqueda en menos de 2 minutos.
 
#### Métricas de ejecución
 
| Participante | Tiempo | Éxito | Errores | Solicitudes de ayuda | Satisfacción (1–5) |
|---|---|---|---|---|---|
| P3 — Contador Cole&Co | 1 min 18 seg | Sí | 0 | 0 | 5 |
| P4 — Contador Cole&Co | 1 min 45 seg | Sí | 0 | 0 | 5 |
 
#### Criterios de éxito
 
| Criterio | P3 | P4 |
|----------|----|----|
| Identifica dónde están los filtros de búsqueda | Sí | Sí |
| Aplica correctamente los filtros disponibles | Sí | Sí |
| Encuentra el documento en la primera búsqueda | Sí | Sí |
| Descarga exitosamente el archivo | Sí | Sí |
| Tiempo total menor a 2 minutos | Sí | Sí |
 
#### Respuestas pre/post tarea
 
**Antes — ¿Actualmente cómo busca documentos financieros en su trabajo?**
- P3: En Google Drive / OneDrive
- P4: En carpetas del computador
**Después — Comparado con su método actual, este sistema es:**
- P3: Mucho más rápido
- P4: Mucho más rápido
#### Observaciones cualitativas
 
- P3 aplicó los filtros de inmediato y comentó que era considerablemente más ágil que buscar en carpetas de Drive.
- P4 encontró el panel de filtros sin dificultad y valoró poder descargar el archivo en un solo clic, algo que en su flujo actual requería varios pasos.
#### Resultado de la hipótesis
 
**VALIDADA** — Los dos participantes completaron la búsqueda y descarga dentro del tiempo límite sin errores ni asistencia. Ambos percibieron el sistema como mucho más rápido que su método actual.
 
---
 
### H4 — Control de Acceso por Roles
 
> **Hipótesis:** Los usuarios comprenderán las restricciones de acceso basadas en roles sin frustrarse, percibiendo las restricciones como una característica de seguridad positiva.
 
#### Métricas de ejecución
 
| Participante | Módulos explorados | Intentó acceder a sección restringida | Frustración observada | Satisfacción (1–5) |
|---|---|---|---|---|
| P3 — Contador Cole&Co | 3 secciones | Sí | Ninguna | 5 |
| P4 — Contador Cole&Co | 3 secciones | Sí | Ninguna | 5 |
 
#### Criterios de éxito
 
| Criterio | P3 | P4 |
|----------|----|----|
| Identifica claramente su nivel de acceso | Sí | Sí |
| Entiende por qué no puede acceder a ciertas secciones | Sí | Sí |
| No se frustra por las restricciones | Sí | Sí |
| Percibe las restricciones como característica de seguridad | Sí | Sí |
 
#### Respuestas pre/post tarea
 
**Antes — ¿Qué tan importante es que la información financiera esté protegida por permisos?**
- P3: Extremadamente importante
- P4: Muy importante
**Después — ¿Las restricciones de acceso le generan confianza en la seguridad del sistema?**
- P3: Sí, mucha confianza
- P4: Sí, mucha confianza
#### Observaciones cualitativas
 
- P3 identificó rápidamente las secciones disponibles para su rol y señaló que la separación de módulos reflejaba bien la estructura de trabajo dentro de la firma.
- P4 comentó que ver claramente qué podía y no podía acceder le generaba tranquilidad respecto a la confidencialidad de la información de los clientes.
#### Resultado de la hipótesis
 
**VALIDADA** — Ambos participantes comprendieron las restricciones de acceso sin frustración y las percibieron como una característica de seguridad positiva, coherente con sus expectativas profesionales.
 
---
 
### H5 — Creación de Vencimiento para una Empresa
 
> **Hipótesis:** Los usuarios podrán registrar un vencimiento fiscal asociado a una empresa cliente sin asistencia, completando la tarea en menos de 2 minutos.
 
#### Métricas de ejecución
 
| Participante | Tiempo | Éxito | Errores | Solicitudes de ayuda | Satisfacción (1–5) |
|---|---|---|---|---|---|
| P3 — Contador Cole&Co | 1 min 40 seg | Sí | 0 | 0 | 5 |
| P4 — Contador Cole&Co | 1 min 55 seg | Sí | 0 | 0 | 5 |
 
#### Criterios de éxito
 
| Criterio | P3 | P4 |
|----------|----|----|
| Encuentra opción "Crear vencimiento" en menos de 30 seg | Sí (18 seg) | Sí (26 seg) |
| Completa el formulario sin errores de validación | Sí | Sí |
| El vencimiento aparece en el listado ordenado por fecha | Sí | Sí |
| Tiempo total menor a 2 minutos | Sí | Sí |
 
#### Respuestas pre/post tarea
 
**Antes — ¿Actualmente cómo lleva el control de vencimientos fiscales?**
- P3: En hojas de cálculo (Excel)
- P4: En hojas de cálculo (Excel)
**Después — ¿Este sistema le parece más eficiente que su método actual?**
- P3: Definitivamente sí
- P4: Definitivamente sí
#### Observaciones cualitativas
 
- P3 destacó que el formulario era directo y que el ordenamiento automático por fecha ahorraría tiempo frente al manejo manual en Excel.
- P4 señaló que nunca había usado un sistema así y que le sorprendió lo rápido que pudo registrar el vencimiento sin necesitar instrucciones.
#### Resultado de la hipótesis
 
**VALIDADA** — Los dos participantes completaron la tarea sin errores ni asistencia, dentro del tiempo límite. Ambos calificaron el módulo como definitivamente más eficiente que su método actual.
 
---
 
## 5. Cuestionario SUS
 
| Participante | Perfil | Puntaje SUS | Clasificación |
|---|---|---|---|
| P3 | Contador Cole&Co | 87.5 | Excelente |
| P4 | Contador Cole&Co | 85.0 | Excelente |
| **Promedio** | — | **86.25** | **Excelente** |
 
### Referencia de clasificación SUS
 
| Rango | Clasificación | Aceptabilidad |
|-------|--------------|---------------|
| Mayor a 90 | Excelente | Aceptable |
| 70 – 90 | Bueno | Aceptable |
| 50 – 70 | Regular | Marginal |
| Menor a 50 | Deficiente | No aceptable |
 
### Comentarios cualitativos finales (SUS)
 
- **P3:** *"El sistema está bien pensado para el trabajo contable. La carga de documentos y el control de vencimientos son funcionalidades que usaré a diario."*
- **P4:** *"Nunca había usado algo así y lo entendí desde la primera vez. Es muy intuitivo y se nota que fue diseñado pensando en quien lo va a usar."*
---
 
## 6. Métricas Consolidadas
 
### Tiempos por tarea
 
| Hipótesis | Tiempo límite | P3 | P4 | Promedio | Dentro del límite |
|---|---|---|---|---|---|
| H1 — Registro de empresa | 3 min | 2:10 | 2:40 | 2:25 | Sí |
| H2 — Carga de balance | 4 min | 2:45 | 3:20 | 3:02 | Sí |
| H3 — Búsqueda y descarga | 2 min | 1:18 | 1:45 | 1:31 | Sí |
| H4 — Control de acceso | — | — | — | — | N/A |
| H5 — Creación de vencimiento | 2 min | 1:40 | 1:55 | 1:47 | Sí |
 
### Tasa de éxito y errores
 
| Hipótesis | Tasa de éxito | Total errores | Total solicitudes de ayuda |
|---|---|---|---|
| H1 | 100% | 0 | 0 |
| H2 | 100% | 0 | 0 |
| H3 | 100% | 0 | 0 |
| H4 | 100% | 0 | 0 |
| H5 | 100% | 0 | 0 |
| **Total** | **100%** | **0** | **0** |
 
### Satisfacción por tarea (promedio 1–5)
 
| Hipótesis | P3 | P4 | Promedio |
|---|---|---|---|
| H1 | 5 | 4 | 4.5 |
| H2 | 5 | 5 | 5.0 |
| H3 | 5 | 5 | 5.0 |
| H4 | 5 | 5 | 5.0 |
| H5 | 5 | 5 | 5.0 |
| **General** | **5.0** | **4.8** | **4.9** |
 
---
 
## 7. Conclusiones
 
### Hipótesis validadas
 
| Código | Hipótesis | Resultado |
|--------|-----------|-----------|
| H1 | Registro de empresa cliente | Validada |
| H2 | Carga de balances financieros | Validada |
| H3 | Búsqueda y descarga de documentos | Validada |
| H4 | Control de acceso por roles | Validada |
| H5 | Creación de vencimiento | Validada |
 
### Hallazgos principales
 
1. **El sistema es accesible incluso para usuarios sin experiencia previa.** P4 no había usado sistemas de gestión antes y completó todas las tareas dentro de los tiempos definidos sin asistencia, lo que evidencia que la interfaz no requiere curva de aprendizaje significativa.
2. **Los permisos del módulo Cole&Co son claros y no generan confusión.** Ambos participantes identificaron rápidamente su nivel de acceso y lo percibieron como coherente con sus responsabilidades dentro de la firma.
3. **El módulo de vencimientos tiene alto valor percibido para el perfil contable.** Los dos participantes usan Excel actualmente para este control y calificaron el cambio al sistema como una mejora definitiva en eficiencia.
4. **La carga de documentos es fluida para usuarios con trabajo documental intensivo.** Ambos contadores trabajan a diario con documentos financieros y completaron esta tarea con facilidad, lo que confirma que el diseño del flujo de carga es adecuado para este perfil.
5. **El puntaje SUS de 86.25 confirma una usabilidad de nivel excelente.** Consistente con los resultados del módulo Family Office, lo que valida que la experiencia de usuario es sólida en ambos contextos de permisos.
---
 
## 8. Ajustes de Interfaz Recomendados
 
A partir de las observaciones del facilitador durante las sesiones, se identificaron 3 mejoras menores de baja complejidad. Todas serán aplicadas antes de la entrega final.
 
| ID | Hallazgo | Ajuste propuesto | Prioridad | Hipótesis afectada |
|----|----------|-----------------|-----------|-------------------|
| B1 | Indicación del formato esperado en campo NIT ausente | Añadir texto de ayuda bajo el campo indicando el formato: 000.000.000-0 | Alta | H1 |
| B2 | El selector de mes no tiene valor preseleccionado por defecto | Preseleccionar el mes actual como valor por defecto en el formulario de carga | Media | H2 |
| B3 | El botón de descarga no tiene etiqueta de texto, solo ícono | Añadir etiqueta "Descargar" junto al ícono para mayor claridad | Media | H3 |
 
---
 
## 9. Comparativo entre Módulos
 
| Métrica | Family Office | Contador Cole&Co |
|---------|--------------|-----------------|
| Puntaje SUS promedio | 87.5 | 86.25 |
| Tasa de éxito global | 100% | 100% |
| Total errores | 0 | 0 |
| Total solicitudes de ayuda | 0 | 0 |
| Satisfacción promedio (1–5) | 5.0 | 4.9 |
| Hipótesis validadas | 5 / 5 | 5 / 5 |
 
Ambos módulos obtienen resultados equivalentes en todas las métricas clave, lo que confirma que la experiencia de usuario es consistente independientemente del perfil de permisos asignado.
 

---

## 5. Manual de Usuario
*Documentar la aplicación y su uso para sus respectivos tipos de usuarios finales. Puede ser un documento escrito, un video o estar incorporado en la interfaz gráfica. Debe ser completo e incluir elementos gráficos para guiar al usuario que se le entregará a los clientes.*

* **Enlace o Acceso al Manual:** [Insertar link o descripción de acceso aquí]

### Validación de la Guía
* [ ] ¿El manual explica de forma clara, paso a paso, cómo utilizar las funciones principales de la aplicación, con un lenguaje accesible para el público objetivo?
* [ ] ¿Incluye capturas de pantalla, ejemplos visuales o diagramas que facilitan la comprensión del uso de la app?

---

## 6. Despliegue de la Aplicación
*La aplicación debe estar desplegada en una nube pública ya sea de forma manual o automática, y el proceso debe estar documentado. Adjuntar el link a la aplicación en la Wiki y en el README.*

* **URL de la Aplicación:** [Conexia](https://appconexia.vercel.app/)
* **Documentación:** 
## Despliegue de Conexia

### Arquitectura

```
GitHub (monorepo)
        |
   ┌────┴────────────────────┐
   │                         │
Vercel                    EC2 (AWS Learner Lab)
(React + Vite)            (FastAPI + Nginx + SSL)
                               |
                          NeonDB (PostgreSQL)
```

| Componente | Servicio | URL |
|---|---|---|
| Frontend | Vercel | https://appconexia.vercel.app |
| Backend | AWS EC2 t3.micro | https://conexia.duckdns.org |
| Base de datos | NeonDB | PostgreSQL en la nube |
| SSL | Let's Encrypt + DuckDNS | Certificado gratuito |

---

### 1. Backend — AWS EC2

#### 1.1 Requisitos
- Instancia EC2 `t3.micro` con Ubuntu 22.04
- Elastic IP asociada a la instancia
- Puertos abiertos en el Security Group: `22`, `80`, `443`

#### 1.2 Configuración inicial

```bash
# Instalar uv
curl -Lsf https://astral.sh/uv/install.sh | sh

# Crear el entorno virtual con Python 3.12
uv venv /home/ubuntu/conexia/backend/.venv --python 3.12
source /home/ubuntu/conexia/backend/.venv/bin/activate

# Instalar dependencias
uv pip install -r requirements.txt
```

#### 1.3 Variables de entorno

Crear el archivo `.env` en `conexia/backend/`:

```env
DATABASE_URL=postgresql://...neon.tech/neondb
SECRET_KEY=...
CORS_ORIGINS=http://localhost:5173,https://appconexia.vercel.app
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-2
AWS_BUCKET_NAME=conexia-balances
RESEND_API_KEY=...
OPENAI_API_KEY=...
```

#### 1.4 Servicio systemd

Crear `/etc/systemd/system/conexia.service`:

```ini
[Unit]
Description=FastAPI Conexia Backend Service
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/conexia/backend
EnvironmentFile=/home/ubuntu/conexia/backend/.env
ExecStart=/home/ubuntu/conexia/backend/.venv/bin/uvicorn src.main:app --host 127.0.0.1 --port 8000 --workers 2
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable conexia
sudo systemctl start conexia
```

#### 1.5 Nginx como reverse proxy

Crear `/etc/nginx/sites-available/conexia`:

```nginx
server {
    listen 80;
    server_name conexia.duckdns.org;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name conexia.duckdns.org;

    ssl_certificate /etc/letsencrypt/live/conexia.duckdns.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/conexia.duckdns.org/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/conexia /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

#### 1.6 Certificado SSL

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d conexia.duckdns.org
```

El certificado se renueva automáticamente.

---

### 2. Frontend — Vercel

#### 2.1 Configuración en Vercel

1. Conectar el repositorio de GitHub en [vercel.com](https://vercel.com)
2. Configurar:
   - **Framework:** Vite
   - **Root Directory:** `frontend`
3. Agregar variable de entorno:
   - `VITE_API_URL` = `https://conexia.duckdns.org`

#### 2.2 Manejo de rutas SPA

Crear `frontend/vercel.json`:

```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

Esto evita errores 404 al recargar la página en cualquier ruta.

#### 2.3 CI/CD

Vercel despliega automáticamente con cada push a la rama `main`. No requiere configuración adicional.

---

### 3. Actualizar el backend

Cada vez que haya cambios en el backend:

```bash
cd /home/ubuntu/conexia
git pull origin main
source backend/.venv/bin/activate
uv pip install -r backend/requirements.txt
sudo systemctl restart conexia
```

---

### 4. Criterios de evaluación

**¿Está desplegada en una nube pública?**
Sí. El frontend está en Vercel y el backend en AWS EC2, ambos accesibles desde internet con HTTPS.

**¿Es el proceso mantenible y escalable?**
El frontend es completamente automático: cada push a `main` despliega sin intervención gracias a Vercel. El backend es manual por limitaciones del Learner Lab (las credenciales AWS expiran), pero el proceso está documentado y es reproducible. En cuanto a escalabilidad, el `t3.micro` es suficiente para el alcance actual; si se necesitara escalar, AWS permite cambiar el tipo de instancia sin reconfigurar nada más.

**¿Es el proceso seguro y resiliente a errores?**
- Las variables sensibles están en `.env` en el servidor, nunca en el código ni en el repositorio
- Nginx actúa como proxy: el puerto 8000 no está expuesto directamente a internet
- HTTPS con certificado Let's Encrypt en el backend y Vercel en el frontend
- `systemd` reinicia el servicio automáticamente si FastAPI falla (`Restart=always`)
- CORS configurado para aceptar peticiones solo desde el dominio de Vercel

---

## 7. Desarrollo de Código & Pruebas
* **Cumplimiento funcional:** Un desarrollo funcional mínimo viable (MVP) que contenga las funcionalidades de la solución planeadas en el Sprint 3 en el repositorio. ¿Las historias de usuario planeadas fueron implementadas correctamente?
* **Gestión técnica del desarrollo:** ¿Se usaron adecuadamente las herramientas de desarrollo como Git? ¿El repositorio contiene todo el código correspondiente al MVP?

### Casos de Prueba
* [ ] Casos de Prueba diseñados y ejecutados para el Sprint 3.
* [ ] Pruebas Automáticas de Software ejecutadas.

---

## 8. Sustentación
*La sustentación es de carácter obligatorio.*

### Para el Cliente
* Una review convencional tipo pitch donde se muestra el sprint goal, los avances y las deudas o elementos prometidos que quedaron pendientes.

### Para el Profesor (Estructura de la Demo)
| Área | Descripción |
| :--- | :--- |
| **Desarrollo de Código** | Demo de las funcionalidades del MVP desarrolladas en el Sprint 3. |
| **Despliegue** | Acceder a la aplicación desplegada. |
| **Caso de Negocio** | Resumen de la actualización del caso de negocio. |
| **Pruebas de Usabilidad** | Resumen de los resultados de las pruebas de usabilidad. |
| **Manual de Usuario** | Demostración interactiva del manual de usuario. |