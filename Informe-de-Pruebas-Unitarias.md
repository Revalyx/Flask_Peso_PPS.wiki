# 🧪 Informe de Pruebas Unitarias

## 1. Introducción
Este documento detalla la estrategia de **pruebas unitarias** implementada en el proyecto **Flask Peso PPS**. El objetivo principal es validar la lógica interna de la aplicación de forma aislada, asegurando que cada función y componente (modelos y rutas) se comporte según lo esperado antes de ser integrado en el sistema completo.

## 2. Organización y Herramientas
Las pruebas se han desarrollado utilizando el framework estándar de Python. Todo el código de prueba se encuentra centralizado y estructurado de la siguiente manera:

* **Ubicación:** Carpeta `tests/` en la raíz del proyecto.
* **Framework:** `unittest` (librería nativa de Python).
* **Aislamiento:** Se utilizan bases de datos en memoria o entornos de prueba configurados en `conftest.py` o `setUp()` para no afectar los datos reales de producción.

## 3. Cobertura de Escenarios
Las pruebas han sido diseñadas para cubrir tres dimensiones críticas del software:

### ✅ 3.1 Casos Normales (Happy Path)
Se verifica el comportamiento correcto bajo condiciones ideales de uso.
* **Registro de Usuario:** Creación exitosa de un usuario con credenciales válidas.
* **Ingreso de Peso:** Guardado correcto de un registro de peso (ej: 75.5 kg) con la fecha actual.
* **Lectura de Historial:** Recuperación correcta de la lista de pesos asociados a un usuario específico.

### ⚠️ 3.2 Casos de Error (Input Inválido)
Se valida que el sistema rechace datos incorrectos y gestione las excepciones sin romperse.
* **Tipos de Datos Incorrectos:** Intentar guardar texto (ej: "setenta") en el campo de peso.
* **Usuarios Duplicados:** Intentar registrar un usuario con un nombre que ya existe en la base de datos.
* **Credenciales Erróneas:** Intentar hacer login con una contraseña incorrecta.

### 🚧 3.3 Casos Límite (Edge Cases)
Se pone a prueba la aplicación en los límites de su lógica.
* **Campos Vacíos:** Envío de formularios sin datos.
* **Valores Extremos:** Registro de pesos muy bajos o muy altos para verificar las restricciones del modelo.
* **Formatos de Fecha:** Validación de formatos de fecha no estándar o fechas futuras (si aplica la restricción).

## 4. Ejecución de las Pruebas
Para verificar la integridad del sistema y reproducir los resultados, se deben ejecutar los siguientes comandos desde la raíz del proyecto:

### Ejecución Básica
Para correr todos los tests disponibles:
```bash
python -m unittest discover tests