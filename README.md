# Vértice Reformas — web

Página web estática (HTML + Tailwind por CDN) creada a partir del diseño de Stitch.

## Estructura

- `index.html` — la página.
- Fotos: de momento son fotos de ejemplo de [Unsplash](https://unsplash.com) (licencia libre), enlazadas desde `index.html`.
  Para usar fotos propias, guárdalas en `img/` y cambia el `src` de cada `<img>` por `img/<nombre>.jpg`.
  Si una foto no carga, se muestra un marcador con la ruta esperada.
- `stitch_web_multireformas_profesionales/` — exportación original del diseño (referencia).
- `serve.ps1` — servidor local para desarrollo en Windows, sin dependencias.

## Ver en local

```powershell
powershell -ExecutionPolicy Bypass -File serve.ps1 -Port 8080
```

Y abrir http://localhost:8080

## Publicación

Publicada en Vercel desde la rama `main`: cada push a `main` despliega la web automáticamente.
