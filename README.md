# Calculadora de plaguicidas MDF

App web instalable (PWA) de **Mundo de Fumigaciones S.A.S.** para calcular la preparación de plaguicidas en campo: producto, agua, mezcla total y marcha de aspersión.

- Fuente de las dosis: Matriz de uso de plaguicidas **GLO-PR1-Anexo1 V2**.
- Funciona sin internet después de abrirla una vez.
- Se instala en el celular desde el navegador (Android: Chrome → "Instalar app"; iPhone: Safari → Compartir → "Agregar a pantalla de inicio").

## Archivos

| Archivo | Qué hace |
|---|---|
| `index.html` | La calculadora (pantalla y cálculos) |
| `datos.json` | Datos de la matriz: productos, dosis, coberturas y parámetros de aspersión |
| `manifest.json` | Nombre, ícono y colores de la app en el celular |
| `sw.js` | Guarda la app en el celular para usarla sin internet |
| `icon-*.png` | Íconos de la app |

## Cómo actualizar

1. Cambia primero la matriz en Excel. Luego genera el `datos.json` nuevo y actualiza en él `version` y `actualizada`.
   Los cambios de diseño o de funciones se hacen en `index.html`.
2. En `sw.js`, sube el número de `VERSION` (por ejemplo `v1` → `v2`).
3. Sube los cambios a GitHub. Los celulares toman la versión nueva la próxima vez que abran la app con internet.
