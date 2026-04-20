# Panel de Gestión — Salón de Belleza

**v1.6.0**

Panel de análisis y gestión para salón de belleza. Procesa archivos DBF del sistema de gestión y genera reportes interactivos. Corre 100% en el browser, sin servidor ni instalación.

---

## Inicio Rápido

1. Descomprimí el ZIP en cualquier carpeta
2. Abrí **`salon_app.html`** en Chrome o Edge
3. Hacé click en **↑ Importar DBF** en la barra superior
4. Seleccioná los archivos DBF exportados desde tu sistema de gestión
5. Los módulos se actualizan automáticamente

---

## Módulos disponibles

| Módulo | Descripción | Archivos necesarios |
|---|---|---|
| 🧾 Facturación | KPIs, tendencias y proyección | BOLETAS, BOLETASVALORES, VALORES |
| 📅 Reporte Diario | Facturación por empleado/día con KPIs del período | BOLETAS, BOLETASVALORES, VALORES, BOLETASSERVICIOS, SERVICIOS, EMPLEADOS |
| 👥 Clientes | RFM, segmentación, cumpleaños, datos incompletos, Google Contacts | CLIENTES, BOLETAS + opcionales |
| 📦 Inventario | Stock, alertas, ABC, pedidos, detalle por producto (todos los productos sin filtro) | PRODUCTOS, PROVEEDORES, STOCK |
| 📈 Vendedores | Penetración de productos por vendedor | BOLETAS, BOLETASSERVICIOS, BOLETASPRODUCTOS, EMPLEADOS, SERVICIOS |
| 🔍 Visor | Detalle de boletas individuales | BOLETAS, BOLETASSERVICIOS, BOLETASPRODUCTOS, BOLETASVALORES, EMPLEADOS, SERVICIOS, PRODUCTOS |
| 🗄 Consultas SQL | Editor SQL sobre todos los datos cargados | Todos (opcionales) |
| 🗓 Cronograma | Grilla semanal de turnos por empleada con export PNG | EMPLEADOS |

---

## Archivos del paquete

```
salon_app.html              ← App principal (abrí este)
analisis_facturacion.html   ← Módulo standalone
reporte_diario.html         ← Módulo standalone
clientes_insights.html      ← Módulo standalone
inventario_pedidos.html     ← Módulo standalone
rendimiento_productos.html  ← Módulo standalone (Vendedores)
visor_boletas.html          ← Módulo standalone
consultas_sql.html          ← Módulo standalone
cronograma.html             ← Módulo standalone
RFM.json                    ← Datos de contactados (si fue generado)
README.md                   ← Este archivo
FUNCIONAL.md                ← Documentación técnica completa
```

---

## Importación de datos

### Opción A — Carpeta completa (recomendado)
1. Exportá todos los DBF a una carpeta
2. Click **↑ Importar DBF** → **📁 Abrir desde carpeta**
3. Seleccioná la carpeta → los archivos se cargan y propagan automáticamente

### Opción B — Archivo por archivo
1. Click **↑ Importar DBF**
2. Cargá cada archivo en su card correspondiente

Los módulos se actualizan automáticamente al cargar los archivos.

---

## Temas visuales

Usá el botón de tema en la barra superior para cambiar entre:

- **Light** ☀️ — claro, limpio (por defecto)
- **Dark** 🌙 — oscuro, clásico
- **Modern** ✨ — azul noche, elegante
- **Corporate** 🏢 — gris claro, azul, tipografía Inter

El tema se recuerda entre sesiones (localStorage).

---

## Gestión de contactados RFM

En Clientes → Segmentación RFM podés registrar el seguimiento de cada cliente:

| Estado | Descripción |
|---|---|
| ✓ verde | Contactado y en el mismo segmento |
| ⚠ ámbar | Contactado pero cambió de segmento |
| Resp. | El cliente respondió al contacto |
| Turno | El cliente agendó un turno |

**Guardar:** ⬇ Guardar contactados → descarga `RFM.json`  
**Cargar:** ↑ Cargar contactados → seleccioná el `RFM.json`

Guardá el archivo junto a tus DBF para no perderlo entre sesiones.

---

## Requisitos

- **Browser:** Chrome 90+ o Edge 90+ (recomendado)
- **Firefox:** compatible, excepto "Abrir desde carpeta"
- **Conexión a internet:** no requerida
- **Servidor:** no requerido

---

## Privacidad

Todos los datos se procesan localmente. Ningún dato se envía a servidores externos.

---

## Historial de versiones

| Versión | Fecha | Cambios principales |
|---|---|---|
| 1.0.0 | Abr 2026 | Lanzamiento inicial |
| 1.1.0 | Abr 2026 | Temas light/dark/modern · filtro sexo RFM · modal producto inventario · fix DOW · gestión contactados RFM con archivo JSON |
| 1.2.0 | Abr 2026 | KPIs en Reporte Diario · Consultas SQL sin dependencias externas · fix XLSX · fix importación automática · fix openImport · renombrado Vendedores |
| 1.3.0 | Abr 2026 | Fix descargas XLSX/JSON/CSV · fix Consultas SQL sin datos · fix rendimiento_productos HTML · fix listener MODULE_READY |
| 1.4.0 | Abr 2026 | Tema Corporate (Inter, azul profesional) · año de nacimiento desde campo TWITTER · exportación Google Contacts formato completo · cumpleaños completo en popup cliente · fix importación openImport |
| 1.5.0 | Abr 2026 | Importación por carpeta con config.json · solapa Datos Incompletos con export PDF · ordenamiento tabla RFM · Motor SQL reescrito · chips servicios/productos en popup cliente · visitas por día único · Inventario y Clientes sin filtro de período · todos los productos sin filtro INACTIVO |
| 1.6.0 | Abr 2026 | Módulo Cronograma · export PNG desde Canvas · ocultar clientes gestionados en RFM · fix tema en todos los módulos (theme propagado en DBF_DATA) · dos filas por empleada en cronograma · quitar filtro de fecha en Inventario y Clientes |
