# Guia fundamental de Git

Referencia practica para trabajar con repositorios locales y remotos como
GitHub.

## 1. Conceptos basicos

- **Repositorio local:** copia del proyecto en tu ordenador.
- **Repositorio remoto:** repositorio alojado en GitHub u otro servidor.
- **Commit:** registro de cambios guardado en el historial local.
- **Rama:** linea independiente de trabajo.
- **`origin`:** nombre habitual del repositorio remoto principal.
- **Rama remota:** referencia local del estado conocido del remoto, por ejemplo
  `origin/develop`. No es una rama local de trabajo.
- **`HEAD`:** commit o rama que tienes actualmente seleccionada.

El flujo normal es:

```text
archivos -> staging -> commit local -> push -> GitHub
GitHub -> fetch/pull -> repositorio local
```

## 2. Configuracion inicial

### `git config`

Configura la identidad y las preferencias de Git.

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
git config --global init.defaultBranch main
git config --list
```

Parametros importantes:

- `--global`: aplica la configuracion a todos tus repositorios.
- `--local`: aplica la configuracion solo al repositorio actual.
- `--list`: muestra la configuracion activa.
- `--get <clave>`: consulta una clave concreta.

## 3. Crear u obtener un repositorio

### `git clone`

Descarga un repositorio remoto y crea una copia local.

```bash
git clone <url>
git clone <url> <carpeta>
git clone --branch develop <url>
```

Parametros importantes:

- `<url>`: URL HTTPS o SSH del repositorio.
- `<carpeta>`: nombre de la carpeta local.
- `--branch <rama>` o `-b <rama>`: clona y selecciona una rama concreta.
- `--depth 1`: descarga solo el historial mas reciente; reduce el tamaño, pero
  limita algunas operaciones sobre el historial.

Clonar normalmente descarga referencias de todas las ramas remotas, pero solo
crea localmente la rama por defecto. Para crear una rama local desde una remota:

```bash
git switch --track origin/develop
```

### `git init`

Crea un repositorio Git dentro de la carpeta actual.

```bash
git init
git init -b main
```

No se necesita `git init` si el proyecto ya fue clonado.

## 4. Revisar cambios

### `git status`

Muestra la rama actual, archivos modificados, preparados y sin seguimiento.

```bash
git status
git status --short
```

- `--short` o `-s`: muestra una version resumida.

### `git diff`

Muestra cambios que aun no fueron agregados al staging.

```bash
git diff
git diff -- <archivo>
git diff --check
```

- `-- <archivo>`: limita la comparacion a un archivo.
- `--check`: detecta errores comunes de espacios.

Para ver cambios que ya estan en staging:

```bash
git diff --staged
```

### `git log`

Consulta el historial de commits.

```bash
git log
git log --oneline
git log --oneline --graph --decorate --all
git log -n 5
```

- `--oneline`: muestra cada commit en una linea.
- `--graph`: dibuja las ramas y fusiones.
- `--decorate`: muestra nombres de ramas y etiquetas.
- `--all`: incluye todas las ramas.
- `-n <numero>`: limita la cantidad de commits.

## 5. Preparar y guardar cambios

### `git add`

Agrega cambios al staging, que es la lista de cambios del proximo commit.

```bash
git add <archivo>
git add src/ docs/
git add -A
git add -p
```

- `<archivo>`: agrega un archivo especifico.
- `-A`: agrega modificaciones, archivos nuevos y eliminaciones del repositorio.
- `-p`: permite seleccionar partes concretas de un archivo.

Revisa siempre el resultado con `git diff --staged` antes de confirmar.

### `git commit`

Guarda el contenido del staging en el historial local.

```bash
git commit -m "Agrega autenticacion"
git commit
git commit --amend
```

- `-m "<mensaje>"`: establece el mensaje del commit.
- `--amend`: reemplaza el ultimo commit. Evita usarlo si ese commit ya fue
  compartido con otras personas.

Un flujo habitual es:

```bash
git status
git add <archivos>
git diff --staged
git commit -m "Describe el cambio"
```

## 6. Deshacer cambios

### `git restore`

Descarta cambios no confirmados o quita archivos del staging.

```bash
git restore <archivo>
git restore --staged <archivo>
git restore --source <commit> -- <archivo>
```

- Sin `--staged`: descarta cambios del archivo que aun no estan en un commit.
- `--staged`: quita el archivo del staging, pero conserva sus cambios.
- `--source <commit>`: recupera el archivo desde otro commit.

La primera forma puede eliminar cambios locales. Revisa `git diff` antes de
usarla.

### `git revert`

Crea un nuevo commit que invierte los cambios de otro commit. Es la opcion
segura para deshacer cambios que ya fueron publicados.

```bash
git revert <commit>
git revert <commit-inicial>..<commit-final>
```

- `<commit>`: identificador, normalmente los primeros caracteres del hash.

### `git reset`

Mueve la referencia de la rama y debe usarse con cuidado.

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
```

