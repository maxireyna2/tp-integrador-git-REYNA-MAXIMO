# Entrega del Trabajo Práctico Integrador

## Datos del participante
- Nombre y apellido: Maximo Reyna
- Curso: [CURSO DE GIT Y GITHUB]


## Enlace al repositorio
https://github.com/maxireyna2/tp-integrador-git-REYNA-MAXIMO


## Comandos utilizados

### Configuración inicial
- `git config --global user.name "Maximo Reyna"`
- `git config --global user.email "maxireyna2@gmail.com"`
- `git config --global --list`

### Comandos básicos de terminal
- `pwd`: mostrar la ruta del directorio actual.
- `ls`: listar archivos y carpetas.
- `cd`: navegar entre carpetas.
- `mkdir`: crear carpetas (`docs`, `src`, `recursos`).
- `clear`: limpiar la pantalla de la terminal.

### Repositorio local y registro de cambios
- `git init`: inicializar el repositorio local.
- `git branch -M main`: renombrar la rama principal de `master` a `main`.
- `git status`: consultar el estado del Working Directory y Staging Area.
- `git add`: preparar archivos en el área de staging (`git add README.md`, `git add .`).
- `git reset`: sacar archivos del área de staging sin perder las modificaciones locales (se utilizó `git reset README.md` y `git reset` para organizar los commits por separado y evidenciar la diferencia entre Working Directory, Staging Area y Repository).
- `git commit -m " "`: registrar cambios en el historial con mensajes descriptivos
- `git log` y `git log --oneline`: consultar el historial de commits.

### Ramas e integración
- `git branch`: listar las ramas existentes.
- `git switch -c actualizar-readme`: crear la rama de trabajo y cambiar a ella.
- `git checkout main`: volver a la rama principal (equivalente a `git switch main` para cambiar de rama).
- `git merge actualizar-readme`: integrar los cambios de la rama de trabajo en `main`.

### Repositorio remoto y sincronización con GitHub
- `git remote add origin https://github.com/maxireyna2/tp-integrador-git-REYNA-MAXIMO.git`: vincular el repositorio local con GitHub.
- `git remote -v`: verificar las URLs del remoto configurado.
- `git push origin main` / `git push -u origin actualizar-readme`: subir las ramas y commits a GitHub.
- `git clone https://github.com/maxireyna2/tp-integrador-git-REYNA-MAXIMO.git`: clonar el repositorio remoto en otra carpeta de la computadora.
- `git pull`: descargar e integrar en la copia local los cambios más recientes publicados en el repositorio remoto de GitHub.

## Descripción del proceso
Se creó la carpeta `tp-integrador-git-REYNA-MAXIMO`, se inicializó Git y se renombró la rama principal a `main`. Se organizaron las carpetas `docs/`, `src/` y `recursos/` junto con `README.md`, realizando commits progresivos y practicando el manejo del área de staging con `git reset`. Luego se vinculó el repositorio con GitHub (`origin`), se creó una Issue, se abrió la rama de trabajo `actualizar-readme` para completar las secciones faltantes del `README.md`, se creó una Pull Request y se integraron los cambios en `main` con `git merge`. Finalmente se probó `git clone` y `git pull` en otra carpeta y se completó este archivo de entrega.

## Problemas encontrados
1. **Múltiples valores en `user.name`:** Al configurar Git apareció el error `warning: user.name has multiple values` porque había valores duplicados en `.gitconfig`. Se resolvió ejecutando `git config --global --replace-all user.name "Maximo Reyna"` y actualizando el `user.email`.
2. **Error al hacer `git add README.md`:** Apareció `fatal: pathspec 'README.md' did not match any files` porque el archivo aún no había sido creado en la carpeta. Se solucionó creándolo y verificando el estado con `ls` y `git status`.

## Reflexión final
Con este trabajo práctico comprendí cómo funciona el ciclo completo de control de versiones entre el entorno local (Working Directory, Staging Area y Repository) y GitHub. Aprendí a mantener un historial ordenado con mensajes claros, a trabajar de forma aislada en ramas para luego integrar los cambios mediante Pull Request y `merge`, y a resolver errores reales de configuración y seguimiento de archivos.