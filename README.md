# Venta por mudanza

Página estática con lo que vendo antes de mudarme a Buenos Aires.

## Abrirlo en VS Code

1. Descomprimí el zip y abrí la carpeta `venta-mudanza` con **Archivo > Abrir carpeta**.
2. Instalá la extensión **Live Server**, hacé clic derecho en `index.html` y elegí **Open with Live Server**. (Abrir el HTML con doble clic no carga los productos.)
3. Para trabajar con Claude Code, abrí la terminal en esta carpeta y corré `claude`. Va a leer `CLAUDE.md` con todo el contexto.

## Actualizar

Editá `productos.json`: cambiá `estado` a `reservado` o `vendido`, o el `precio`. Para fotos, copiá la imagen en `fotos/` y poné la ruta en el campo `foto`.

## Subir a Hostinger

En hPanel > Administrador de archivos, subí a `public_html`:
- `index.html`
- `productos.json`
- la carpeta `fotos/`

No subas la carpeta `privado/`.
