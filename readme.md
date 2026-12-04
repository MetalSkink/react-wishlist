# React Wishlist

Aplicación de wishlist hecha con React y Vite. Muestra productos con enlaces de compra y se publica en GitHub Pages.

## Requisitos

- Node.js y npm
- Acceso de escritura al repositorio para publicar cambios y desplegar

## Desarrollo local

```bash
npm install
npm run dev
```

Vite muestra en la terminal la dirección local para abrir la aplicación.

## Editar productos

Modifica `src/assets/products.js`. Cada producto usa estas propiedades:

```js
{
  nombre: 'Nombre del producto',
  img: 'https://example.com/imagen.jpg',
  buyLink: 'https://example.com/comprar',
  note: 'Nota opcional'
}
```

## Build y despliegue

```bash
npm run build
npm run deploy
```

`npm run deploy` ejecuta primero el build y publica `dist` en la rama `gh-pages`. La ruta base de GitHub Pages está configurada en `vite.config.js`.

## Publicar cambios

El formato de commit usado en este repositorio es `pu DDMM`, donde `DDMM` es el día y mes con dos dígitos cada uno (por ejemplo, `pu 0312` para el 3 de diciembre). Después de crear el commit, publica la rama actual y despliega:

```bash
git push
npm run deploy
```

La skill [`commit-push-deploy`](.github/skills/commit-push-deploy/SKILL.md) contiene el flujo completo y sus comprobaciones previas.
