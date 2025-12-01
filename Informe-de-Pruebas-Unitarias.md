# 🧪 Informe de Pruebas: Unitarias y de Integración

## 1. Introducción
Este documento detalla la cobertura de pruebas implementada en el proyecto **Flask Peso PPS**. Se han desarrollado tanto pruebas unitarias (para validar la lógica de base de datos) como pruebas de integración (para validar las rutas y el flujo HTTP).

## 2. Estrategia de Testing
El conjunto de pruebas utiliza una base de datos temporal que se reinicia antes de cada test (`setup_function`), garantizando un entorno limpio y aislado para cada ejecución.

* **Ubicación:** `tests/`
* **Framework sugerido:** `pytest` (debido al uso de aserciones nativas).
* **Aislamiento:** Reinicio de BD (`os.remove(DB_PATH)`) y reinicialización (`init_db`) por test.

## 3. Cobertura de Escenarios
Se han implementado **8 casos de prueba** que cubren las áreas críticas del sistema:

### 3.1 Pruebas de Modelos (Lógica de Datos)
Estas pruebas validan que las funciones internas de Python se comuniquen correctamente con SQLite.

| Función de Test | Objetivo | Verificación |
| :--- | :--- | :--- |
| `test_insert_user` | Registrar usuario en BD | Verifica que `Usuario.registrar` inserta el email y la altura correcta. |
| `test_insert_registro` | Insertar peso en BD | Verifica que `RegistroPeso.crear` guarda el peso y la fecha asociados al usuario. |

### 3.2 Pruebas de Rutas e Integración (Vistas)
Estas pruebas simulan un navegador (`client`) y verifican la respuesta del servidor y la seguridad.

| Función de Test | Objetivo | Verificación |
| :--- | :--- | :--- |
| `test_home_requires_login` | Seguridad en Home | Confirma que acceder a `/` sin sesión redirige (302) a `/login`. |
| `test_home_with_login` | Acceso Autorizado | Confirma que con sesión iniciada, `/` devuelve 200 OK y muestra el dashboard. |
| `test_register_user` | Flujo de Registro | Valida que el formulario `/register` crea el usuario en la base de datos. |
| `test_register_peso_requires_login` | Seguridad en Peso | Confirma que POST a `/registro` sin sesión es rechazado (Redirección). |
| `test_register_peso_when_logged` | Flujo de Peso | Valida que un usuario logueado puede guardar su peso y este persiste en la BD. |
| `test_historial_in_home` | Visualización | Inserta un dato manualmente y verifica que aparece visible en el HTML del Dashboard. |

## 4. Ejecución
Para ejecutar esta batería de pruebas, se recomienda el uso de `pytest` desde la raíz del proyecto:

```bash
pip install pytest
pytest -v