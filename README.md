# Control de versiones

Ejercicio de control de versiones con Git y GitHub.

## Repositorio

- **Repositorio:** https://github.com/Aaron-1990/control-de-versiones
- **Rama de trabajo:** https://github.com/Aaron-1990/control-de-versiones/tree/feature-aaron
- **Historial de commits:** https://github.com/Aaron-1990/control-de-versiones/commits/feature-aaron

## Objetivo

Practicar el flujo basico de trabajo con ramas: crear un repositorio, trabajar
sobre una rama de feature aislada del historial principal y registrar los
cambios mediante commits con mensajes descriptivos.

## Flujo de trabajo aplicado

1. Crear el repositorio local e inicializarlo sobre la rama `main`.
2. Publicar el repositorio en GitHub y sincronizar `main` con el remoto.
3. Crear la rama `feature-aaron` a partir de `main`.
4. Realizar los cambios en la rama de feature, con un commit por cambio.
5. Publicar la rama en el remoto para su revision.

## Comandos utilizados

| Comando | Proposito |
|---------|-----------|
| `git init -b main` | Inicializa el repositorio local sobre la rama `main` |
| `git switch -c feature-aaron` | Crea la rama de feature y se posiciona en ella |
| `git add <archivo>` | Prepara los cambios para el commit |
| `git commit -m "<mensaje>"` | Registra los cambios en el historial |
| `git push -u origin feature-aaron` | Publica la rama en el repositorio remoto |

## Cambios realizados en la rama `feature-aaron`

| # | Cambio | Archivo |
|---|--------|---------|
| 1 | Modificar un archivo existente | `README.md` — se documenta el flujo de trabajo y los comandos utilizados |
| 2 | Agregar un archivo nuevo | `CHANGELOG.md` — bitacora de cambios por rama |

## Historial de commits

```
613cdb1  Agrega CHANGELOG con el registro de cambios por rama   (feature-aaron)
db48f74  Documenta el flujo de trabajo con ramas en el README   (feature-aaron)
a392bf1  Inicializa repositorio con README y gitignore          (main)
```

## Autor

Aaron Zapata
