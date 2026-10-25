## Instalación
Descargado oficialmente desde el sitio web [git-scm.com](https://git-scm.com/). La versión instalada es la _**2.56.0**_  
Como estoy en un dispositivo Linux no he hecho ningún proceso de selección durante la instalación ya que en sistemas Linux la instalación es automática e instantanea

## Configuración
Los principales comandos de configuración inicial aplicados en la terminal fueron:

* `git config --global user.name "Tu Nombre"`: Define el nombre de usuario que aparecerá asociado a todos los commits que realice.
* `git config --global user.email "tu_email@ejemplo.com"`: Registra el correo electrónico vinculado a la cuenta de GitHub para identificar las contribuciones.
* `git config --global core.editor "code --wait"`: Configura Visual Studio Code como el editor predeterminado para escribir mensajes de commit o resolver conflictos.

## Uso

| Comando | Función |
| :--- | :--- |
| `git init` | Inicializa un nuevo repositorio Git local en la carpeta actual |
| `git clone <url>` | Crea una copia local de un repositorio remoto existente en GitHub |
| `git status` | Muestra el estado actual del proyecto (archivos modificados, rastreados o en staging) |
| `git add <archivo>` | Agrega cambios de un archivo específico al área de preparación (*staging area*) |
| `git add .` | Agrega todos los archivos modificados y nuevos al área de preparación |
| `git commit -m "mensaje"` | Guarda los cambios del área de preparación en el historial local con un mensaje explicativo |
| `git push` | Envía los commits locales guardados a la rama correspondiente en el repositorio remoto de GitHub |
| `git pull` | Descarga y aplica los últimos cambios del repositorio remoto a la copia local |
| `git branch` | Lista todas las ramas locales del proyecto e indica en cuál te encuentras |
| `git log --oneline` | Muestra el historial completo de commits realizados de manera compacta, cada commit en una línea de texto |

## Mi flujo de trabajo
1. Añado o modifico los archivos necesarios.
2. Añado los archivos modificados mediante `git add .`.
3. Confirmo los cambios en el historial local ejecutando `git commit -m "Mensaje"`.
4. Subo los cambios actualizados al repositorio de GitHub con el comando `git push`.
5. Compruebo en la web de GitHub que los cambios y commits se hayan publicado correctamente.

## Un problema que tuve
* **Descripción del problema:** Al intentar subir mis commits con `git push`, la consola mostró un error de rechazo indicando que lno había indicado un repositorio remoto: `fatal: No configured push destination.
Either specify the URL from the command-line or configure a remote repository using
    git remote add <name> <url>`.
* **Solución:** Copié la URL del repositorio remoto y se la asigné al repositorio local dándole el nombre por defecto **origin** mediante el comando `git remote add origin https://github.com/tu-usuario/tu-repositorio.git` y volví a subir los archivos asegurándome de que se suban al remoto correcto mediante `git push -u origin main` 