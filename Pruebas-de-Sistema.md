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

Estas pruebas verifican que la aplicación:

- Funciona correctamente como un sistema integrado.
- Aplica la autenticación correctamente.
- Registra datos de peso y los guarda en SQLite.
- Muestra el historial correctamente.
- Protege rutas privadas frente a accesos no autorizados.

Este informe refleja únicamente lo que está implementado realmente en el repositorio.

---

## 3. Alcance de las Pruebas

### 3.1 Funcionalidades Cubiertas

| Funcionalidad | Evidencia | Estado |
|---------------|-----------|--------|
| Registro de usuario | test_register_user / test_insert_user | ✔️ |
| Login correcto | test_home_with_login | ✔️ |
| Protección de "/" | test_home_requires_login | ✔️ |
| Registro de peso | test_register_peso_when_logged / test_insert_registro | ✔️ |
| Prevención de registro sin sesión | test_register_peso_requires_login | ✔️ |
| Visualización del historial | test_historial_in_home | ✔️ |
| Persistencia en SQLite | Todos los tests | ✔️ |

### 3.2 Funcionalidades NO implementadas

| Funcionalidad | Estado |
|---------------|--------|
| Recuperación de contraseña | ❌ |
| Editar registros | ❌ |
| Eliminar registros | ❌ |
| Editar perfil | ❌ |
| Validaciones avanzadas | ❌ |
| Validación estricta de fechas | ❌ |
| Validación de duplicados | ❌ |
| CSRF Token | ❌ |
| Protección XSS | ❌ |
| Cookies seguras | ❌ |
| Interfaz responsive móvil | ❌ |
| Tests E2E con Selenium/Playwright | ❌ |

---

## 4. Metodología de Ejecución

### 4.1 Limpieza de base de datos automática

Todos los tests comienzan con:

```python
if DB_PATH.exists():
    os.remove(DB_PATH)
init_db()
---
```
## 4.1 Garantías del Reseteo de Base de Datos

Esto garantiza:

- Base limpia en cada test  
- Sin datos residuales  
- Resultados consistentes  

---

## 4.2 Método de Prueba

Se utilizan:

- `app.test_client()` para simular peticiones HTTP reales  
- Inserciones directas en SQLite  
- Consultas SQL para verificar persistencia y exactitud  

---

## 4.3 Criterios de Aceptación

Un test se considera **PASS** cuando:

- Devuelve el código HTTP esperado  
- Inserta datos correctamente  
- Recupera datos correctos  
- Muestra los datos esperados en la plantilla  
- Bloquea acceso a rutas privadas cuando no hay sesión  

---

# 5. Casos de Prueba Ejecutados

A continuación se listan **TODOS** los casos ejecutados según los archivos de test.

---

## **TC-001 – Protección de la ruta “/” sin sesión**

**Test:** `test_home_requires_login`  
**Resultado:** ✔ PASS  
**Comportamiento:**

- `/` devuelve **302**  
- Redirige a `/login`  

---

## **TC-002 – Acceso al dashboard con sesión activa**

**Test:** `test_home_with_login`  
**Resultado:** ✔ PASS  
**Comportamiento:**

- Responde **200 OK**  
- El HTML contiene la palabra **"Peso"**  

---

## **TC-003 – Registro de usuario**

**Test:** `test_register_user`  
**Resultado:** ✔ PASS  
**Comportamiento:**

- Inserta email y altura correctamente  
- Usuario presente en la BD  

---

## **TC-004 – Registrar peso SIN sesión**

**Test:** `test_register_peso_requires_login`  
**Resultado:** ✔ PASS  
**Comportamiento:**

- POST a `/registro` → redirección a `/login`  

---

## **TC-005 – Registrar peso CON sesión**

**Test:** `test_register_peso_when_logged`  
**Resultado:** ✔ PASS  
**Comportamiento:**

- Peso insertado: **85 kg**  
- Fecha insertada: **2025-11-22**  
- Registro insertado correctamente  

---

## **TC-006 – Historial en dashboard**

**Test:** `test_historial_in_home`  
**Resultado:** ✔ PASS  
**Comportamiento:**

- Inserción manual en BD  
- Dashboard muestra **90** y **2025-11-23**  

---

## **TC-007 – Modelo Usuario.registrar()**

**Test:** `test_insert_user`  
**Resultado:** ✔ PASS  
**Comportamiento:**

- `user_id = 1`  
- Email correcto  
- Altura correcta  

---

## **TC-008 – Modelo RegistroPeso.crear()**

**Test:** `test_insert_registro`  
**Resultado:** ✔ PASS  
**Comportamiento:**

- Peso correcto  
- Fecha correcta  
- `user_id` correcto  

---

# 6. Resultados Globales

| Total tests | PASS | FAIL | Bloqueados | Éxito |
|-------------|------|------|------------|--------|
| **8** | **8** | **0** | **0** | **100%** |

---

# 7. Defectos Reales Identificados

## Defectos Menores

- No hay validación de fechas futuras  
- No se validan rangos de peso (negativo, cero, etc.)  
- Sin feedback visual tras registrar peso  
- Mensajes de error básicos  
- No hay sanitización XSS  
- Sin tokens CSRF  
- Cookies no configuradas como seguras  

---

## Defectos Medios

- No existen funciones para editar o eliminar registros  
- No existe edición del perfil  
- No hay validación de duplicidad de fechas por usuario  

---

## Defectos Críticos

- Ninguno detectado  
- La aplicación es estable dentro del flujo implementado  

---

# 8. Conclusiones

La aplicación Flask_Peso_PPS:

- Supera el **100%** de las pruebas de sistema implementadas  
- Registra usuarios y pesos correctamente  
- Protege rutas privadas de forma adecuada  
- Muestra el historial sin errores  
- Persiste datos correctamente en SQLite  

---

# Estado actual

| Evaluación | Estado |
|-----------|--------|
| **MVP funcional** | ✔ APROBADO |
| **Listo para producción real** | ❌ NO (faltan medidas de seguridad y validaciones) |

---

# 9. Estado Final

# ✔ APTO COMO MVP  
# ⚠ NO APTO PARA PRODUCCIÓN REAL
