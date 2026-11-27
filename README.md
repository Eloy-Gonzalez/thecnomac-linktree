# thecnomac — código recuperado de Vercel

Proyecto: `prj_ljO3HYvoVLjWkxeKk5ElTAZPBew9` (`thecnomac`).

El código se recuperó de los archivos fuente que Vercel conserva para el deployment de producción
`dpl_4yyDpgpgv7oHXLb5pomLknKy66J4` (20 sep 2026), usando:

- `GET /v6/deployments/{id}/files` (árbol de archivos)
- `GET /v8/deployments/{id}/files/{fileId}` (contenido en base64)

El repositorio de GitHub vinculado (`Eloy-Gonzalez/thecnomac-linktree`) estaba vacío, por lo que no
había código que clonar. El proyecto no tiene framework, comandos de build ni variables de entorno:
es un sitio HTML estático.

## Estructura

Los archivos del sitio están en la raíz del repositorio, tal como Vercel los sirve en
`https://thecnomac.vercel.app/`:

- `index.html` y las páginas de ciudades (`caracas.html`, `maracay.html`, `lecherias.html`,
  `maracaibo.html`, `puerto-ordaz.html`).
- `images/` con las imágenes del sitio.
- `vercel-project.json` — configuración del proyecto en Vercel.
- `vercel-download-manifest.json` — deployment elegido y lista de archivos recuperados.

## Ver en local

Sirve la raíz del repositorio, por ejemplo:

```powershell
npx serve .
```

También puedes abrir `index.html` directamente en el navegador.
