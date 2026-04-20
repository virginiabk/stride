# Panel de Gestión — Documentación Funcional

**Versión:** 1.6.0  
**Fecha:** Abril 2026  
**Tipo:** Aplicación web estática (HTML/CSS/JS, sin servidor)

---

## Descripción General

Panel de gestión integral para salón de belleza. Procesa archivos DBF exportados del sistema de gestión y genera reportes, análisis y visualizaciones. Todo corre localmente en el browser, sin conexión a internet ni servidor.

---

## Arquitectura

```
salon_app.html          ← Shell principal
├── analisis_facturacion.html
├── reporte_diario.html
├── clientes_insights.html
├── inventario_pedidos.html
├── rendimiento_productos.html  (Vendedores)
├── visor_boletas.html
└── consultas_sql.html
```

La app principal (`salon_app.html`) embebe los 7 módulos como iframes con `srcdoc`. Los archivos DBF se importan una sola vez en el shell y se comparten a todos los módulos vía `postMessage`. Las descargas desde módulos se delegan al shell para evitar restricciones del sandbox. Al cargar cualquier archivo, `updateUI()` dispara `broadcastAll()` automáticamente.

---

## Archivos DBF de Entrada

| Clave interna | Archivo DBF | Descripción |
|---|---|---|
| `boletas` | BOLETAS.DBF | Comprobantes de venta |
| `bv` | BOLETASVALORES.DBF | Medios de pago por boleta |
| `bs` | BOLETASSERVICIOS.DBF | Servicios por boleta |
| `bp` | BOLETASPRODUCTOS.DBF | Productos por boleta |
| `valores` | VALORES.DBF | Catálogo de medios de pago |
| `servicios` | SERVICIOS.DBF | Catálogo de servicios |
| `emp` | EMPLEADOS.DBF | Empleados |
| `clientes` | CLIENTES.DBF | Base de clientes |
| `productos` | PRODUCTOS.DBF | Catálogo de productos |
| `proveedores` | PROVEEDORES.DBF | Proveedores |
| `stock` | STOCK.DBF | Movimientos de stock |

### Reglas de filtrado de boletas (globales)

Una boleta se excluye de todos los cálculos si:
- `IDDEVOLUCI` tiene valor distinto de vacío → anulada/devuelta
- `ABIERTA = true` → boleta abierta/no cerrada

---

## Sistema de Temas

Tres temas disponibles, seleccionables desde el botón en el topbar:

| Tema | Fondo | Acento | Descripción |
|---|---|---|---|
| Light ☀️ | `#f4f5f7` | `#5a7a00` | Claro, limpio (default) |
| Dark 🌙 | `#0e0f11` | `#c8f050` | Oscuro, clásico |
| Modern ✨ | `#0a0e1a` | `#38bdf8` | Azul noche, elegante |
| Corporate 🏢 | `#f0f2f5` | `#3b5bdb` | Gris claro · Inter · profesional (h1/h2 letter-spacing -0.01em) |

El tema se persiste en `localStorage` con clave `salon_theme`. Al cambiar, el shell envía `{ type: 'THEME_CHANGE', theme }` a todos los módulos vía `postMessage`, que actualizan `data-theme` en su `<html>`.

---

## Módulos

### 1. Análisis de Facturación

**Archivos requeridos:** BOLETAS, BOLETASVALORES, VALORES

**Solapa Resumen** (default: último mes con datos):
- KPIs: total boletas, con/sin CAE, monto total, ratio productos/servicios
- Gráfico acumulado diario (Chart.js)
- Distribución por medio de pago

**Solapa Tendencias** (default: Todo el historial):
- Excluye el mes en curso (incompleto) de todos los cálculos
- 4 KPI cards: promedio mensual, último mes completo, proyección próximo mes (regresión lineal), tendencia %
- Gráfico de proyección (3/6/12 meses): barras históricas + proyección + línea de tendencia
- Estacionalidad: promedio por mes calendario
- **Facturación por día de la semana:** promedio de facturación diaria por DOW (total del DOW ÷ días únicos de ese DOW en el período, no por boleta)
- Distribución horaria (7–22hs)
- Top 5 días del período

**Comportamiento del picker:**
- Al entrar a Tendencias → activa automáticamente "Todo"
- Al volver a Resumen → restaura "Este mes"

---

### 2. Reporte Diario

