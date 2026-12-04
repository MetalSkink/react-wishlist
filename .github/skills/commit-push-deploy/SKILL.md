---
name: commit-push-deploy
description: Validate requested changes, create a commit using this repository's pu DDMM format, push the current branch, and deploy to GitHub Pages through the configured npm script.
---

# Commit, push y deploy

Usa este procedimiento cuando el usuario solicite publicar cambios de este repositorio. No hagas commit, push ni deploy sin una peticion explicita. El flujo `npm run deploy` configurado en `package.json` usa `gh-pages -d dist`; publica en la rama `gh-pages` del remoto `origin` (actualmente `MetalSkink/react-wishlist`) y la actualiza con force push. `deploy.sh` es independiente y no forma parte de este flujo.

## Procedimiento

1. Revisa `git status --short --branch`, el diff completo y los archivos nuevos. Confirma la rama actual, el remoto `origin` y el destino configurado en `package.json`. No incluyas cambios ajenos a la peticion ni secretos. Si el destino no coincide con el repositorio y la rama esperados, o el estado contiene cambios ajenos que no puedes separar con seguridad, detente y consulta al usuario.
2. Ejecuta las comprobaciones pertinentes al cambio. Para este proyecto, usa `npm run build`. No sigas al commit si falla; comunica el error.
3. Agrega solo los archivos revisados que pertenecen a la solicitud. Confirma el contenido del staging con `git diff --cached`.
4. Crea el commit con el formato historico `pu DDMM`, usando el dia y mes actuales con dos digitos cada uno (por ejemplo, `pu 0312` el 3 de diciembre). No agregues descripciones ni cambies mayusculas/minusculas respecto al patron `pu`.
5. Si el commit termina correctamente, publica la rama actual con `git push origin HEAD`. No fuerces el push de la rama de trabajo.
6. Solo despues de un push exitoso, ejecuta `npm run deploy`. El script `predeploy` compila el sitio y `gh-pages -d dist` publica en `gh-pages` de `origin` mediante force push. Esta actualizacion forzada es el mecanismo configurado para GitHub Pages; no la reemplaces por otro destino ni ejecutes comandos de despliegue adicionales.
7. Informa el commit, la rama enviada, el resultado del deploy y cualquier comprobacion fallida. No afirmes que se publico si el comando de deploy fallo.

Si el usuario solicita unicamente la preparacion de cambios o la creacion de esta skill, no ejecutes las acciones de publicacion.
