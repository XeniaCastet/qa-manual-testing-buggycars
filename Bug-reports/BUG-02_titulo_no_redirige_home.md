# BUG-02 — El título de la aplicación no redirige a la página principal

## Resumen
Al hacer clic en el título "Buggy Rating" ubicado en la barra superior de navegación, no se produce ninguna acción ni redirección a la página principal.

En la mayoría de aplicaciones web, el logo o el título del sistema permite regresar a la página principal (Home). Este comportamiento es un patrón estándar de navegación.

Actualmente el título no responde al clic, lo que genera una inconsistencia en la navegación de la aplicación.

---

## Entorno
Aplicación: BuggyCars Rating  
URL: https://buggy.justtestit.org  
Navegador: Google Chrome  
Dispositivo: Desktop  

---

## Pasos para reproducir

1. Acceder a cualquier página de la aplicación BuggyCars.
2. Localizar el título **"Buggy Rating"** en la barra superior.
3. Hacer clic sobre el título.

---

## Resultado actual

No ocurre ninguna acción al hacer clic en el título.  
El usuario permanece en la página actual.

---

## Resultado esperado

Al hacer clic en el título **"Buggy Rating"**, el sistema debería redirigir al usuario a la página principal de la aplicación.

---

## Severidad
Minor

No bloquea funcionalidades principales, pero afecta a la navegación y a la experiencia de usuario.

---

## Prioridad
Medium

Se recomienda corregirlo para mantener consistencia en la navegación del sistema.

---

## Evidencias

- BUG-02_navigation_title_not_redirecting.png

La captura muestra el título de la aplicación que no produce ninguna redirección al hacer clic.