**Archivos requeridos:** BOLETAS, BOLETASSERVICIOS, BOLETASVALORES, EMPLEADOS  
**Archivos opcionales:** BOLETASPRODUCTOS, VALORES, SERVICIOS

Tabla diaria por empleado con medios de pago y totales de servicios/productos.

**KPI cards** (arriba del reporte, recalculan con el período):
- Total período (monto + días trabajados + boletas)
- Promedio por día trabajado
- Promedio diario del mes (total ÷ días del mes calendario)
- Ticket promedio por boleta
- $ Servicios (% del total)
- $ Productos (% del total, si hay datos)
- Cantidad de servicios + empleados activos

**Lógica de distribución MDP:** el monto de cada boleta se prorratea entre empleados proporcionalmente al precio del servicio de cada uno.

---

### 3. Clientes — Insights

**Archivos requeridos:** CLIENTES, BOLETAS

**Solapa Resumen:** tabla de clientes, búsqueda, filtros, exportar Google Contacts CSV.

**Formato Google Contacts CSV:** `First Name, Last Name, Phone 1 - Value (+54prefix), Phone 1 - Type, E-mail 1 - Value, Birthday (DD/mes), Notes (visitas | última visita | facturado)`

**Solapa Segmentación RFM:**

Scores R/F/M del 1 al 5. 9 segmentos definidos por umbrales de score.

**Filtros:** por segmento + por sexo (SEXO=1→F, SEXO=2→M, SEXO=0→sin dato)

**Gestión de contactados** (columna al inicio de la tabla):
- Click en checkbox → marca como contactado. Guarda en memoria: nombre, fecha, segmento, score, última visita, respondió (bool), agendó turno (bool)
- ✓ verde = contactado, mismo segmento → fila atenuada
- ⚠ ámbar = contactado pero cambió de segmento → requiere revisión
- Botones **Resp.** y **Turno** aparecen al marcar (encadenados: Turno activa Resp.; desmarcar Resp. limpia Turno)
- Header muestra contador de contactados/total y badge de cambios de segmento
- **Persistencia:** archivo `RFM.json` local. Cargar con "↑ Cargar contactados", guardar con "⬇ Guardar contactados"

**Estructura del RFM.json:**
```json
{
  "000123": {
    "nombre": "Ana García",
    "fecha": "15/04/2026",
    "segmento": "En riesgo",
    "score": 7,
    "ultimaVisita": "28/03/2026",
    "respondio": true,
    "agendoTurno": false
  }
}
```

**Exportar XLSX:** 10 solapas (9 segmentos + Todos). ZIP construido en JS puro (SpreadsheetML). Descarga vía `DOWNLOAD_FILE_BYTES` → shell crea Blob.

**Solapa Cumpleaños:** próximos 60 días. Birthday field: CUMPLEDIA + CUMPLEMES (floats en DBF → `Math.round()` antes de usar).

---

### 4. Inventario & Pedidos

**Archivos requeridos:** PRODUCTOS, PROVEEDORES, STOCK  
**Archivos opcionales:** BOLETASPRODUCTOS, BOLETAS

**Modal de producto** (click en cualquier fila del catálogo):
- 4 KPIs: stock actual, precio venta, precio costo, margen de ganancia
- Proveedor + código de barras (campo BARCODE del DBF)
- Historial de movimientos por mes (últimos 8 meses): barras entradas (verde) / salidas (ámbar)
- TIPOMOVIMI=1 → entrada, TIPOMOVIMI=2 → salida (campo FECHACOMPR para fecha)

**Stock real:** calculado desde STOCK.DBF (suma entradas - suma salidas)  
**Clasificación ABC:** A = 80% del revenue, B = 80–95%, C = resto  
**Velocidad de ventas:** desde BOLETASPRODUCTOS filtrado por período

---

### 5. Rendimiento de Productos (Vendedores)

**Archivos requeridos:** BOLETAS, BOLETASSERVICIOS, BOLETASPRODUCTOS, EMPLEADOS, SERVICIOS

KPI principal: % de boletas con al menos un producto vendido, por empleado.

---

### 6. Visor de Boletas

Visor mes a mes con expandible por boleta (servicios, productos, medios de pago).

---

### 7. Consultas SQL

**Sin dependencias externas.** Motor de queries propio en JS puro sobre datos en memoria.

