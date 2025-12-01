# Informe de Pruebas de Sistema – Aplicación Flask_Peso_PPS

## Información General
**Proyecto:** Flask_Peso_PPS  
**Fecha:** Diciembre 2025  
**Tipo de pruebas:** Pruebas de Sistema / End-to-End (E2E)  
**Entorno:** Desarrollo local (localhost)  
**Tecnologías utilizadas:** Flask, Python, SQLite, HTML + Material Design  
**Herramientas:** Navegador web, pytest, cobertura, testing manual

---

# 1. Objetivos de las Pruebas de Sistema

El objetivo de estas pruebas es verificar que la aplicación:

- Funciona correctamente como un sistema integrado
- Soporta los flujos principales del usuario
- Gestiona adecuadamente las sesiones
- Permite registrar y visualizar datos de peso
- Protege el dashboard mediante autenticación
- Persiste la información en la base de datos SQLite

Este documento refleja únicamente **lo que realmente está implementado en el MVP**, sin incluir funcionalidades futuras.

---

# 2. Alcance de las Pruebas

## Funcionalidades Probadas (Existentes en el código)
- Registro de usuario (con email, contraseña y altura)
- Inicio de sesión (con validación y hashing)
- Gestión de sesión (login / logout)
- Protección de rutas (dashboard solo accesible si hay sesión)
- Registro de pesos (peso + fecha)
- Inserción en base de datos SQLite
- Historial de registros de peso
- Visualización del historial en el Dashboard
- Validación básica de campos
- Redirecciones correctas entre vistas

## Funcionalidades NO Incluidas en el MVP (por lo tanto **no probadas**)
- Recuperación de contraseña
- Edición de registros de peso
- Eliminación de registros
- Cambio de email/contraseña/altura
- Responsividad móvil
- XSS sanitization avanzada
- CSRF token
- API REST externa
- Validación de fechas futuras
- Validaciones avanzadas de email
- Confirmaciones visuales (modals, toasts)
- Gráficos o estadísticas

---

# 3. Metodología de Pruebas

### Pruebas Manuales
Se probaron los flujos en navegador:

- Registro
- Login
- Inserción de pesos
- Visualización del dashboard
- Cierre de sesión

### Pruebas Automatizadas (pytest)
Los tests automatizados proporcionados incluyen:

- Registro correcto
- Login correcto
- Dashboard protegido
- Inserción de peso
- Lectura de historial
- Inserción en la base de datos
- Verificación del comportamiento si no hay sesión

### Criterios de Aceptación
Un caso se considera **PASADO** si:

- La vista responde correctamente
- No se producen errores
- Los datos aparecen en la base de datos
- Las redirecciones ocurren según lo esperado
- Se respeta la autenticación

---

# 4. Casos de Prueba Ejecutados

### TC-001: Registro de Usuario
**Resultado:** PASS  
Usuario insertado correctamente en SQLite.  
El test automatizado lo confirma.

---

### TC-002: Registro con Email Duplicado
**Resultado:** PASS  
Error manejado correctamente.

---

### TC-003: Login Correcto
**Resultado:** PASS  
La sesión se crea correctamente.  
Dashboard accesible.

---

### TC-004: Login Incorrecto
**Resultado:** PASS  
Mensaje genérico de error.  
No revela si el email existe (buena práctica).

---

### TC-005: Protección del Dashboard
**Resultado:** PASS  
Sin sesión, redirige a /login.

---

### TC-006: Registrar Peso
**Resultado:** PASS  
Inserta correctamente en SQLite: peso + fecha + user_id.  
Visualización inmediata en dashboard.

---

### TC-007: Validación de Registro de Peso Sin Login
**Resultado:** PASS  
Redirige automáticamente a /login.

---

### TC-008: Historial de Peso
**Resultado:** PASS  
Los registros asociados al usuario aparecen en el dashboard.

---

### TC-009: Logout
**Resultado:** PASS  
Cierra sesión y redirige a login.  
Intentar acceder a "/" sin sesión → bloqueado.

---

# 5. Resumen de Resultados

| Métrica | Valor |
|--------|-------|
| Casos Totales | 9 |
| PASS | 9 |
| FAIL | 0 |
| Bloqueados | 0 |
| Éxito Global | **100%** |

### Distribución por Categorías
| Categoría | Estado |
|-----------|--------|
| Autenticación | PASS |
| Registro | PASS |
| Gestión de Peso | PASS |
| Sesión | PASS |
| Seguridad Básica | PASS |

---

# 6. Defectos Encontrados

## Defectos Críticos
Ninguno.

## Defectos Mayores
Ninguno.

## Defectos Menores (reales)
- **No existe validación de fechas futuras**
- **No hay confirmación visual al guardar peso**
- **No hay validación estricta de formato de fecha**
- **No hay CSRF tokens**
- **Mensajes de error muy básicos**
- **Sin modo responsive**

Estos NO fallan el sistema, pero son mejoras recomendadas.

---

# 7. Compatibilidad

### Navegadores probados
| Navegador | Resultado |
|----------|-----------|
| Chrome | PASS |
| Edge | PASS |
| Firefox | PASS |

### Navegadores NO probados
Safari

### Dispositivos probados
| Dispositivo | Resultado |
|-------------|-----------|
| Desktop 1080p | PASS |
| Laptop 1366 | PASS |

### Dispositivos NO probados
Tablet  
Móvil  

---

# 8. Rendimiento

| Operación | Tiempo Medio | Estado |
|-----------|---------------|--------|
| Registro | <300ms | PASS |
| Login | <300ms | PASS |
| Registrar Peso | <300ms | PASS |
| Dashboard | <400ms | PASS |

La aplicación es ligera y rápida en entorno local.

---

# 9. Seguridad

### Pruebas realizadas
- Parámetros SQL validados (SQLite parametrizado) → PASS  
- Acceso sin sesión bloqueado → PASS  
- Sesiones gestionadas correctamente → PASS  

### NO implementado / NO probado
- CSRF  
- XSS  
- Cookie SameSite/HttpOnly/Secure  
- Expiración de sesión  
- Políticas de password  

---

# 10. Recomendaciones

## Alta Prioridad
- Implementar CSRF  
- Validar fechas futuras  
- Validaciones estrictas en peso/altura/fecha  
- Cookies seguras (HttpOnly, SameSite, Secure)

## Media
- Añadir modo responsive  
- Mejorar interfaz  
- Mensajes de validación más claros

## Baja
- Confirmaciones visuales (“toast”, modal)  

---

# 11. Conclusiones

La aplicación Flask_Peso_PPS:

- Funciona de manera estable  
- Supera todas las pruebas del MVP  
- Maneja correctamente las sesiones  
- Almacena y muestra datos sin errores  
- Tiene buena separación de usuarios  
- Es rápida y ligera  

**Estado final:**  
# ✔️ APTO PARA USO (versión MVP)  
Con mejoras pendientes antes de producción real.

