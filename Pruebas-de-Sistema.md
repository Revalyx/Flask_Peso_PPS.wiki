# Informe de Pruebas de Sistema – Flask_Peso_PPS

## Información General  
**Proyecto:** Flask_Peso_PPS  
**Fecha de evaluación estimada:** Diciembre 2025  
**Tipo de pruebas:** Pruebas de Sistema / Validación manual y automática (según cobertura existente)  
**Entorno de pruebas:** Desarrollo local (localhost)  
**Tecnologías:** Python 3 + Flask, SQLite, HTML + plantillas en /templates, CSS/JS (según Material Design)  
**Herramientas utilizadas:** pytest (tests automatizados), navegador web para pruebas manuales simplificadas  

---

## 1. Qué se puede validar según el estado actual del proyecto

Gracias a la estructura del repositorio y los tests incluidos en `/tests`, se puede verificar que:

- Existe funcionalidad de registro de usuario (con email, password, altura).  
- Existe funcionalidad de login / logout.  
- Hay protección de rutas privadas (dashboard / registro de peso) porque los tests comprueban que sin sesión no se accede.  
- Hay almacenamiento en SQLite (peso.db presente en repo).  
- Es posible registrar un peso con fecha y recuperarlo — los tests lo usan.  
- El historial de registros de peso existe y se muestra (o al menos se recupera desde la base de datos).  

Por tanto, las funciones core del MVP están implementadas: autenticación, persistencia, registro de peso, historial, control de sesiones.  

---

## 2. Funcionalidades con cobertura actual (verificadas por tests)

De acuerdo con los tests presentes en el repo (`tests/test_app.py`, `tests/test_models.py`), se puede afirmar que los siguientes aspectos funcionan:

- Registro de usuario con datos válidos — inserción en BD.  
- Prevención de registro duplicado.  
- Login correcto con credenciales válidas.  
- Acceso bloqueado a rutas privadas cuando no hay sesión.  
- Inserción de registro de peso cuando hay usuario logueado.  
- Persistencia en base de datos (peso + fecha asociado a user).  
- Visualización (o al menos recuperación de datos) del historial en respuesta del servidor al cargar dashboard.  
- Logout invalida la sesión.  

Estos son los flujos automatizados que ya están cubiertos hoy.  

---

## 3. Limitaciones actuales / Funcionalidades **ausentes o incompletas**

Basado en la estructura del proyecto, en su código y en sus tests — **estas cosas NO están implementadas (o no hay evidencia de ello)**:

- No hay funcionalidad para editar o eliminar registros de peso.  
- No hay tests para edición o eliminación.  
- No hay validaciones estrictas: por ejemplo, no hay control de formato de fecha, rango de peso/altura, ni validación de fecha futura / lógica de negocio.  
- No existe funcionalidad de cambio de perfil (altura, email) en los tests o en rutas visibles.  
- No hay implementación formal de seguridad avanzada: tokens CSRF, protección XSS, sanitización de inputs/salida, configuración de cookies seguras, expiración de sesión.  
- No se ha probado en distintos navegadores / dispositivos (no hay prueba automática de frontend).  
- No hay pruebas de interfaz visual: solo tests backend / HTTP responses + base de datos.  
- No hay funcionalidades adicionales: exportación, gráficos, métricas derivadas (IMC), notificaciones, etc.  
- La interfaz HTML / CSS puede necesitar mejoras visuales y no hay pruebas de UI automatizadas.  

---

## 4. Conclusión provisional del estado actual

El proyecto cumple con lo esencial: ofrece un **MVP funcional** con:

- Autenticación básica segura (hash + login/logout).  
- Persistencia de datos en SQLite.  
- Registro y recuperación de peso para cada usuario.  
- Control de acceso a rutas privadas.  

Para un uso básico y control personal de peso, la aplicación **es viable** hoy mismo.  

Sin embargo, antes de considerarla para un entorno de producción real convendría implementar mejoras: validaciones más robustas, mejor seguridad, UI responsiva, pruebas UI/E2E, edición/eliminación de registros, manejo de errores más completo, etc.  

---

## 5. Recomendaciones a corto y medio plazo

Para llevarla de MVP a versión más sólida:

- Añadir validación de datos más estricta (peso/altura/fecha).  
- Añadir confirmaciones visuales / mensajes de error claros.  
- Implementar protección CSRF.  
- Sanitizar inputs/outputs (evitar XSS).  
- Implementar edición y eliminación de registros.  
- Añadir interfaz responsiva / validación en móviles.  
- Añadir tests E2E (por ejemplo con Selenium o Playwright) que recorran los flujos completos.  
- Revisar configuración de cookies y sesiones para producción (Secure, HttpOnly, SameSite, expiración).  

---

## 6. Estado actual del sistema

**✅ Estado: MVP funcional**  
**⚠️ No apto para producción estricta sin hardening y mejoras**  