**Soporta:**
```sql
SELECT col1, col2 FROM TABLA
WHERE col = 'valor'
  AND col2 != 'otro'
  AND col3 LIKE '%texto%'
  AND col4 IS NULL
ORDER BY col ASC/DESC
LIMIT n
```

**KPIs diarios automáticos:** servicios del día, facturación servicios, facturación productos, total día, total mes. Se recalculan al cambiar la fecha.

**Boletas del día:** lista automática con `CLIENTE (N)` donde N = total de servicios históricos del cliente en toda la base.

**Conversión de tipos:** Dates → `YYYYMMDD`, booleans → `'true'`/`'false'`, todos como string TEXT.

**Consultas favoritas:** se guardan en `localStorage` con clave `saved_sqls_v2`.

---

## Selector de Período (todos los módulos)

| Preset | Descripción | Default |
|---|---|---|
| Todo | Rango completo de datos | Tendencias |
| 3 meses | Últimos 3 meses | — |
| Mes anterior | Mes anterior al último con datos | — |
| Este mes | Último mes con datos | Resumen y resto |
| Desde / Hasta | Rango libre | — |

---

## Sistema de Descargas (postMessage)

Los módulos en sandbox no pueden descargar directamente. Usan `postMessage` al shell:

| Tipo | Uso | Payload |
|---|---|---|
| `DOWNLOAD_FILE` | Texto, JSON, CSV | `{ filename, content (string), mime }` |
| `DOWNLOAD_FILE_BYTES` | Binario, XLSX | `{ filename, bytes (Array), mime }` |

El listener en el shell maneja ambos tipos. Si `contentWindow === evt.source` no matchea (quirk de srcdoc), todos los módulos se marcan como ready. Timeout de 2s como fallback final.

El shell crea un `Blob` + `URL.createObjectURL` y dispara el `<a>.click()`.

**XLSX / ZIP builder:** implementado en JS puro (SpreadsheetML + ZIP desde cero). Bug corregido v1.2.0: el registro del directorio central del ZIP tenía 2 bytes extra en el campo de atributos que corrompía los offsets.

---

## Importación de Datos

**Flujo completo:**
1. Usuario selecciona archivos (individual o carpeta)
2. Shell parsea DBF con parser nativo JS (latin-1/Windows-1252)
3. Almacena en `GF` (Global Files object)
4. `updateUI()` → `broadcastAll()` automáticamente
5. Cada módulo recibe `{ type: 'DBF_DATA', files: GF }` vía `postMessage`
6. Módulo procesa datos y renderiza

**Detección automática de archivos** (por nombre, case-insensitive):
`BOLETAS`, `BOLETASVALORES`, `VALORES`, `BOLETASSERVICIOS`, `SERVICIOS`, `BOLETASPRODUCTOS`, `EMPLEADOS`, `CLIENTES`, `PRODUCTOS`, `PROVEEDORES`, `STOCK`

---

## Persistencia de Datos

| Dato | Mecanismo | Notas |
|---|---|---|
| Archivos DBF | Memoria de sesión | Se pierden al cerrar/recargar |
| Tema visual | `localStorage` (`salon_theme`) | Persiste en el browser |
| Consultas SQL favoritas | `localStorage` (`saved_sqls_v2`) | Persiste en el browser |
| Contactados RFM | Archivo `RFM.json` (manual) | Portable entre sesiones |

---

## Tecnologías

| Tecnología | Versión | Uso |
|---|---|---|
| HTML/CSS/JS | — | Base, sin framework |
| Chart.js | 4.4.1 | Gráficos en Facturación |
| Google Fonts | — | Syne + DM Mono |
| SpreadsheetML | — | Generación XLSX nativa |
| ZIP builder | — | JS puro, sin librería |

> **Nota v1.3.0:** SQL.js (SQLite WebAssembly) fue reemplazado por un motor de queries propio en JS puro, eliminando la dependencia de red que impedía el funcionamiento en contextos srcdoc.

---

## Notas de Despliegue

- Chrome/Edge 90+ recomendado
- `webkitdirectory` (abrir carpeta) requiere Chrome o Edge
- Sin servidor requerido — abrir `salon_app.html` directamente
- Para uso en red local: cualquier servidor HTTP estático


---

## Importación desde carpeta (v1.5.0)

El modal de importación incluye un botón **📁 Abrir carpeta de DBF** que carga todos los `.dbf` reconocidos de una carpeta en un solo paso.

