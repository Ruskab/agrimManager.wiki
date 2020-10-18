# Liberación de código (Release)

## Primera release
1. Crear la rama `release#01`
2. Modificar el `<version>` en el `POM.xml` quitando el `SNAPSHOT`
3. Modificar `travis.yml` para que se ejecute el build de las ramas `release-*` (añadir `- /^release-.*$/` )
4. Crear el `tag` del release con 3 dígitos: `git tag -a release-1.0.0 -m "release-1.0.0"`
5. Subir el tag al repositorio remoto: `git push origin release-1.0-0`
6. Merge `release-1.0` into `master` 

**Ejemplo primera release**

![image](https://user-images.githubusercontent.com/16058725/56422519-2d90c180-62a8-11e9-8778-5bee4da79d82.png)


## Para posteriores liberaciónes
* para fusionar master con release-1.2 : `git reset --hard <commit-release-1.2>`
* forzar la subida a remoto sin fast forward : `git push --force origin master`


![image](https://user-images.githubusercontent.com/16058725/96366966-443d0080-114b-11eb-9112-e6b9f9e7ed2a.png)


![image](https://user-images.githubusercontent.com/16058725/96366968-4b640e80-114b-11eb-9579-4dc1535a5858.png)
