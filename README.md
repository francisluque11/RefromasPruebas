# Vértice Reformas — web

Página web estática (HTML + Tailwind por CDN) creada a partir del diseño de Stitch.

## Estructura

- `index.html` — la página.
- `img/` — fotos de la web. Nombres esperados:
  - `hero.jpg` (portada)
  - `proyecto-bano-chamartin.jpg`
  - `proyecto-local-salamanca.jpg`
  - `proyecto-portal-chamberi.jpg`

  Mientras falte una foto se muestra un marcador con el nombre del archivo.
- `stitch_web_multireformas_profesionales/` — exportación original del diseño (referencia).
- `serve.ps1` — servidor local para desarrollo en Windows, sin dependencias.

## Ver en local

```powershell
powershell -ExecutionPolicy Bypass -File serve.ps1 -Port 8080
```

Y abrir http://localhost:8080

## Publicación

Publicada en Vercel desde la rama `main`: cada push a `main` despliega la web automáticamente.
