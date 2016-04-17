# Git Workflow

## Creacion de Branch

Por cada cambio que se desee hacer es importante crear un nuevo feature branch o bugfix (en caso de ser necesario) para que sea mas facil el seguimiento de los cambios.

### Para crear un nuevo brach y empezar a trabajar:

Hacer checkout del branch master  - en el caso de que se quiera partir de la rama de master:
```sh
$ git checkout master
```

Crear un nuevo brach con un nombre informativo que represente el cambio a realizar:
```sh
$ git branch newfeature
```
Cambiar al nuevo brach:

```sh
git checkout newfeature
```