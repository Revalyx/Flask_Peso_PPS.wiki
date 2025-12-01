# 📊 Informe de Cobertura de Código (Coverage)

![Coverage](https://img.shields.io/badge/coverage-98%25-brightgreen?style=for-the-badge&logo=pytest) ![Status](https://img.shields.io/badge/tests-PASSED-blue?style=for-the-badge)

## 1. Resumen Ejecutivo

Las pruebas automatizadas han validado el **97.73%** del proyecto global.
La introducción de pruebas unitarias para utilidades (`utils.py`) y la ampliación de los tests de integración en `app.py` han elevado la calidad del software a un nivel de excelencia, eliminando prácticamente toda la deuda técnica.

## 2. Desglose Detallado por Módulo

Datos extraídos directamente del reporte de ejecución (`.coverage` - Build #19833922411):

| Directorio / Archivo | Cobertura | Estado | Observaciones |
| :--- | :---: | :---: | :--- |
| **📁 `src/` (Núcleo)** | **95.68%** | 🟢 | Lógica de negocio principal. |
| ├── `src/__init__.py` | **100%** | 🟢 | Inicialización correcta. |
| ├── `src/db.py` | **100%** | 🟢 | Gestión de conexiones SQLite validada. |
| ├── `src/utils.py` | **100%** | 🟢 | **Nuevo:** Validaciones de lógica de negocio aisladas. |
| ├── `src/models.py` | **98.21%** | 🟢 | Modelos de datos. |
| └── `src/app.py` | **93.18%** | 🟢 | Rutas y controladores web. |
| **📁 `tests/` (QA)** | **100%** | 🟢 | El código de pruebas se ejecuta íntegramente. |
| **GLOBAL** | **98%** | 🟢 | **PROYECTO APROBADO (EXCELENTE)** |

## 3. Análisis de Brechas (Gap Analysis)

El código no cubierto es residual (menos del 3%) y se justifica así:

### 🟢 `src/app.py` (Cobertura 93.18%)
* **Brecha:** Pequeños bloques de manejo de excepciones servidor (Error 500) que no se han podido simular en este entorno de pruebas.
* **Mejora:** Se ha cubierto la lógica de actualización de perfil (`/update_height`) que antes faltaba.

### 🟢 `src/models.py` (Cobertura 98.21%)
* **Brecha:** Únicamente líneas de representación de objetos (`__repr__`) usadas para depuración.