Si la carpeta contiene un `config.json`, se aplica automáticamente antes de procesar los archivos.

### Formato config.json

```json
{
  "_instrucciones": "Editá los valores para que coincidan con tus nombres de archivo DBF",
  "boletas":     "BOLETAS",
  "bv":          "BOLETASVALORES",
  "valores":     "VALORES",
  "bs":          "BOLETASSERVICIOS",
  "servicios":   "SERVICIOS",
  "bp":          "BOLETASPRODUCTOS",
  "emp":         "EMPLEADOS",
  "clientes":    "CLIENTES",
  "productos":   "PRODUCTOS",
  "proveedores": "PROVEEDORES",
  "stock":       "STOCK"
}
```

Las claves con `_` al inicio son ignoradas.

---

## Datos incompletos (Clientes — v1.5.0)

Solapa **Datos incompletos** en el módulo Clientes. Muestra clientes con datos faltantes filtrados por:

- **Sin teléfono** ✓ (activo por defecto)
- **Sin cumpleaños** ✓ (activo por defecto)
- **Sin año de nacimiento**
- **Sin apellido** ✓ (activo por defecto)

Ordenado por ID cliente. Exportable a PDF (`DatosIncompletos_AAMMDD.pdf`).

---

## Motor SQL (v1.5.0)

Parser recursivo descendente. Soporta:

- `SELECT cols FROM tabla WHERE ... ORDER BY ... LIMIT n`
- Operadores: `=`, `!=`, `<>`, `<`, `>`, `<=`, `>=`
- `LIKE`, `NOT LIKE` con `%` y `_`
- `IS NULL`, `IS NOT NULL`
- `AND`, `OR`, `NOT` con precedencia correcta
- Paréntesis anidados en WHERE
- Comparación numérica automática

---

## Contador de visitas (v1.5.0)

Para todos los módulos que cuentan visitas por cliente: **una visita = un día con boleta**. Si un cliente tiene 2 boletas el mismo día, cuenta como 1 visita. Afecta segmentación, ticket promedio e intervalo promedio.

---

## Filtros eliminados (v1.5.0)

- **Inventario**: se muestran todos los productos incluyendo `INACTIVO = true`
- **Inventario**: sin filtro de período — se usa todo el historial de boletas para calcular ventas
- **Clientes**: sin filtro de período — todos los datos históricos se usan para segmentación y KPIs


---

## Módulo Cronograma (v1.6.0)

Grilla semanal L→D para asignar turnos a empleadas activas.

**Estructura:**
- Dos filas por empleada: **M** (mañana) y **T** (tarde), independientes
- Click en cualquier celda activa/desactiva el turno
- Estado guardado en `localStorage` (persiste entre sesiones)

**Configuración de turnos:**
- Nombre, hora de inicio y fin para turno mañana y tarde
- Se edita directamente en la barra de configuración (sin modal)

**Ocultar/mostrar empleadas:**
- Chips clickeables encima de la grilla
- Solo las visibles aparecen en el PNG exportado

**Navegación de semanas:** ‹ › + botón Hoy

**Exportar PNG:**
- Generado con Canvas API puro (sin librerías externas)
- Resolución 2x para buena calidad
- Descarga `Cronograma_AAMMDD.png`

**Default:** días y horarios pre-cargados desde los campos `LUNES/MARTES/…` y `HORA*` del DBF de empleados.

---

## Ocultar clientes gestionados en RFM (v1.6.0)

En la tabla RFM, el encabezado de la columna "Contactado" incluye el botón **👁 ocultar / pendientes** (visible solo cuando hay un JSON de contactados cargado).

- **Ocultar:** esconde los clientes contactados que siguen en el mismo segmento (✓ verde)
- **Mostrar pendientes:** muestra solo los que aún no fueron contactados o cambiaron de segmento (⚠)
- Los clientes con segmento cambiado siempre se muestran

---

## Sincronización de tema (v1.6.0)

El shell incluye el tema activo en cada mensaje `DBF_DATA` enviado a los módulos. Esto garantiza que el tema se aplique en el momento exacto del renderizado inicial, sin depender del timing de `GET_THEME` / `THEME_CURRENT`.

Los módulos también responden a `THEME_CHANGE` (cambio de tema mientras el módulo está activo) y a `THEME_CURRENT` (respuesta al `GET_THEME` enviado al cargar).
