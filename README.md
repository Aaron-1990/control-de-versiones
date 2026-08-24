# Control de versiones

Ejercicio de control de versiones con Git y GitHub.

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

## Autor

Aaron Zapata
