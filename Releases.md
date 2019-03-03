# Liberación de código (Release)

## Primera release
1. Crear la rama `release#01`
2. Modificar el `<version>` en el `POM.xml` quitando el `SNAPSHOT`
3. Modificar `travis.yml` para que se ejecute el build de las ramas `release-*` (añadir `- /^release-.*$/` )
4. Crear el `tag` del release con 3 dígitos: `git tag -a release-1.0.0 -m "release-1.0.0"`
5. Subir el tag al repositorio remoto: `git push origin release-1.0-0`
6. Merge `release-1.0` into `master` 

## Para posteriores liberaciónes
* para fusionar master con release-1.2 : `git reset --hard <commit-release-1.2>`
* forzar la subida a remoto sin fast forward : `git push --force origin master`