- `--soft`: quita el commit, pero conserva los cambios en staging.
- `--mixed` o sin modo: quita el commit y deja los cambios en los archivos.
- `--hard`: elimina commits y cambios locales. No usarlo sin confirmar antes
  que no se perdera trabajo.

## 7. Ramas

### `git branch`

Crea, lista o elimina ramas locales.

```bash
git branch
git branch -a
git branch -r
git branch <nombre>
git branch -d <nombre>
```

- Sin parametros: muestra ramas locales.
- `-a`: muestra ramas locales y remotas.
- `-r`: muestra solo ramas remotas.
- `<nombre>`: crea una rama sin cambiarte a ella.
- `-d <nombre>`: elimina una rama local ya fusionada.

### `git switch`

Cambia de rama o crea una rama nueva.

```bash
git switch main
git switch -c feature/login
git switch --track origin/develop
```

- `-c <nombre>`: crea y selecciona una rama local.
- `--track <remota>`: crea una rama local vinculada a la rama remota.

En este proyecto, una feature debe crearse desde `develop`:

```bash
git switch develop
git pull
git switch -c feature/nombre-del-cambio
```

## 8. Repositorios remotos

### `git remote`

Administra las direcciones de los repositorios remotos.

```bash
git remote -v
git remote add origin <url>
git remote get-url origin
git remote set-url origin <nueva-url>
git remote remove origin
```

- `-v`: muestra URLs de lectura y escritura.
- `add <nombre> <url>`: agrega un remoto.
- `set-url`: cambia la URL de un remoto.
- `remove`: elimina la referencia local al remoto; no elimina el repositorio
  de GitHub.

### `git fetch`

Descarga commits y actualiza referencias remotas sin modificar tu rama actual.

```bash
git fetch origin
git fetch --all
git fetch --prune origin
```

- `<remoto>`: remoto concreto, normalmente `origin`.
- `--all`: consulta todos los remotos.
- `--prune`: elimina referencias remotas locales de ramas borradas en el
  servidor.

Es la opcion mas segura para inspeccionar cambios remotos antes de integrarlos.

### `git pull`

Descarga cambios y los integra en la rama actual. Normalmente equivale a
`fetch` seguido de `merge`.

```bash
git pull
git pull origin develop
git pull --rebase origin develop
```

- `origin`: remoto desde el que descargar.
- `develop`: rama remota que se quiere integrar.
- `--rebase`: reaplica tus commits locales encima de los cambios remotos y
  evita un commit de merge en muchos casos.

Antes de usarlo, revisa que no tengas cambios locales sin guardar. Si aparecen
conflictos, Git detendra la operacion y tendras que resolverlos.

### `git push`

Publica commits locales en un repositorio remoto.

```bash
git push
git push -u origin feature/login
git push origin develop
git push --delete origin feature/login
```

- `-u` o `--set-upstream`: vincula la rama local con la remota; suele usarse
  solo en el primer push de una rama.
- `origin`: remoto de destino.
- `feature/login`: rama que se publica.
- `--delete`: elimina una rama del remoto.

En el primer push de una feature:

```bash
git push -u origin feature/login
```

Luego normalmente basta con:

```bash
git push
git pull
```

Evita `git push --force`. Si es imprescindible reescribir una rama propia,
`git push --force-with-lease` ofrece una proteccion adicional, pero sigue
siendo una operacion riesgosa y no debe usarse sobre `main`, `develop` o
`testing` sin autorizacion.

