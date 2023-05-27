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

### Estructura de un mensaje de commit
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/71b6b4ba-7637-4782-9f18-b82e246e83f4)

### Tipos de commits  

* **feat:** Una nueva característica o funcionalidad.
* **fix:** Un error corregido.
* **BREAKING CHANGE:** Un cambio que contenga esta palabra en el footer del mensaje o un signo ! despues del tipo o scope, rompe la compatibilidad con versiones anteriores.

Se permiten también los siguientes tipos:  

* **build:** Cambios que afectan el sistema de compilación o dependencias externas (ej. cambios en el package.json).
* **ci:** Cambios en nuestros archivos y scripts de configuración de integración continua.
* **docs:** Cambios en la documentación.
* **chore:** Otros cambios que no afectan el código fuente.
* **perf:** Un cambio de código que mejora el rendimiento.
* **refactor:** Un cambio de código que no corrige un error ni agrega una característica.
* **style:** Cambios que no afectan el significado del código (espacios en blanco, formato, puntos y comas faltantes, etc).
* **test:** Agregar pruebas faltantes o corregir pruebas existentes.