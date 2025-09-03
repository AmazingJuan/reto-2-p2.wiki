# 🔎 Calidad del Software  

En esta página se documentan todos los aspectos relacionados con la **calidad del software** del proyecto, incluyendo estándares de nombramiento, análisis estático, estrategias de Git, pipelines de CI y seguridad.  

---

## ✨ Estándares de Nombramiento  

**🎯 Objetivo:** Mantener consistencia y claridad en nombres de variables, funciones, clases y archivos.  

- **Estándar seguido:**  
  - **PHP:** [PSR](https://www.php-fig.org/psr/)  
  - **JavaScript (React):** [Airbnb JavaScript Style](https://github.com/airbnb/javascript)  

- **Justificación de la elección:**  
  - **PHP (PSR):** Garantiza convenciones consistentes de nombramiento, organización y formato, facilitando la lectura por cualquier desarrollador. Incluye buenas prácticas como namespaces y autoloading, asegurando compatibilidad con frameworks (Laravel, Symfony). Laravel además ofrece **Pint**, que corrige el estilo automáticamente.  
  - **JavaScript (Airbnb Style):** Define reglas claras para variables, componentes, hooks y props. Integrado con **ESLint** y **Prettier**, detecta y corrige errores de estilo de forma automática, promoviendo prácticas profesionales y consistentes en todo el equipo.  

---

## 🔍 Análisis Estático de Código  

**🎯 Objetivo:** Detectar errores, inconsistencias y problemas de estilo antes de ejecutar el código.  

- **Herramientas usadas:**  
  - **PHP:** [PHP Intelephense](https://intelephense.com/)  
  - **JavaScript/React:** [ESLint (preset Airbnb)](https://eslint.org/)  

- **Configuración aplicada:**  
  - ESLint integrado con **Airbnb + Prettier** para consistencia.  
  - Intelephense configurado en entornos de desarrollo con autocompletado inteligente.  

- **Justificación:**  
  - **ESLint:** Estándar de facto en JavaScript. Detecta errores de sintaxis y malas prácticas; con Prettier asegura un formato uniforme.  
  - **Intelephense:** Ligero, rápido y con soporte nativo para Laravel. Ayuda a prevenir errores comunes (tipos, clases inexistentes) de forma inmediata.  

---