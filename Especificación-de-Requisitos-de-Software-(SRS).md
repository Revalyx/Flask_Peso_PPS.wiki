# 📋 Especificación de Requisitos de Software (SRS)

| Proyecto | **Flask Peso PPS** |
| :--- | :--- |
| **Versión** | 1.0 (MVP) |
| **Tecnología** | Python + Flask + SQLite |
| **Alcance** | Gestión personal de evolución de peso |

---

## 1. Visión del Producto
El objetivo es proporcionar una herramienta web ligera y segura que permita a los usuarios realizar un seguimiento cronológico de su peso corporal. La prioridad del desarrollo es la **calidad del código**, la **integración continua (CI)** y la **seguridad en la persistencia de datos**.

---

## 2. Definición de Requisitos Funcionales

Hemos agrupado las funcionalidades por módulos lógicos para diferenciar la estructura y facilitar el desarrollo.

### 🔐 Módulo A: Gestión de Identidad (Auth)
El sistema debe garantizar que los datos sean privados y accesibles únicamente por su propietario.

* **RF-A1 (Registro):** Capacidad para crear una cuenta nueva validando que el email sea único en la base de datos.
* **RF-A2 (Login/Logout):** Sistema de inicio de sesión mediante credenciales (email/pass) y cierre de sesión seguro para destruir la cookie de sesión.
* **RF-A3 (Protección de Rutas):** Middleware que intercepte cualquier intento de acceso a rutas privadas (`/dashboard`, `/registro`) sin una sesión activa, redirigiendo al login.

### ⚖️ Módulo B: Control de Peso (Core)
Funcionalidades centrales para la operativa del usuario.

* **RF-B1 (Alta de Registros):** Formulario para ingresar:
    * Peso (en Kg, validando decimales positivos).
    * Fecha (formato `YYYY-MM-DD`).
* **RF-B2 (Dashboard/Historial):** Vista principal que renderiza una tabla con todos los registros históricos del usuario logueado, ordenados cronológicamente.
* **RF-B3 (Ajuste de Perfil):** Capacidad para actualizar la altura del usuario en cualquier momento (funcionalidad específica implementada para mejorar el cálculo de métricas futuras).

### ⚙️ Módulo C: Validaciones de Negocio
Reglas que la aplicación debe cumplir en el backend (`src/utils.py`).

* **RF-C1:** No se permiten pesos negativos o iguales a cero.
* **RF-C2:** Los inputs deben ser saneados para evitar inyección de código.

---

## 3. Requisitos No Funcionales (Calidad y Stack)

A diferencia de un desarrollo estándar, este proyecto prioriza la metodología **DevSecOps**.

### 🛠️ 3.1 Stack Tecnológico
* **Backend:** Python 3.11 con framework Flask (Minimalista).
* **Base de Datos:** SQLite3 (Fichero local `peso.db`) para facilitar el despliegue y backup.
* **Frontend:** HTML5 + Jinja2 (Renderizado en servidor).

### 🛡️ 3.2 Seguridad
* **Almacenamiento de Credenciales:** Las contraseñas **NUNCA** se guardan en texto plano. Se utiliza hashing seguro (`werkzeug.security`).
* **Aislamiento:** Uso de entornos virtuales (`venv`) para dependencias.
* **Consultas SQL:** Uso estricto de consultas parametrizadas (`?`) para evitar SQL Injection.

### 🧪 3.3 Calidad y Testing
* **Cobertura:** El código debe mantener un coverage superior al 80% (Actualmente **98%**).
* **Automatización:** Pipeline de CI/CD en GitHub Actions que ejecuta:
    1.  Instalación de dependencias.
    2.  Linter y análisis estático.
    3.  Batería de tests con `pytest`.
    4.  Reporte a Coveralls.

---

## 4. Restricciones y Límites
* **Interfaz:** No se requiere diseño complejo (CSS nativo o framework ligero), prioridad a la funcionalidad.
* **Concurrencia:** SQLite limita la escritura concurrente, aceptable para este MVP de uso académico/personal.
* **Recuperación de contraseña:** Fuera del alcance para la versión 1.0.

---

## 5. Glosario de Datos (Esquema Simplificado)

| Entidad | Campos Clave | Notas |
| :--- | :--- | :--- |
| **Users** | `id`, `email`, `password_hash`, `altura` | `email` es UNIQUE. |
| **Registros** | `id`, `user_id`, `fecha`, `peso` | Relación 1:N con Users. |