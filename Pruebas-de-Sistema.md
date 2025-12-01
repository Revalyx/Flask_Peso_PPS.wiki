# Informe de Pruebas de Sistema – Aplicación Flask_Peso_PPS

## Información General
**Proyecto:** Flask_Peso_PPS (StatTracker)  
**Fecha:** Diciembre 2025  
**Tipo de pruebas:** Sistema / End-to-End (E2E)  
**Entorno:** Desarrollo / Staging local  
**Tecnologías:** Flask, SQLite, HTML + Material Design  
**Herramientas:** Navegador web, pruebas manuales, pytest + coverage

---

## 1. Objetivos de las Pruebas de Sistema
Las pruebas de sistema verifican que:

- Toda la aplicación funciona correctamente como un sistema integrado.
- Los flujos de usuario se comportan como se especifica.
- Los datos se guardan y recuperan correctamente.
- Las sesiones funcionan correctamente.
- El sistema cumple los requisitos del MVP.

---

## 2. Alcance de las Pruebas

### Funcionalidades Cubiertas
- Registro de usuario
- Inicio de sesión
- Gestión de sesión
- Registro de peso
- Visualización del historial
- Validación de datos básicos
- Protección de rutas privadas
- Logout

### Funcionalidades NO Cubiertas
(No forman parte del MVP)
- Recuperación de contraseña
- Edición de registros
- Eliminación de registros
- Validación contra XSS/CSRF
- API REST externa
- Notificaciones
- Responsividad móvil

---

## 3. Metodología de Pruebas

### Enfoque
Se empleó un enfoque mixto:

- **Pruebas manuales**: flujos completos, UI, usabilidad y errores.
- **Pruebas automatizadas (pytest)**: rutas, inserción en BD, sesiones, validaciones.
- **Coverage**: Validar ejecución del código en casos críticos.

### Criterios de Aceptación
Un test se considera PASS si:

- El flujo se completa sin errores.
- Los datos se guardan en SQLite correctamente.
- Los mensajes son claros.
- No se accede a rutas protegidas sin login.
- El dashboard refleja correctamente los datos del usuario.

---

## 4. Casos de Prueba Ejecutados

### **TC-001: Registro de Usuario**
**Objetivo:** Validar creación correcta de usuario.  
**Resultado:** PASS  
**Observación:** Usuario aparece correctamente en SQLite.

---

### **TC-002: Registro con Email Duplicado**
**Objetivo:** Evitar duplicados.  
**Resultado:** PASS

---

### **TC-003: Validación de Email**
**Objetivo:** Detectar formato inválido.  
**Resultado:** PASS

---

### **TC-004: Login Correcto**
**Resultado:** PASS  
**Observación:** Dashboard carga correctamente.

---

### **TC-005: Login Incorrecto**
**Resultado:** PASS  
**Observación:** Mensaje genérico (buena práctica de seguridad).

---

### **TC-006: Registro de Peso**
**Objetivo:** Verificar nuevo peso.  
**Resultado:** PASS  
**Observación:** Registro aparece en BD y en dashboard.

---

### **TC-007: Validación de Peso Inválido**
**Resultado:** PASS

---

### **TC-008: Historial Ordenado**
**Resultado:** PASS

---

### **TC-009: Protección de Rutas**
**Objetivo:** Impedir acceso sin login.  
**Resultado:** PASS

---

### **TC-010: Logout**
**Objetivo:** Validar cierre de sesión.  
**Resultado:** PASS  
**Observación:** Redirige correctamente al login.

---

## 5. Resumen de Resultados

### Estadísticas
| Métrica | Valor |
|--------|-------|
| Casos totales | 10 |
| PASS | 10 |
| FAIL | 0 |
| Bloqueados | 0 |
| Tasa de éxito | **100%** |

### Distribución
| Categoría | Casos | Estado |
|-----------|--------|---------|
| Autenticación | 4 | PASS |
| Gestión de Peso | 4 | PASS |
| Sesiones | 1 | PASS |
| Seguridad Básica | 1 | PASS |

---

## 6. Defectos Encontrados

### **Defectos Críticos**
Ninguno.

### **Defectos Mayores**
Ninguno.

### **Defectos Menores**
1. Falta confirmación al registrar un peso  
2. No existe validación contra fechas futuras  

---

## 7. Pruebas de Compatibilidad

### Navegadores
| Navegador | Estado |
|-----------|--------|
| Chrome | PASS |
| Edge | PASS |
| Firefox | PASS |
| Safari | NO PROBADO |

### Dispositivos
| Dispositivo | Estado |
|-------------|--------|
| Desktop | PASS |
| Laptop | PASS |
| Mobile | NO PROBADO |
| Tablet | NO PROBADO |

---

## 8. Pruebas de Rendimiento
| Operación | Tiempo Promedio | Estado |
|----------|------------------|--------|
| Login | <300ms | PASS |
| Registrar peso | <300ms | PASS |
| Cargar dashboard | <400ms | PASS |

---

## 9. Pruebas de Seguridad

### Realizadas
- SQL Injection → Protegido
- Acceso no autorizado → Protegido
- Protección de sesiones → Correcto

### No Realizadas
- XSS (no probado)
- CSRF (no implementado)

---

## 10. Recomendaciones

### Alta Prioridad
- Añadir protección CSRF
- Validar fechas futuras
- Feedback visual al registrar peso

### Media
- Añadir modo responsive
- Validar inyección HTML (XSS)

### Baja
- Confirmación visual al guardar

---

## 11. Conclusiones

El sistema Flask_Peso_PPS:

- Cumple todos los requisitos funcionales del MVP  
- Funciona de forma estable  
- Tiene una tasa de éxito del 100% en pruebas de sistema  
- Presenta buen rendimiento  
- Mantiene buena separación entre usuarios y datos  

**Estado final: APTO PARA PRODUCCIÓN (con mejoras sugeridas)**  
