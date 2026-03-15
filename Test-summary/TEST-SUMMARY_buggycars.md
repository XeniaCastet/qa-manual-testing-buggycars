# Test Summary Report — BuggyCars Rating

## 1. Introducción

Este documento resume los resultados obtenidos durante el proceso de testing manual realizado sobre la aplicación **BuggyCars Rating**.

Las pruebas se realizaron con el objetivo de verificar el funcionamiento de las funcionalidades principales del sistema, identificar defectos y evaluar el comportamiento de la aplicación desde el punto de vista del usuario.

---

## 2. Alcance de las pruebas

Las pruebas se centraron en las siguientes funcionalidades:

- Registro de usuarios
- Inicio de sesión
- Navegación por la aplicación
- Sistema de votación de vehículos
- Visualización del ranking
- Paginación de resultados
- Análisis de rendimiento de la página principal

---

## 3. Herramientas utilizadas

Durante el proceso de testing se utilizaron las siguientes herramientas:

- **TestRail** → gestión y ejecución de test cases
- **Jira** → reporte y gestión de bugs
- **Google Chrome DevTools** → análisis de consola y peticiones de red
- **Lighthouse** → análisis de rendimiento
- **GitHub** → documentación del proyecto

---

## 4. Ejecución de pruebas

Los casos de prueba fueron diseñados y ejecutados utilizando **TestRail**.

Las pruebas permitieron verificar diferentes flujos del sistema como el registro de usuarios, navegación entre páginas y sistema de votación.

Durante la ejecución se registraron los resultados de cada test case para identificar posibles defectos.

---

## 5. Defectos encontrados

Durante el proceso de testing se identificaron los siguientes defectos:

### BUG-01 — Error de validación de contraseña

Al introducir una contraseña que no cumple el formato requerido durante el registro, el sistema muestra un mensaje técnico del backend en lugar de un mensaje comprensible para el usuario.

Esto expone información interna del sistema.

---

### BUG-02 — El título de la aplicación no redirige a la página principal

Al hacer clic en el título **"Buggy Rating"** en la barra superior, no se produce ninguna redirección a la página principal, rompiendo el patrón estándar de navegación.

---

### BUG-03 — Error en la lógica de paginación

El sistema permite navegar más allá del número total de páginas disponibles.

Se observó un estado imposible en el contador de páginas como:

page 9 of 5

Esto indica un problema en la lógica de control de paginación.

---

## 6. Evidencias

Durante las pruebas se recopilaron diferentes tipos de evidencias:

- Capturas de errores en la interfaz
- Evidencias de consola y red
- Reportes de bugs en Jira
- Resultados de ejecución de test cases en TestRail
- Análisis de rendimiento mediante Lighthouse

Estas evidencias permiten documentar los defectos encontrados y facilitan su análisis.

---

## 7. Resultados del análisis de rendimiento

Se realizó un análisis de la página principal utilizando **Lighthouse** para evaluar métricas de rendimiento.

El análisis proporciona información sobre:

- Performance
- Accesibilidad
- Buenas prácticas
- SEO

Estos resultados permiten identificar posibles mejoras en la optimización del sitio.

---

## 8. Conclusión

El proceso de testing permitió identificar diferentes tipos de defectos en la aplicación relacionados con validación de datos, navegación y lógica de paginación.

Los bugs detectados fueron documentados en Jira y acompañados de evidencias técnicas obtenidas durante las pruebas.

La documentación generada proporciona una visión clara del comportamiento de la aplicación y facilita futuras mejoras del sistema.