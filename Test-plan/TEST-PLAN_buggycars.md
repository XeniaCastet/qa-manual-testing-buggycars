# Test Plan — BuggyCars Rating

## 1. Introducción

Este documento describe la estrategia de pruebas aplicada a la aplicación **BuggyCars Rating**.

El objetivo de las pruebas es identificar defectos en funcionalidades clave de la aplicación, evaluar la estabilidad del sistema y verificar el correcto funcionamiento de la interfaz de usuario.

Las pruebas se han realizado mediante testing manual utilizando diferentes técnicas de validación y análisis.

---

## 2. Alcance de las pruebas

Las pruebas se han centrado en las funcionalidades principales de la aplicación:

- Registro de usuarios
- Inicio de sesión
- Navegación por la aplicación
- Sistema de votación de vehículos
- Sistema de ranking
- Paginación de resultados
- Análisis de rendimiento de la página principal

---

## 3. Objetivos de las pruebas

Los objetivos principales del proceso de testing fueron:

- Detectar defectos en la interfaz de usuario (UI).
- Verificar el correcto funcionamiento de las funcionalidades principales.
- Identificar errores de validación de datos.
- Analizar posibles problemas de lógica en la aplicación.
- Evaluar el rendimiento de la página principal utilizando Lighthouse.
- Documentar los defectos encontrados utilizando Jira.

---

## 4. Tipos de pruebas realizadas

Durante el proceso de testing se realizaron los siguientes tipos de pruebas:

**Pruebas funcionales**

Verificación del funcionamiento correcto de las funcionalidades principales del sistema.

**Pruebas de interfaz de usuario (UI Testing)**

Validación del comportamiento de los elementos visuales y navegación.

**Pruebas de validación de datos**

Comprobación de los mensajes de error y validaciones en formularios.

**Pruebas de lógica de aplicación**

Detección de comportamientos incorrectos en funcionalidades como la paginación.

**Análisis de red**

Uso de herramientas de desarrollador del navegador para analizar peticiones HTTP y posibles errores (ejemplo: error 400).

**Pruebas de rendimiento**

Evaluación de la página principal mediante Lighthouse para medir métricas de rendimiento.

---

## 5. Herramientas utilizadas

Durante el proceso de testing se utilizaron las siguientes herramientas:

- **TestRail** → gestión de casos de prueba
- **Jira** → gestión y reporte de defectos
- **Google Chrome DevTools** → análisis de consola y red
- **Lighthouse** → análisis de rendimiento
- **GitHub** → documentación del proyecto

---

## 6. Casos de prueba

Los casos de prueba fueron diseñados y gestionados utilizando **TestRail**.

Estos casos de prueba cubren funcionalidades como:

- Registro de usuarios
- Inicio de sesión
- Navegación entre páginas
- Votación de vehículos
- Ranking de resultados

Los resultados de ejecución de los test cases fueron registrados para identificar posibles defectos en el sistema.

---

## 7. Gestión de defectos

Los defectos encontrados durante el proceso de testing fueron documentados utilizando **Jira**.

Cada bug incluye:

- descripción del problema
- pasos para reproducir el error
- resultado actual
- resultado esperado
- evidencia visual

Ejemplos de defectos encontrados:

- Error de validación que expone un mensaje técnico del backend.
- El título de la aplicación no redirige a la página principal.
- Error en la lógica de paginación que permite estados imposibles como "page 9 of 5".

---

## 8. Riesgos identificados

Durante las pruebas se identificaron posibles riesgos:

- Manejo incorrecto de errores en formularios.
- Problemas de navegación en la interfaz.
- Inconsistencias en la lógica de paginación.
- Exposición de mensajes técnicos del backend al usuario.

Estos problemas pueden afectar a la experiencia de usuario y a la consistencia del sistema.

---

## 9. Conclusión

El proceso de testing permitió identificar varios defectos en la aplicación relacionados con validaciones, navegación y lógica de paginación.

Los defectos fueron documentados y reportados mediante Jira, incluyendo evidencias visuales y análisis técnico.

La documentación generada durante las pruebas permite comprender el comportamiento del sistema y facilita la corrección de los problemas detectados.