## 9. Integrar ramas

### `git merge`

Integra otra rama en la rama actual.

```bash
git switch develop
git merge feature/login
git merge --no-ff feature/login
```

- `--no-ff`: crea siempre un commit de merge, conservando la existencia de la
  rama integrada.

Si hay conflictos:

```bash
git status
# Edita los archivos marcados y elimina los separadores de conflicto.
git add <archivo-resuelto>
git commit
```

Para cancelar un merge en curso:

```bash
git merge --abort
```

En este proyecto, la integracion prevista es:

```text
feature/* -> develop -> testing -> main
```

No se debe fusionar `develop` directamente con `main`.

### `git rebase`

Reaplica commits sobre otra base y mantiene un historial lineal.

```bash
git switch feature/login
git rebase develop
git rebase --abort
```

- `--abort`: cancela el rebase y vuelve al estado anterior.

No hagas rebase de ramas compartidas, porque cambia los identificadores de sus
commits.

## 10. Guardar trabajo temporal

### `git stash`

Guarda temporalmente cambios sin crear un commit.

```bash
git stash push -m "Trabajo temporal"
git stash push --include-untracked -m "Incluye archivos nuevos"
git stash list
git stash pop
git stash apply stash@{0}
git stash drop stash@{0}
```

- `push -m`: guarda un stash con una descripcion.
- `--include-untracked` o `-u`: incluye archivos nuevos sin seguimiento.
- `list`: lista los stashes.
- `pop`: aplica y elimina el stash mas reciente.
- `apply`: aplica el stash, pero lo conserva en la lista.
- `drop`: elimina un stash concreto.

## 11. Etiquetas y consulta avanzada

### `git tag`

Marca un commit, normalmente para versiones.

```bash
git tag
git tag v1.0.0
git tag -a v1.0.0 -m "Primera version"
git push origin v1.0.0
git push origin --tags
```

- `-a`: crea una etiqueta anotada.
- `-m`: agrega el mensaje de la etiqueta.
- `--tags`: publica todas las etiquetas locales que aun no estan en el remoto.

### `git show`

Muestra los detalles de un commit, etiqueta u objeto.

```bash
git show <commit>
git show --stat <commit>
```

- `--stat`: muestra un resumen de archivos y lineas modificadas.

### `git reflog`

Muestra movimientos recientes de `HEAD` y referencias locales. Puede ayudar a
encontrar commits despues de un reset o rebase accidental.

```bash
git reflog
```

## 12. Flujo diario recomendado

```bash
# Actualizar la rama base
git switch develop
git pull --rebase origin develop

# Crear una rama para el cambio
git switch -c feature/nombre-del-cambio

# Trabajar y revisar
git status
git diff

# Guardar un commit pequeno y claro
git add <archivos>
git diff --staged
git commit -m "Describe el cambio"

# Publicar la feature
git push -u origin feature/nombre-del-cambio
```

Despues, se crea el pull request siguiendo el flujo del proyecto. Antes de
fusionar, deben pasar las verificaciones requeridas.

## 13. Errores frecuentes

### "No aparece una rama remota"

Actualiza las referencias:

```bash
git fetch origin
git branch -r
```

### "No puedo hacer push porque el remoto tiene cambios"

Integra primero los cambios remotos:

```bash
git pull --rebase origin <rama>
git push
```

Si hay conflictos, resuelvelos, ejecuta las pruebas y continua el rebase con:

```bash
git add <archivo-resuelto>
git rebase --continue
```

### "Commit accidentalmente un archivo"

Si el archivo solo esta en staging y aun no hiciste el commit:

```bash
git restore --staged <archivo>
```

Si el archivo ya fue incluido en el ultimo commit y aun no lo publicaste:

```bash
git reset HEAD^ -- <archivo>
git commit --amend --no-edit
```

El primer comando conserva el archivo en tu carpeta, pero lo quita del commit
que se esta reconstruyendo.

Si el commit ya fue publicado, evita reescribir el historial y usa un nuevo
commit o `git revert`.

## 14. Regla practica

Antes de cualquier operacion importante:

```bash
git status
```

Verifica la rama actual y revisa los cambios antes de hacer `commit`, `merge`,
`pull` o `push`.
