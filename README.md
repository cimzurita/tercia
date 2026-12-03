# Tercia

Juego de cartas de memoria para celular: descubre la carta menor o mayor de cada mano, o una del
centro, y junta tercias antes que los rivales de la computadora. Modos clásico y picante.

Es una aplicación web instalable: un solo `index.html`, sin dependencias ni compilación.

## Archivos

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | El juego completo |
| `manifest.webmanifest` | Nombre, ícono y colores al instalarla en el celular |
| `sw.js` | Permite jugar sin conexión |
| `icons/` | Íconos (`icon.svg` es el original; los PNG salen de él) |

## Probar en la computadora

```bash
npx http-server -p 8080 .
```

Abre `http://localhost:8080`. La instalación y el modo sin conexión funcionan en `localhost` o con `https`.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub (por ejemplo `tercia`) y sube esta carpeta:
   ```bash
   git remote add origin https://github.com/<tu-usuario>/tercia.git
   git push -u origin main
   ```
2. En GitHub: **Settings → Pages → Build and deployment → Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. En unos minutos queda en `https://<tu-usuario>.github.io/tercia/`.

## Instalar en el celular

- **Android (Chrome):** abre la dirección y toca **Instalar aplicación** (o menú ⋮ → *Agregar a pantalla principal*).
- **iPhone (Safari):** abre la dirección, toca **Compartir** → *Agregar a inicio*.

## Publicar una versión nueva

Cambia `VERSION` en `sw.js` (por ejemplo `tercia-v2`) antes de subir los cambios; así los celulares
que ya la tienen instalada descargan la versión nueva la siguiente vez que la abran con conexión.
