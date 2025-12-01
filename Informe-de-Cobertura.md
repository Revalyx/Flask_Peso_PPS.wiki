<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 3 []">📊 Informe de Cobertura de Código (Coverage)</h1><h2>1. Resumen Ejecutivo</h2><p>El presente documento detalla el análisis de cobertura de código realizado sobre la versión actual de <strong>Flask Peso PPS</strong>.</p><p>Las pruebas automatizadas han validado el <strong>86%</strong> del proyecto global. Destaca especialmente la cobertura del <strong>100% en el paquete de pruebas</strong> y una alta fiabilidad en los módulos críticos de base de datos.</p><h2>2. Desglose de Cobertura por Módulo</h2><p>A continuación se presentan los datos exactos extraídos del reporte de integración continua:</p>
Módulo / Archivo | Cobertura | Estado | Análisis
-- | -- | -- | --
src/ (Núcleo) | 81.41% | 🟢 | Lógica principal de la aplicación.
├── src/db.py | 100% | 🟢 | Gestión de conexión a BD totalmente validada.
├── src/__init__.py | 100% | 🟢 | Inicialización del paquete correcta.
├── src/models.py | 87.5% | 🟢 | Modelos de datos casi cubiertos en su totalidad.
└── src/app.py | 75.0% | 🟡 | Rutas principales y lógica web.
tests/ (QA) | 100% | 🟢 | El código de pruebas se ejecuta íntegramente.
GLOBAL | 86% | 🟢 | Proyecto Aprobado

<h2>3. Análisis de Áreas No Cubiertas (Gap Analysis)</h2><p>Se justifica a continuación el código no cubierto para certificar la estabilidad del MVP.</p><h3>3.1 <code>src/app.py</code> (Cobertura 75%)</h3><ul><li><p><strong>Causa:</strong> El 25% restante corresponde a rutas de manejo de errores HTTP (404, 500) y ramas condicionales defensivas que no se activan durante el flujo normal de uso ("Happy Path").</p></li><li><p><strong>Impacto:</strong> Bajo. Las funcionalidades principales (Login, Registro, Dashboard) están probadas.</p></li></ul><h3>3.2 <code>src/models.py</code> (Cobertura 87.5%)</h3><ul><li><p><strong>Causa:</strong> Las líneas no cubiertas pertenecen a métodos auxiliares de representación (<code>__repr__</code>) utilizados solo para depuración en consola, no para la lógica de negocio del usuario final.</p></li></ul><!--EndFragment-->
</body>
</html>