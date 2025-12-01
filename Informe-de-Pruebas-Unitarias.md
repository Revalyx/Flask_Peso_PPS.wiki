# 🧪 Informe de Pruebas Unitarias y de Integración

## 1. Introducción
Este documento detalla la cobertura de pruebas implementada en el proyecto **Flask Peso PPS**. Se han desarrollado pruebas unitarias (para validar utilidades y modelos) y pruebas de integración (para validar rutas, seguridad y flujos HTTP completos).

## 2. Estrategia de Testing
El conjunto de pruebas utiliza una base de datos temporal que se reinicia antes de cada test (`setup_function`), garantizando un entorno limpio y aislado.

* **Ubicación:** `tests/`
* **Framework:** `pytest`
* **Aislamiento:** Reinicio de BD (`os.remove(DB_PATH)`) y reinicialización (`init_db`) por test.

## 3. Cobertura de Escenarios
Se han implementado **19 casos de prueba** que cubren la totalidad del sistema:

### 3.1 Pruebas Unitarias (Lógica de Negocio y Datos)
Validación de funciones puras (`utils.py`) y persistencia en BD (`models.py`).

| Función de Test | Objetivo | Verificación |
| :--- | :--- | :--- |
| `test_validar_peso_valores_validos` | **Validación Utils** | Acepta enteros, flotantes y strings numéricos positivos. |
| `test_validar_peso_valores_invalidos` | **Validación Utils** | Rechaza ceros y números negativos. |
| `test_validar_peso_valores_no_convertibles` | **Validación Utils** | Rechaza texto no numérico y vacíos. |
| `test_insert_user` | **Modelo Usuario** | Verifica que `Usuario.registrar` inserta correctamente. |
| `test_insert_registro` | **Modelo Registro** | Verifica que `RegistroPeso.crear` guarda peso y fecha. |

### 3.2 Pruebas de Rutas e Integración (Vistas y Seguridad)
Simulación de cliente HTTP para validar respuestas y protecciones.

| Función de Test | Objetivo | Verificación |
| :--- | :--- | :--- |
| `test_get_login_page` | Carga de página | Verifica carga correcta (200 OK) de Login. |
| `test_get_register_page` | Carga de página | Verifica carga correcta (200 OK) de Registro. |
| `test_home_requires_login` | **Seguridad** | Acceso a `/` sin sesión redirige a Login. |
| `test_home_with_login` | Acceso Autorizado | Acceso a `/` con sesión muestra Dashboard. |
| `test_login_valid` | Flujo Login | Redirección correcta tras credenciales válidas. |
| `test_login_invalid_credentials` | Flujo Login | Mensaje de error ante contraseña incorrecta. |
| `test_logout_redirect` | Flujo Logout | Cierre de sesión y redirección a Login. |
| `test_register_user` | Flujo Registro | Creación exitosa de usuario en BD. |
| `test_register_duplicate_user` | **Validación** | Error controlado al registrar email existente. |
| `test_register_peso_requires_login` | **Seguridad** | Bloqueo de POST a `/registro` sin sesión. |
| `test_register_peso_when_logged` | Flujo Peso | Guardado y persistencia de peso con sesión activa. |
| `test_historial_in_home` | Visualización | Datos insertados aparecen en el HTML. |
| `test_update_height_success` | **Nuevo Flujo** | Actualización correcta de altura de usuario. |
| `test_update_height_redirects...` | **Seguridad** | Bloqueo de actualización de perfil sin sesión. |

## 4. Resultados Globales
El sistema reporta **19/19 passed** (100% de éxito), asegurando la estabilidad de las nuevas funcionalidades implementadas.