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

# Diseño de casos de Pruebas Funcionales

## Casos de Pruebas (CP)

* **Casos de Pruebas**
    * Las historias de usuario (*HU*) del Sprint 1 tienen criterios de aceptación y CP funcional asociados en la herramienta de gestión de proyectos.
    * Los CP se insertan asociados a las historias de usuario y a sus criterios de aceptación.
    * Los criterios de aceptación se redactan de forma similar al siguiente ejemplo: *"Dada la situación xxxxx, cuándo se produce el xxxxx acontecimiento debe pasar xxxxx"*.

* **Ejecución de Pruebas y Reporte de Errores**
    * ¿Hay alguna evidencia de que los casos de prueba diseñados se hayan ejecutado?
    * ¿Hay reporte de errores? Los errores deben verse reflejados como bugs en la herramienta de gestión de proyectos en caso de encontrar alguno al ejecutar los casos de prueba, cuya ejecución debe estar igualmente documentada.

* **Conexión HU-CP-Errores**
    * ¿Se evidencia conexión lógica entre historia de usuario, caso de prueba y reporte de error?
    * Los casos de prueba deben de estar asociados a los requisitos, y no probar cualquier cosa solo por probar.

---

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
