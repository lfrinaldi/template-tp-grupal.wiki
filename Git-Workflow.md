# Git Workflow

## Creacion de Branch

Por cada cambio que se desee hacer es importante crear un nuevo feature branch o bugfix (en caso de ser necesario) para que sea mas fácil el seguimiento de los cambios. Por esto, el force merge a **master** esta **deshabilitado**.

### Para crear un nuevo brach y empezar a trabajar:

Para evitar que muchos mergeen a master se creo una rama basada en master llamada **develop**.
Solo cuando salga la release se va a mergear a master

Hacer checkout del branch develop  - en el caso de que se quiera partir de la rama develop:

```sh
$ git checkout develop
```


### Creacion de branches
Crear un nuevo brach con un nombre informativo que represente el cambio a realizar:
```sh
$ git branch newfeature
```
Cambiar al nuevo brach:

```sh
git checkout newfeature
```

## Enviar un Pull Request

### Preparar el branch para el PR

Antes de realizar el pull request se tiene que verificar que la rama tenga todos los cambios que tenia la rama origen:
```sh
git pull origin ramaOrigen
```
En caso de que surgieran conflictos, resolverlos y commitear el merge. Luego realizar el PR en github.