# APRENDIENDO GIT IN SPANGLISH

**`git config`:** Establece valores de configuración para tu usuario, email.
> Ejemplos:  
> git config --global user.name "Mi nombre"  
> git config --global user.email "usuario@dominio.com"

**`git init`:** Inicializa un repositorio git.
 
**`git clone`:** Crea una copia de repositorio GIT de una fuente externa. También añade la ubicación original como remota de modo que puedas traerlo de nuevo y lanzarlo si tienes permisos. 
> Ejemplo:  
> git clone git@github.com:user/test.git

**`git add`**: Añade cambios que hayas realizado en tu documento.
> Ejemplo:  
> git add .

**`git rm`:** Elimina archivos, en consecuencia de esto ya no podrán ser rastreados.
> Ejemplo:  
> git rm filename

**`git commit`:** Para comentar cambios realizados en el documento. 

**`git status`:** Te muestra el estado de los archivos.
 
**`git branch`:** Para listar las ramas existentes, incluyendo las ramas remotas, si se proporciona ‘-a’. Crea una nueva rama si se proporciona un nombre. 
> Ejemplo:  
> git branch -a * master remotes/origin/master

**`git merge`:** Fusiona una o más ramas con otra rama activa y crea automáticamente un nuevo commit si no hay conflictos.
> Ejemplo:  
> git merge newbranchversion

**`git reset`:** Resetea tu docuemnto y directorio de trabajo al último estado comprometido.
> Ejemplo:  
> git reset --hard HEAD

**`git tag`:** Marca un commit específico con un identificador simple y legible que nunca se mueve. 
> Ejemplo:  
> git tag -a v1.0 -m 'this is version 1.0 tag'

**`git pull`:** Obtiene los archivos del repositorio remoto y los combina con el local. 
> Ejemplo:  
> git pull origin

**`git push`:** Envía todos los objetos modificados localmente al repositorio remoto. 
> Ejemplo:  
> git push origin master

**`git remote`:** Muestra todas las versiones remotas de tu repositorio.     
> Ejemplo:  
> git remote origin

**`git log`:** Muestra una lista de confirmaciones en una rama que incluye los detalles correspondientes. 
> Ejemplo:  
> git log commit
 
**`git diff`:** Genera archivos parche o estadísticas de diferencias entre rutas o archivos en tu repositorio git, o tu índice o tu directorio de     ensayo.

**`git archive`:** Crea un archivo tar o zip que incluye el contenido de un solo árbol desde tu repositorio.
> Ejemplo:  
> git archive --format=zip master^ README >file.zip

**`git gc`:** Recolector de basura para tu repositorio. Optimiza tu repositorio. Debe ejecutarse ocasionalmente.

**`git fsck`:** Realiza una comprobación de integridad del sistema de archivos Git, identificando objetos corruptos. 

**`git prune`:** Elimina objetos ya que no apuntan a ningún objeto en ninguna rama accesible.