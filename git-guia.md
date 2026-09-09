# Guia fundamental de Git

Referencia practica para trabajar con repositorios locales y remotos como
GitHub.

## 1. Crear u obtener un repositorio

### `git clone`

Descarga un repositorio remoto y crea una copia local.

```bash
git clone <url>
git clone <url> <carpeta>
```

```bash
git switch --track origin/develop
```

### `git init`

Crea un repositorio Git dentro de la carpeta actual.

## 2. Revisar cambios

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


## 3. Preparar y guardar cambios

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

## 4. Deshacer cambios

### `git restore`

Descarta cambios no confirmados o quita archivos del staging.

```bash
git restore <archivo>
```
### 

## 5. Ramas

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

## 6. Repositorios remotos

### `git remote`

Administra las direcciones de los repositorios remotos.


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

No se debe fusionar `develop` directamente con `main`.

### `git rebase`

Reaplica commits sobre otra base y mantiene un historial lineal.

## 7. Guardar trabajo temporal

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