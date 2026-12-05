# Auditoría inicial de la sesión 1

Fecha: 5 de diciembre de 2026
Estado: base de trabajo, sin reemplazar el sitio publicado.

## Decisión

Se creó el repositorio `misitioweb-v2` como copia de trabajo del sitio actual. La versión publicada sigue siendo `misitioweb` y no se modificó. La copia nueva se marca con `noindex,nofollow` y un `robots.txt` que impide su indexación mientras sea un entorno de revisión.

## Inventario

- 44 archivos HTML en total.
- 12 páginas principales en la raíz.
- 16 prácticas en el curso de Hidráulica.
- 2 herramientas publicadas: Canales y FGV.
- 9 rutas de la plataforma SolO3Agua.
- 2 archivos de la plantilla de laboratorio.
- Tamaño aproximado: 58 MB.
  - PDF: 38 MB.
  - Video: 6.5 MB.
  - SolO3Agua: 5 MB.
  - Imágenes: el resto.

## Qué se conserva

- El contenido, los estilos, los simuladores y las rutas existentes.
- La identidad visual del sitio: papel, tinta azul, bronce y tipografía serif.
- Los respaldos del repositorio original, que no se copiaron a esta versión.

## Correcciones aplicadas en la base

- Se agregó `noindex,nofollow` a las páginas principales y `Disallow: /` en `robots.txt`.
- Se agregó `.nojekyll` para que GitHub Pages no procese la copia con Jekyll.
- Se corrigieron tres enlaces sin extensión que dependían de reescrituras de Vercel:
  - `materiales/calidad-del-agua/revision-sistematica`
  - `materiales/calidad-del-agua/riesgos-cloro`
  - `herramientas/fgv`
- Se retiró `vercel.json` de la copia de prueba para no confundir la publicación con GitHub Pages.

## Pendientes detectados

1. La navegación todavía no incluye el Blog; se agrega en la sesión 3.
2. Hay enlaces internos de SolO3Agua que parecen rotos si se resuelven sin su `<base href="../">`; hay que probarlos en navegador, no solo con un verificador de rutas.
3. Se corrigió la base absoluta `/plantillas/laboratorio/` por una base relativa `./` para que funcione en la subcarpeta de GitHub Pages.
4. El sitio pesa 58 MB por los PDF y videos. Se puede optimizar después; no conviene borrar archivos antes de revisar qué enlaces los usan.
5. Falta la comprobación visual en móvil, escritorio y modo oscuro de esta copia.

## Criterio de cierre de la sesión 1

La sesión 1 se cierra cuando la copia esté publicada en GitHub Pages, con portada y navegación visibles, y el sitio actual siga intacto. Las correcciones de contenido y el blog quedan para las sesiones siguientes.
