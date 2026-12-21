# PÚBLiCA — Sitio v8

Sitio estático de una sola página (`index.html`).

## Estructura

```
index.html                 página principal
support.js                 runtime de la página (carga React y Babel desde unpkg)
assets/                    ilustraciones de la ciudad (opción 1 y opción 2)
uploads/                   logo de PÚBLiCA
.nojekyll                  evita que GitHub Pages procese el sitio con Jekyll
```

## Publicar con GitHub Pages

1. Subí todo el contenido de esta carpeta a la raíz del repositorio (incluido `.nojekyll`).
2. En el repo: **Settings › Pages › Build and deployment** → Source: *Deploy from a branch*, rama `main`, carpeta `/ (root)`.
3. En un par de minutos queda online en `https://<usuario>.github.io/<repo>/`.

## Ver en local

Abrir `index.html` directamente o servir la carpeta:

```
npx serve .
# o
python3 -m http.server 8000
```

Requiere conexión a internet: las tipografías vienen de Google Fonts y React/Babel de unpkg.com.

## Selector de ilustración

Arriba a la derecha de la ilustración hay dos botones (1 y 2) que alternan entre
`assets/ciudad-congreso-obelisco.jpg` y `assets/ciudad-congreso-obelisco-futuro.jpg`.
Funciona solo con HTML y CSS (radios + `:has()`), sin JavaScript. Para dejar una sola opción, borrá el `<fieldset>` y la `<img>` que no uses en `index.html`.
