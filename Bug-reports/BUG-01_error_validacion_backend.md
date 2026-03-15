# BUG-01 — Error de validación de contraseña expone mensaje técnico del backend

## Resumen
Durante el registro de un nuevo usuario, cuando la contraseña no cumple el formato requerido, el sistema muestra un mensaje técnico del backend en lugar de un mensaje de validación comprensible para el usuario.

El error mostrado incluye información interna del sistema como:
"InvalidParameterException: Value at 'password' failed to satisfy constraint".

Esto expone detalles técnicos que no deberían ser visibles para el usuario final.

---

## Entorno
Aplicación: BuggyCars Rating  
URL: https://buggy.justtestit.org  
Navegador: Google Chrome  
Dispositivo: Desktop  

---

## Pasos para reproducir

1. Acceder a la página de registro.
2. Introducir valores válidos en los campos:
   - Login
   - First Name
   - Last Name
3. Introducir una contraseña que no cumpla el formato requerido.
4. Pulsar el botón **Register**.

---

## Resultado actual

El sistema muestra un mensaje técnico del backend con información interna:

InvalidParameterException  
Value at 'password' failed to satisfy constraint.

Este mensaje no es comprensible para el usuario y expone detalles internos del sistema.

---

## Resultado esperado

El sistema debería mostrar un mensaje de validación claro y amigable para el usuario, por ejemplo:

"La contraseña no cumple los requisitos de seguridad."

El mensaje debería indicar los requisitos de contraseña sin exponer errores internos del backend.

---

## Severidad
Major

Este error afecta a la experiencia del usuario y expone información técnica interna.

---

## Prioridad
Medium

El registro sigue funcionando, pero el manejo del error no es adecuado.

---

## Evidencias

- BUG-01_backend_validation_error_UI.png  
- BUG-01_console_400_error.png  

Estas capturas muestran el error técnico visible en la interfaz y en la consola.