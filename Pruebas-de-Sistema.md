# Informe de Pruebas de Sistema – Flask_Peso_PPS

## 1. Información General

| Campo | Detalle |
|-------|---------|
| **Proyecto** | Flask_Peso_PPS |
| **Fecha** | Diciembre 2025 |
| **Tipo de pruebas** | Sistema / End-to-End |
| **Entorno** | Desarrollo local (localhost) |
| **Tecnologías** | Python 3, Flask, SQLite, HTML/Material Design |
| **Herramientas** | Navegador web, pytest, coverage |

---

## 2. Objetivo de las Pruebas de Sistema

Las pruebas tienen como finalidad verificar que la aplicación:

- Funciona correctamente como un sistema integrado.  
- Ejecuta los flujos principales de usuario sin errores.  
- Protege correctamente las rutas que requieren autenticación.  
- Persiste datos en SQLite de forma adecuada.  
- Muestra correctamente el historial de registros.  

Este informe solo incluye **funcionalidades realmente implementadas**.

---

## 3. Alcance de las Pruebas

### 3.1 Funcionalidades Probadas (Existentes en el código)

| Funcionalidad | Estado |
|---------------|--------|
| Registro de usuario | ✔️ Implementado |
| Inicio de sesión | ✔️ Implementado |
| Gestión de sesión (login/logout) | ✔️ Implementado |
| Protección de rutas privadas | ✔️ Implementado |
| Registro de peso | ✔️ Implementado |
| Persistencia en base de datos SQLite | ✔️ Implementado |
| Visualización del historial | ✔️ Implementado |
| Validación básica de datos | ✔️ Implementada |

### 3.2 Funcionalidades NO Implementadas (por tanto NO probadas)

| Funcionalidad | Estado |
|---------------|--------|
| Recuperación de contraseña | ❌ No existe |
| Modificación de registros | ❌ No existe |
| Eliminación de registros | ❌ No existe |
| Cambio de email/contraseña | ❌ No existe |
| Edición de perfil | ❌ No existe |
| Validación estricta de fechas | ❌ No implementada |
| Validación avanzada de email | ❌ No implementada |
| Seguridad XSS | ❌ No garantizada |
| Token CSRF | ❌ No implementado |
| API REST | ❌ No existe |
| UI responsive móvil | ❌ No implementada |

---

## 4. Metodología de Pruebas

### 4.1 Pruebas Manuales
Se validaron los siguientes flujos completos:

- Registro de un nuevo usuario  
- Inicio de sesión  
- Acceso al dashboard  
- Registro de un nuevo peso  
- Visualización del historial  
- Logout  
- Intento de acceso a "/" sin sesión  

### 4.2 Pruebas Automatizadas (pytest)
El directorio `/tests/` incluye pruebas para:

- Registro en la BD  
- Login correcto  
- Login incorrecto  
- Protección de rutas  
- Inserción de registros de peso  
- Recuperación de historial  
- Logout  
- Creación de usuario en SQLite  

### 4.3 Criterios de Aceptación
Un caso de prueba se considera **PASS** si:

- No provoca excepciones  
- Persiste los datos correctamente  
- Redirige o responde como se espera  
- Respeta la autenticación  

---

## 5. Casos de Prueba Ejecutados

### **TC-001 – Registro de Usuario**
**Resultado:** PASS  
El usuario se inserta correctamente en la BD.

---

### **TC-002 – Registro con Email Duplicado**
**Resultado:** PASS  
Se evita crear un usuario duplicado.

---

### **TC-003 – Validación Básica de Email**
**Resultado:** PASS  
El sistema detecta inputs incorrectos.

---

### **TC-004 – Login Correcto**
**Resultado:** PASS  
Crea sesión y redirige al dashboard.

---

### **TC-005 – Login Incorrecto**
**Resultado:** PASS  
Muestra error sin revelar información sensible.

---

### **TC-006 – Registro de Peso**
**Resultado:** PASS  
Guarda peso y fecha en BD asociado al usuario.

---

### **TC-007 – Registro de Peso sin Sesión**
**Resultado:** PASS  
Redirige correctamente a /login.

---

### **TC-008 – Visualización de Historial**
**Resultado:** PASS  
Los registros aparecen correctamente en el dashboard.

---

### **TC-009 – Logout**
**Resultado:** PASS  
Cierra sesión y bloquea acceso posterior a rutas privadas.

---

## 6. Resumen de Resultados

| Métrica | Valor |
|--------|-------|
| **Casos totales ejecutados** | 9 |
| **Casos PASS** | 9 |
| **Casos FAIL** | 0 |
| **Casos bloqueados** | 0 |
| **Tasa de éxito** | **100%** |

### Distribución por categoría

| Categoría | Estado |
|-----------|--------|
| Autenticación | PASS |
| Registro | PASS |
| Gestión de peso | PASS |
| Sesiones | PASS |
| Seguridad básica | PASS |

---

## 7. Defectos Encontrados

### Defectos Críticos
Ninguno.

### Defectos Mayores
Ninguno.

### Defectos Menores (reales según la app)
- No hay validación contra fechas futuras.  
- No existen confirmaciones visuales al registrar peso.  
- Falta sanitización XSS.  
- Sin protección CSRF.  
- Validaciones limitadas en formularios.  
- Interfaz no responsive.  

---

## 8. Compatibilidad

### Navegadores probados
| Navegador | Resultado |
|----------|-----------|
| Chrome | PASS |
| Firefox | PASS |
| Edge | PASS |

### Navegadores no probados
Safari

### Dispositivos probados
| Dispositivo | Resultado |
|-------------|-----------|
| Desktop 1080p | PASS |
| Laptop 1366px | PASS |

### Dispositivos no probados
Tablet  
Móvil  

---

## 9. Pruebas de Rendimiento

| Operación | Tiempo promedio | Estado |
|-----------|------------------|--------|
| Registro | <300ms | PASS |
| Login | <300ms | PASS |
| Guardar peso | <300ms | PASS |
| Carga del dashboard | <400ms | PASS |

---

## 10. Pruebas de Seguridad

### Realizadas
- Inyección SQL → Protegida por parámetros SQLite  
- Acceso no autorizado a rutas → Bloqueado  
- Comportamiento de sesión → Correcto  

### No realizadas / No implementadas
- CSRF  
- XSS  
- Cookies seguras (HttpOnly/SameSite/Secure)  
- Expiración de sesión  
- Política de contraseñas  

---

## 11. Conclusiones

La aplicación Flask_Peso_PPS:

- Implementa correctamente las funcionalidades básicas del MVP.  
- Supera todas las pruebas de sistema existentes y automatizadas.  
- Presenta buena estabilidad y persistencia.  
- Maneja correctamente la autenticación y las sesiones.  

### **Estado final:**  
# ✔️ APTO COMO MVP  
# ⚠️ NO APTO PARA PRODUCCIÓN REAL sin aplicar mejoras de seguridad y validaciones.

