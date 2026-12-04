# React Wishlist

Aplicacion de React para mostrar una lista de productos y compartirla. Cada tarjeta puede incluir una imagen, una nota y un enlace para visitar la tienda.

## Requisitos

- Node.js y npm
- Git
- Acceso de escritura al repositorio de GitHub para publicar cambios

## Desarrollo local

Instala las dependencias y arranca el servidor de desarrollo:

```bash
npm install
npm run dev
```

Vite muestra en la terminal la direccion local de la aplicacion. Para comprobar una compilacion de produccion:

```bash
npm run build
npm run preview
```

## Editar la lista

Los productos visibles se definen en `src/assets/products.js`. Cada producto usa estas propiedades:

| Propiedad | Uso |
| --- | --- |
| `nombre` | Nombre que aparece en la tarjeta |
| `img` | URL de la imagen |
| `buyLink` | Enlace opcional al producto |
| `note` | Nota opcional |

La aplicacion esta configurada para servirse desde `/react-wishlist/` en GitHub Pages (`vite.config.js`).

## Publicar cambios

Desde la rama de trabajo, revisa los cambios y ejecuta las comprobaciones pertinentes antes de publicarlos. El formato de commit habitual es `pu DDMM`, usando el dia y mes actuales con dos digitos cada uno (por ejemplo, `pu 0312` para el 3 de diciembre):

```bash
npm run build
git add <archivos-revisados>
git commit -m "pu DDMM"
git push origin HEAD
npm run deploy
```

`npm run deploy` ejecuta la compilacion previa y usa el paquete `gh-pages` para publicar `dist` en la rama `gh-pages` del remoto `origin` (actualmente `MetalSkink/react-wishlist`). El paquete actualiza esa rama mediante force push. Verifica que el remoto y el destino sigan siendo los esperados antes de desplegar; no ejecutes el despliegue si no tienes autorizacion para actualizar esa rama. `deploy.sh` es un script independiente y no lo ejecuta este comando.

La skill reutilizable con el procedimiento detallado esta en `.github/skills/commit-push-deploy/SKILL.md`.
