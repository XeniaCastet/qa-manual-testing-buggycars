# BUG-03 — Error en la lógica de paginación (contador supera el total de páginas)

## Resumen
El sistema permite avanzar en la paginación más allá del número total de páginas disponibles.

Durante la navegación en la sección de ranking, el contador de páginas muestra estados imposibles como "page 9 of 5", lo que indica que la página actual supera el número total de páginas existentes.

Esto sugiere un error en la lógica de control de paginación o en la validación del límite máximo de páginas.

---

## Entorno
Aplicación: BuggyCars Rating  
URL: https://buggy.justtestit.org  
Navegador: Google Chrome  
Dispositivo: Desktop  

---

## Pasos para reproducir

1. Acceder a la sección de ranking de vehículos.
2. Desplazarse hasta la parte inferior de la tabla donde se encuentra el sistema de paginación.
3. Pulsar repetidamente el botón de avanzar página (»).
4. Observar el contador de páginas.

---

## Resultado actual

El contador de páginas continúa aumentando incluso cuando se ha superado el número total de páginas disponibles.

Ejemplo observado:

page 9 of 5

Esto genera un estado imposible en la interfaz.

---

## Resultado esperado

El sistema no debería permitir navegar más allá de la última página disponible.

El contador debería detenerse en la última página válida.

Ejemplo esperado:

page 5 of 5

---

## Severidad
Major

El error genera información incorrecta en la interfaz y rompe la lógica de navegación de resultados.

---

## Prioridad
Medium

No bloquea el uso del sistema, pero afecta a la consistencia de los datos mostrados al usuario.

---

## Evidencias

- BUG-03_pagination_page_9_of_5.png
- BUG-03_jira_bug_report.png

Las capturas muestran el contador de paginación indicando un estado imposible.