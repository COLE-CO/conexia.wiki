# Sprint 1 - Primera Versión del Caso de Negocio

## Sección 1. Descripción del Negocio
* **Descripción del Negocio**
    * Breve descripción del negocio para el que están trabajando.
* **Misión y Visión**
    * Dirección para el negocio a largo plazo.
    * Coherencia con la solución propuesta.
    * Claridad con la propuesta de valor.

## Sección 2. Análisis del Mercado
* **Investigación de mercado**
    * Profundidad y amplitud de la investigación.
    * ¿Se muestran fuentes fiables y actualizadas?
* **Segmentación del Mercado**
    * Claridad en la segmentación del mercado.
    * ¿Se identifican segmentos específicos y sus necesidades?
* **Clientes Objetivo**
    * Comprensión profunda de los clientes objetivo.
    * ¿Se muestran insights relevantes sobre sus comportamientos y preferencias?

## Sección 3. Producto o Servicio
* **Descripción del Producto / Servicio**
    * Claridad en la descripción de características y funcionalidades.
    * ¿Se muestra cómo el producto / servicio resuelve el problema del cliente?
* **Propuesta de Valor**
    * Claridad en la propuesta de valor.
    * ¿Se destacan los beneficios clave para el cliente?

---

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
