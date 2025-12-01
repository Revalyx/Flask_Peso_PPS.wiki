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

Estas pruebas validan que la aplicación funcione como un sistema integrado y que:

- La autenticación opere correctamente.
- Los registros de peso se almacenen de forma persistente.
- El historial se muestre sin errores.
- Las rutas protegidas no permitan acceso si no hay sesión.

Este informe documenta únicamente funcionalidades realmente implementadas.

---

## 3. Alcance de las Pruebas

### 3.1 Funcionalidades Cubiertas

| Funcionalidad | Evidencia | Estado |
|---------------|-----------|--------|
| Registro de usuario | test_register_user / test_insert_user | ✔ |
| Login correcto | test_home_with_login | ✔ |
| Protección de "/" | test_home_requires_login | ✔ |
| Registro de peso autenticado | test_register_peso_when_logged / test_insert_registro | ✔ |
| Prevención sin sesión | test_register_peso_requires_login | ✔ |
| Historial en dashboard | test_historial_in_home | ✔ |
| Persistencia en SQLite | Todos los tests | ✔ |

### 3.2 No implementadas

| Funcionalidad | Estado |
|---------------|--------|
| Recuperación de contraseña | ❌ |
| Editar/eliminar registros | ❌ |
| Editar perfil | ❌ |
| Validaciones avanzadas | ❌ |
| Validación estricta de fecha | ❌ |
| Anti-duplicados | ❌ |
| CSRF Token | ❌ |
| Protección XSS | ❌ |
| Cookies seguras | ❌ |
| Responsive móvil | ❌ |
| Tests E2E (Selenium/Playwright) | ❌ |

---

## 4. Metodología

### 4.1 Reseteo automático de la BD

```
if DB_PATH.exists():
os.remove(DB_PATH)
init_db()
```


Garantiza:

- Base limpia.
- Sin residuos entre tests.
- Resultados consistentes.

---

### 4.2 Método de Prueba

- app.test_client para peticiones HTTP.
- Inserciones directas en SQLite.
- Consultas SQL para validar datos y persistencia.

---

### 4.3 Criterios de Aceptación

Un test es PASS si:

- Devuelve el HTTP esperado.
- Inserta correctamente.
- Recupera correctamente.
- La plantilla muestra lo esperado.
- Las rutas privadas bloquean acceso sin sesión.

---

# 5. Casos de Prueba

## TC-001 – Protección de “/” sin sesión
**Test:** test_home_requires_login  
**Resultado:** ✔ PASS  
**Detalle:** Código 302 → redirección a /login

---

## TC-002 – Acceso a dashboard con sesión
**Test:** test_home_with_login  
**Resultado:** ✔ PASS  
**Detalle:** 200 OK, aparece “Peso”

---

## TC-003 – Registro de usuario
**Test:** test_register_user  
**Resultado:** ✔ PASS  
**Detalle:** Email y altura insertados

---

## TC-004 – Registrar peso sin sesión
**Test:** test_register_peso_requires_login  
**Resultado:** ✔ PASS  
**Detalle:** Redirección obligatoria a /login

---

## TC-005 – Registrar peso con sesión
**Test:** test_register_peso_when_logged  
**Resultado:** ✔ PASS  
**Detalle:** Peso 85 kg, fecha 2025-11-22

---

## TC-006 – Historial en dashboard
**Test:** test_historial_in_home  
**Resultado:** ✔ PASS  
**Detalle:** Muestra 90 kg del día 2025-11-23

---

## TC-007 – Usuario.registrar()
**Test:** test_insert_user  
**Resultado:** ✔ PASS  
**Detalle:** user_id = 1, email y altura correctos

---

## TC-008 – RegistroPeso.crear()
**Test:** test_insert_registro  
**Resultado:** ✔ PASS  
**Detalle:** Peso, fecha y user_id correctos

---

# 6. Resultados Globales

| Total tests | PASS | FAIL | Bloqueados | Éxito |
|-------------|------|------|------------|--------|
| **8** | **8** | **0** | **0** | **100%** |

---

# 7. Defectos Identificados

## Menores
- Sin validación de fechas futuras.
- Sin validación de rango de peso.
- Falta feedback visual.
- Errores poco descriptivos.
- Sin sanitización XSS.
- Sin CSRF.
- Cookies no seguras.

## Medios
- Sin editar/eliminar registros.
- Sin editar perfil.
- Sin detección de duplicados por fecha.

## Críticos
- Ninguno.

---

# 8. Conclusiones

La aplicación:

- Supera el 100% de las pruebas ejecutadas.
- Maneja usuarios y pesos correctamente.
- Protege rutas privadas.
- Muestra historial sin errores.
- Persiste datos de forma estable.

---

# 9. Estado

| Evaluación | Estado |
|-----------|--------|
| **MVP funcional** | ✔ Aprobado |
| **Listo para producción real** | ❌ No |

---

# ESTADO FINAL

# ✔ APTO COMO MVP  
# ⚠ NO APTO PARA PRODUCCIÓN REAL
