# 🔎 Calidad del Software

En esta página se documentan todos los aspectos relacionados con la **calidad del software** del proyecto, incluyendo estándares de nombramiento, análisis estático, estrategias de Git, pipelines de CI y seguridad.

---

## 📌 Estándares de Nombramiento

**Objetivo:** Mantener consistencia y claridad en nombres de variables, funciones, clases y archivos.

- **Estándar seguido:**  
  - **PHP:** [PSR](https://www.php-fig.org/psr/)  
  - **JavaScript (React):** [Airbnb JavaScript Style](https://github.com/airbnb/javascript)  

- **Justificación de la elección:**  
  - **PHP:** El uso de **PSR** asegura que todo el código PHP siga convenciones consistentes de nombramiento, organización de archivos y formato, facilitando la lectura y comprensión del código por cualquier desarrollador del equipo. Además, PSR promueve buenas prácticas ampliamente aceptadas en la comunidad, como el uso correcto de namespaces y autoloading de clases, asegurando compatibilidad con frameworks y librerías populares como Laravel y Symfony. Laravel provee una herramienta llamada **Pint** que corrige el estilo del código automáticamente, permitiendo a los integrantes del equipo enfocarse en la lógica sin preocuparse por el estilo.  
  - **JavaScript (React):** La guía de Airbnb brinda convenciones claras para nombres de variables, componentes, hooks y props, asegurando un código legible y consistente. Al integrarla con ESLint y Prettier, se detectan y corrigen errores de estilo automáticamente, reduciendo inconsistencias y acelerando las revisiones de código. Además, al seguir una guía ampliamente adoptada, se promueve la colaboración y se alinean las prácticas del equipo con estándares profesionales globales.

Adoptar guías de estilo reconocidas permite al equipo adquirir experiencia en buenas prácticas utilizadas en proyectos profesionales.

---

## 📌 Análisis Estático de Código

**Objetivo:** Detectar errores, inconsistencias y problemas de estilo antes de ejecutar el código.

- **Herramientas usadas:**  
  - **PHP:** [PHP Intelephense](https://intelephense.com/)  
  - **JavaScript/React:** [ESLint (preset Airbnb)](https://eslint.org/) 

- **Configuración aplicada:**  
  Ambas herramientas funcionan de manera poderosa con su configuración por defecto. ESLint se integra con el preset de Airbnb para garantizar cumplimiento de estándares y consistencia de estilo.  

- **Justificación:**  
  - **ESLint:** Es la herramienta de análisis estático más utilizada en JavaScript/React, detectando errores de sintaxis, problemas de estilo y malas prácticas. Su integración con Prettier permite corrección automática de formato, manteniendo el código limpio y profesional.  
  - **PHP Intelephense:** Proporciona autocompletado inteligente y comprensión de Laravel, detecta errores de sintaxis, tipos y referencias a métodos o clases inexistentes. Su ligereza y retroalimentación inmediata facilitan el desarrollo diario y previenen errores sin necesidad de ejecutar el código.

---

## 📌 Estrategia de Git / Branching

**Objetivo:** Mantener flujo de trabajo organizado y evitar conflictos.

- **Estrategia usada:**  
  _(Ej: GitFlow, GitHub Flow, Trunk Based Development)_  

- **Justificación:**  
  _(Por qué se eligió esta estrategia)_  

- **Checklist:**  
  - [ ] Estrategia documentada y justificada en la Wiki.  
  - [ ] Cada rama tiene un propósito definido (develop, feature, hotfix, release).  

---

## 📌 Pipeline de Integración Continua (CI)

**Objetivo:** Automatizar pruebas y validaciones de calidad.

- **Herramienta usada:**  
  _(Ej: GitHub Actions, Jenkins, GitLab CI)_  

- **Funcionalidades:**  
  - Ejecución de tests automáticos.  
  - Análisis estático de código.  
  - Bloqueo de pull requests hasta pasar verificaciones y revisiones.  

- **Checklist:**  
  - [ ] Pipeline conectado al repositorio.  
  - [ ] PR bloqueados hasta pasar todas las validaciones.  
  - [ ] Notificaciones configuradas para el equipo.  

---

## 📌 Seguridad y Vulnerabilidades

**Objetivo:** Asegurar que el proyecto sea seguro y libre de vulnerabilidades conocidas.

- **Herramientas usadas:**  
  _(Ej: Snyk, Bandit, SonarQube Security)_  

- **Justificación y configuración:**  
  _(Explicar por qué se eligieron y cómo se usan)_  

- **Checklist:**  
  - [ ] Herramientas correctamente configuradas.  
  - [ ] Resultados documentados en la Wiki.  
  - [ ] Vulnerabilidades detectadas y mitigadas.  

---

## ✅ Resumen de Buenas Prácticas

1. Mantener un estándar de nombramiento consistente.  
2. Integrar análisis estático de código con configuración documentada.  
3. Aplicar una estrategia de branching clara y justificada.  
4. Implementar pipeline de CI automatizado.  
5. Revisar seguridad y vulnerabilidades periódicamente.  
6. Documentar todo en la Wiki para seguimiento y auditoría.
