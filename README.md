# Reporte de Retenciones SRI

Aplicación web para convertir comprobantes de retención electrónicos (XML) del SRI (Ecuador) en un reporte Excel, procesando todo localmente en el navegador — ningún archivo se sube a internet.

## Uso

1. Abre [`index.html`](index.html) en tu navegador (no requiere instalación ni servidor).
2. Arrastra uno o varios archivos `.xml` de comprobantes de retención al área de carga, o haz clic para seleccionarlos.
3. Haz clic en **Generar Reporte Excel**.
4. Se descargará un archivo `.xlsx` con tres hojas:
   - **Detalle**: una fila por cada línea de retención.
   - **Resumen por Proveedor**: totales de RENTA, IVA, ISD y otros por sujeto retenido.
   - **Resumen por Comprobante**: totales por comprobante de retención.

## Formatos soportados

Acepta tanto el XML del comprobante de retención (`<comprobanteRetencion>`) como el XML de autorización del SRI que lo envuelve (`<autorizacion><comprobante>...`).

## Estructura del proyecto

- `index.html` — aplicación completa (interfaz, parseo de XML y generación del Excel).
- `lib/xlsx.full.min.js` — librería [SheetJS](https://sheetjs.com/) usada para generar el archivo Excel.
- `xmls/` — ejemplo de comprobante XML (con datos ficticios) para pruebas.

## Privacidad

Todo el procesamiento ocurre en el navegador del usuario; los archivos XML nunca se envían a un servidor.
