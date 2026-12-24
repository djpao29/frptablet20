# FRPTABLET20 — Gestión de Clientes y Pagos

Aplicación web de administración de un solo archivo (`index.html`) para gestionar clientes y pagos de un negocio. Construida con **HTML5, CSS3 y JavaScript vanilla** — sin dependencias, sin frameworks y sin backend.

## Características

- **Dashboard**: KPIs reales (clientes totales y activos, ingresos del mes, pagos pendientes), gráfico SVG de ingresos de los últimos 6 meses y actividad reciente.
- **Clientes**: alta, edición, activar/desactivar y eliminación con baja en cascada de pagos; búsqueda y filtro por estado; validación y detección de duplicados.
- **Pagos**: registro con cliente, monto, fecha, concepto y estado (pagado / pendiente / cancelado); edición y eliminación.
- **Historial**: filtros por cliente, rango de fechas y estado; totales dinámicos y exportación a CSV.
- **Reportes**: KPIs históricos, gráfico por mes, resumen por cliente y exportación a CSV.
- **Configuración**: nombre de la app, respaldo/restauración en JSON y borrado total de datos.

## Cómo usarlo

1. Descarga `index.html` y ábrelo con doble clic en cualquier navegador moderno (Chrome, Edge, Firefox).
2. No requiere instalación ni servidor: todos los datos se guardan en el **LocalStorage** del navegador.

## Clonar

```bash
git clone https://github.com/djpao29/frptablet20.git
```

---

*Único archivo, sin dependencias. Los datos son 100% locales.*
