# QA Manual Testing Project — BuggyCars Rating

## Descripción del proyecto

Este proyecto muestra un proceso completo de **testing manual** aplicado a la aplicación web **BuggyCars Rating**.

El objetivo del proyecto es simular el trabajo de un QA tester identificando defectos, documentando bugs y organizando evidencias utilizando herramientas habituales en entornos de testing.

Durante el proceso se diseñaron test cases, se ejecutaron pruebas funcionales y se reportaron defectos encontrados en el sistema.

---

## Objetivos del testing

Los objetivos principales del proyecto fueron:

- Verificar el correcto funcionamiento de las funcionalidades principales.
- Detectar errores en la interfaz de usuario (UI).
- Identificar problemas de validación de datos.
- Analizar posibles errores de lógica en la aplicación.
- Documentar los defectos encontrados.
- Organizar evidencias del proceso de testing.

---

## Funcionalidades probadas

Las pruebas se centraron en las siguientes áreas de la aplicación:

- Registro de usuarios
- Inicio de sesión
- Navegación por la aplicación
- Sistema de votación de vehículos
- Ranking de resultados
- Paginación
- Rendimiento de la página principal

---

## Herramientas utilizadas

Durante el proceso de testing se utilizaron las siguientes herramientas:

- **TestRail** — diseño y ejecución de test cases
- **Jira** — reporte y gestión de bugs
- **Google Chrome DevTools** — análisis de consola y red
- **Lighthouse** — análisis de rendimiento
- **GitHub** — documentación del proyecto

---

## Defectos encontrados

Durante el proceso de testing se identificaron tres defectos principales:

**BUG-01 — Error de validación de contraseña**

El sistema muestra un mensaje técnico del backend cuando la contraseña no cumple el formato requerido durante el registro.

---

**BUG-02 — El título de la aplicación no redirige a la página principal**

El título "Buggy Rating" en la barra superior no redirige al usuario a la página principal al hacer clic.

---

**BUG-03 — Error en la lógica de paginación**

El sistema permite navegar más allá del número total de páginas disponibles mostrando estados imposibles como "page 9 of 5".

---

## Estructura del proyecto

El proyecto está organizado de la siguiente manera:
QA-Manual-Portfolio
│
├── Bug-reports
├── Evidence
├── Test-plan
├── Test-summary
├── Test-cases
├── Performance-Analysis
│
└── README.md


## Resultados del testing

El proceso de testing permitió identificar defectos relacionados con:

- validación de datos
- navegación de la interfaz
- lógica de paginación

Los bugs encontrados fueron documentados utilizando Jira y acompañados de evidencias técnicas obtenidas durante las pruebas.

---

## Conclusión

Este proyecto muestra un flujo completo de trabajo de **QA Manual Testing**, incluyendo:

- planificación de pruebas
- diseño de test cases
- ejecución de pruebas
- reporte de bugs
- documentación del proceso de testing

La documentación generada permite entender el comportamiento del sistema y facilita la identificación de problemas dentro de la aplicación.
