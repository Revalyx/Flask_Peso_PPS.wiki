# Informe de Pruebas de Sistema – Flask_Peso_PPS

## 1. Información General

| Campo | Detalle |
|-------|---------|
| **Proyecto** | Flask_Peso_PPS |
| **Fecha** | Diciembre 2025 |
| **Tipo de pruebas** | Pruebas de Sistema (Backend + Flujo de Usuario) |
| **Entorno** | Desarrollo local |
| **Tecnologías** | Python 3, Flask, SQLite |
| **Herramientas** | pytest, Flask test_client, SQLite3 |

---

## 2. Objetivo de las Pruebas de Sistema

Estas pruebas verifican que la aplicación funcione como un sistema integrado, validando:

- El correcto funcionamiento de la autenticación.
- El almacenamiento persistente de los registros de peso.
- La visualización correcta del historial.
- La protección adecuada de rutas privadas.

Este informe documenta únicamente las funcionalidades realmente implementadas.

---

## 3. Alcance de las Pruebas

### 3.1 Funcionalidades Cubiertas

| Funcionalidad | Evidencia | Estado |
|---------------|-----------|--------|
| Registro de usuario | test_register_user / test_insert_user | ✔ |
| Login correcto | test_home_with_login | ✔ |
| Protección de la ruta raíz | test_home_requires_login | ✔ |
| Registro de peso autenticado | test_register_peso_when_logged / test_insert_registro | ✔ |
| Prevención de registro sin sesión | test_register_peso_requires_login | ✔ |
| Historial en dashboard | test_historial_in_home | ✔ |
| Persistencia en SQLite | Todos los tests | ✔ |

### 3.2 Funcionalidades No Implementadas

| Funcionalidad | Estado |
|---------------|--------|
| Recuperación de contraseña | ❌ |
| Edición y eliminación de registros | ❌ |
| Edición de perfil | ❌ |
| Validaciones avanzadas | ❌ |
| Validación estricta de fecha | ❌ |
| Control de duplicados | ❌ |
| CSRF Token | ❌ |
| Protección XSS | ❌ |
| Cookies seguras | ❌ |
| Responsive móvil | ❌ |
| Tests E2E (Selenium / Playwright) | ❌ |

---

## 4. Metodología

### 4.1 Reseteo Automático de la Base de Datos

Cada test elimina la base de datos existente y crea una nueva desde cero mediante `init_db`, garantizando:

- Estado completamente limpio.
- Ausencia de datos residuales entre ejecuciones.
- Consistencia en los resultados.

### 4.2 Método de Prueba

Las pruebas utilizan:

- Flask test_client para simular peticiones HTTP reales.
- Inserciones directas en SQLite para validar modelos.
- Consultas SQL para verificar persistencia y exactitud.

### 4.3 Criterios de Aceptación

Un test se considera **PASS** cuando:

- Devuelve el código HTTP esperado.
- Inserta datos correctamente.
- Recupera datos correctamente.
- Muestra la información esperada en la plantilla.
- Bloquea rutas privadas cuando no hay sesión.

---

# 5. Casos de Prueba

## TC-001 – Protección de la ruta “/” sin sesión
**Test:** test_home_requires_login  
**Resultado:** ✔ PASS  
**Detalle:** Código 302 con redirección a /login

---

## TC-002 – Acceso al dashboard con sesión activa
**Test:** test_home_with_login  
**Resultado:** ✔ PASS  
**Detalle:** Respuesta 200 OK y visualización de “Peso”

---

## TC-003 – Registro de usuario
**Test:** test_register_user  
**Resultado:** ✔ PASS  
**Detalle:** Email y altura correctamente almacenados

---

## TC-004 – Intento de registrar peso sin sesión
**Test:** test_register_peso_requires_login  
**Resultado:** ✔ PASS  
**Detalle:** Redirección obligatoria a /login

---

## TC-005 – Registro de peso con sesión activa
**Test:** test_register_peso_when_logged  
**Resultado:** ✔ PASS  
**Detalle:** Registro de peso 85 kg con fecha 2025-11-22

---

## TC-006 – Historial mostrado en dashboard
**Test:** test_historial_in_home  
**Resultado:** ✔ PASS  
**Detalle:** Visualización de 90 kg con fecha 2025-11-23

---

## TC-007 – Comportamiento del método Usuario.registrar()
**Test:** test_insert_user  
**Resultado:** ✔ PASS  
**Detalle:** user_id = 1, email y altura correctos

---

## TC-008 – Comportamiento del método RegistroPeso.crear()
**Test:** test_insert_registro  
**Resultado:** ✔ PASS  
**Detalle:** Peso, fecha y user_id almacenados correctamente

---

# 6. Resultados Globales

| Total tests | PASS | FAIL | Bloqueados | Éxito |
|-------------|------|------|------------|--------|
| **8** | **8** | **0** | **0** | **100%** |

---

# 7. Defectos Identificados

## Defectos Menores

- No se validan fechas futuras.  
- No hay validación de rango de peso.  
- Falta feedback visual tras registrar peso.  
- Mensajes de error poco descriptivos.  
- Ausencia de sanitización XSS.  
- No existe token CSRF.  
- Cookies sin atributos de seguridad.  

## Defectos Medios

- Falta edición/eliminación de registros.  
- No existe edición de perfil.  
- No se validan duplicados por fecha.  

## Defectos Críticos

- Ninguno detectado.

---

# 8. Conclusiones

La aplicación:

- Supera el 100% de las pruebas implementadas.  
- Maneja usuarios y pesos correctamente.  
- Protege rutas privadas de forma adecuada.  
- Muestra el historial sin fallos.  
- Persiste datos correctamente en SQLite.  

El sistema es estable dentro de su alcance actual.

---

# 9. Estado Final

| Evaluación | Estado |
|-----------|--------|
| **MVP funcional** | ✔ Aprobado |
| **Listo para producción real** | ❌ No |


