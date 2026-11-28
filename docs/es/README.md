<div align="center">

<img src="../assets/git-swapping-mark.svg" width="96" height="96" alt="Símbolo de dos perfiles de Git Swapping" />

# Git Swapping

[English](../../README.md) · **Español** · [Italiano](../it/README.md)

**Cada repositorio, con su cuenta.**

Perfiles de Git por repositorio desde PowerShell.

[![v0.1.0-alpha.3](https://img.shields.io/badge/release-v0.1.0--alpha.3-256b56?style=flat-square)](../releases/v0.1.0-alpha.3.md) [![CI](https://github.com/karatekah/git-swapping/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/karatekah/git-swapping/actions/workflows/ci.yml) [![Windows](https://img.shields.io/badge/plataforma-Windows-64748b?style=flat-square)](#requisitos)

[Inicio rápido](#inicio-rápido) · [Comandos](#comandos) · [Notas de la alfa.3](../releases/v0.1.0-alpha.3.md) · [Reportar un error](https://github.com/karatekah/git-swapping/issues)

</div>

---

Asigna un perfil una vez y trabaja en cada proyecto con su identidad local. **Alfa experimental:** remotos HTTPS de GitHub, configuración local y verificaciones explícitas.

## Qué incluye la alfa

- Identidad local mediante `user.name` y `user.email`, conservando la configuración global.
- Selección del perfil por propietario o vinculación explícita a un repositorio compartido en la versión de desarrollo.
- Comprobación de las URLs de descarga y envío; se actualiza también un `pushurl` explícito. Ambas deben apuntar al mismo repositorio.
- Escrituras preparadas bajo bloqueo y sustitución atómica de la configuración, evitando cambios parciales.
- Errores reales ante fallos de Git, remotes ausentes, URLs incompatibles o identidades que no coinciden.
- Datos reales en `profiles.psd1`, excluido de Git. Solo se publica una plantilla.

## Requisitos

Windows PowerShell 5.1 o PowerShell 7 en Windows; Git 2.31 o posterior en `PATH`; autenticación HTTPS ya configurada, por ejemplo con Git Credential Manager.

Se admite un repositorio de trabajo normal con una URL de descarga en `origin` y como máximo una URL explícita de envío. Esta alfa no admite SSH, repositorios bare, GitHub Enterprise, múltiples URLs ni archivos de configuración que sean enlaces. La sustitución atómica requiere un sistema de archivos local compatible.

## Inicio rápido

Estas instrucciones usan `main`, que incluye el instalador y la gestión interactiva de perfiles introducidos en `v0.1.0-alpha.3`.

```powershell
git clone https://github.com/karatekah/git-swapping.git
cd git-swapping
.\install.ps1
git-profile list
```

El instalador pide una etiqueta, el nombre y correo para los commits y el usuario de GitHub por cada perfil. Puedes usar etiquetas como `personal` o `trabajo`. Puedes usar un correo `noreply` de GitHub para tus commits.

El comando queda disponible en la sesión actual y en futuras sesiones del mismo host de PowerShell. Ejecuta el instalador en cada edición o host que uses. Si ya existe `profiles.psd1`, reutiliza las cuentas y crea un respaldo del perfil de PowerShell antes de modificarlo.

## Trabajar en un repositorio propio

Si el proyecto ya existe en GitHub, usa `git clone URL_HTTPS` y entra en la carpeta clonada. Git configura `origin` al clonar. Si estás empezando un proyecto local, crea primero un repositorio vacío en GitHub con la cuenta correspondiente. Dentro de la carpeta de tu proyecto, sustituye la URL del ejemplo por la tuya:

```powershell
git init -b main
git remote add origin https://github.com/tu-cuenta/proyecto.git
```

En la versión de desarrollo, ejecuta `git-profile start` dentro del repositorio antes de tu primer commit. Git Swapping selecciona el perfil del propietario de `origin`, previsualiza los ajustes que necesita aplicar y te pide confirmación. Muestra el repositorio, el perfil, la rama actual y la URL de push. Para publicar un proyecto nuevo en `main`, sustituye `README.md` por los archivos que hayas creado:

```powershell
git-profile start
git add README.md
git commit -m "Initial commit"
git push -u origin main
```

## Trabajar como colaborador

Acepta la invitación en GitHub con la cuenta que vas a usar o comprueba que esa cuenta ya tiene permiso de escritura. Clona el repositorio compartido por HTTPS y entra en la carpeta. Si ya lo clonaste, abre esa carpeta y ejecuta `git-profile start`.

```powershell
git clone https://github.com/organizacion/proyecto.git
cd proyecto
git-profile start
```

La primera vez, elige el perfil con acceso al repositorio y escribe `y` si los cambios de la vista previa son los esperados. Las siguientes veces reutiliza el perfil del clon y solo pregunta si hay ajustes que guardar. Pulsa Enter para cancelar. Si el repositorio es privado y el gestor de credenciales tiene varias cuentas, agrega el usuario antes de `@github.com` en la URL de clonación para indicar qué cuenta usar.

`start` te deja en tu rama actual. Si estás en `main` y el proyecto permite el envío directo, haz tus commits y ejecuta `git push origin main`. Si el proyecto exige un pull request, crea una rama con `git switch -c arreglo-login`, haz tus commits, envíala con `git push -u origin arreglo-login` y abre el PR. Si solo tienes acceso de lectura y se permiten forks, clona tu fork y prepáralo con el flujo de un repositorio propio.

## Aplicar un perfil explícitamente

`git-profile use -Auto -WhatIf` previsualiza el perfil de colaboración guardado o el perfil del propietario de `origin`. `git-profile use -Auto` lo aplica directamente. Usa `git-profile use personal` para indicar un perfil o `git-profile use trabajo -Repository organizacion/proyecto` para vincular explícitamente una cuenta de colaboración. Si cambia el repositorio de `origin`, `start` se detiene para que revises el destino y vuelvas a vincular la cuenta correspondiente. `git-profile status` muestra el diagnóstico local detallado.

## Comandos

| Comando | Función |
| --- | --- |
| `git-profile` o `git-profile help` | Mostrar uso y versión |
| `git-profile list` | Listar perfiles, incluso fuera de un repositorio |
| `git-profile add PERFIL` | Crear un perfil con la identidad para los commits y el usuario de GitHub |
| `git-profile edit PERFIL` | Editar un perfil guardado. Pulsa Enter para conservar el valor de un campo |
| `git-profile remove PERFIL` | Eliminar un perfil guardado tras confirmarlo |
| `git-profile current` | Mostrar la identidad local y las URLs efectivas de descarga y envío de `origin` |
| `git-profile start` | Preparar el repositorio actual y confirmar los cambios locales |
| `git-profile use PERFIL` | Validar y aplicar el perfil elegido en el repositorio |
| `git-profile use PERFIL -Repository PROPIETARIO/REPO` | Aplicar y guardar un perfil de colaboración para este clon |
| `git-profile use -Auto` | Aplicar el perfil de colaboración guardado o seleccionar según el propietario de `origin` |
| `git-profile use -Auto -WhatIf` | Ver el perfil, la identidad y las URLs efectivas sin escribir cambios. También funciona con un perfil explícito |
| `git-profile check` | Comprobar el perfil esperado, los destinos de `origin`, el remoto de envío predeterminado y las identidades efectivas de autor y committer |
| `git-profile status` | Mostrar el perfil esperado, las identidades efectivas y el origen de los ajustes en conflicto |
| `git-profile audit [CARPETA]` | Revisar de forma recursiva el perfil esperado y los problemas de configuración de cada árbol de trabajo Git |

Ejecuta `list`, `add`, `edit` o `remove` desde cualquier carpeta. Estos comandos administran las cuentas de tu archivo local `profiles.psd1`. Para aplicar una identidad editada, ejecuta `git-profile use PERFIL` dentro del repositorio. Escribe `y` para confirmar una eliminación o pulsa Enter para cancelarla. Al eliminar un perfil guardado, los repositorios conservan la identidad y las URLs que ya se habían aplicado. Si la lista queda vacía, puedes volver a crear un perfil con `add`.

Los errores lanzan excepciones de PowerShell, capturables con `try` / `catch`. La función no cierra tu terminal. `use` confirma que se guardó la configuración; ejecuta `check` para detectar otras opciones que sobrescriban la identidad.

En la versión de desarrollo, `git-profile audit 'C:\Proyectos'` revisa la carpeta y sus subcarpetas sin conexión y en modo de solo lectura. Si omites la ruta, comienza en la carpeta actual. Omite las subcarpetas enlazadas. El resultado `OK` indica que la configuración local pasó las comprobaciones. Cada fila `Review` indica en `NextAction` qué hacer dentro del árbol de trabajo. Un ajuste que sobrescribe la identidad o un conflicto con el remoto tiene prioridad. La auditoría recomienda `git-profile use -Auto -WhatIf` tras validar las URLs propuestas. El siguiente comando incluye los motivos completos.

```powershell
git-profile audit 'C:\Proyectos' | Where-Object Result -eq 'Review' | Format-List *
```

Si `git push` sin argumentos selecciona un destino distinto de `origin`, `check` y `status` muestran el ajuste responsable y su origen. La comprobación se ejecuta sin conexión. `use` requiere que `origin` esté definido directamente en la configuración local de Git. Si hay una regla `includeIf.hasconfig:remote.*.url`, configura `origin` con la cuenta HTTPS deseada antes de ejecutar `use`.

## Identidad y autenticación

El autor del commit, el usuario de la URL y la credencial de autenticación son datos distintos. `check` funciona sin red y no comprueba permisos remotos. Un fetch correcto demuestra acceso de lectura; no demuestra permisos de envío ni identifica la credencial utilizada.

La herramienta conserva las credenciales existentes y la configuración global, y no cambia la cuenta activa de `gh`. Los commits anteriores mantienen sus metadatos; configurar `noreply` protege los commits nuevos.

## Arquitectura y desarrollo

| Parte | Implementación |
| --- | --- |
| CLI | Función de `git-profile.ps1`, cargada desde `$PROFILE` |
| Instalación | `install.ps1` configura las cuentas y registra la función |
| Cuentas | Archivo de datos local `profiles.psd1` |
| Configuración | Git instalado, códigos de salida comprobados y sustitución atómica |
| Pruebas | Repositorios temporales reales, sin red ni credenciales guardadas |
| CI | GitHub Actions en Windows PowerShell 5.1 y PowerShell 7 |

Las pruebas requieren Git 2.32 o posterior para aislar la configuración de Git del usuario. No hace falta instalar dependencias:

```powershell
powershell -NoProfile -File .\tests\git-profile.Tests.ps1
# Si tienes PowerShell 7:
pwsh -NoProfile -File .\tests\git-profile.Tests.ps1
```

Las pruebas cubren ambos perfiles, repetición, propietario incorrecto, URLs independientes de envío, bloqueos, escrituras fallidas y otras identidades que sobrescriben el perfil.

## Documentación y próximos pasos

- [Alcance y verificación de la alfa.3](../releases/v0.1.0-alpha.3.md) · [Changelog](../../CHANGELOG.md).
- Próximos pasos para probar el flujo en más equipos Windows. SSH y otros proveedores requieren un diseño de autenticación propio.

Si mueves o renombras la copia, ejecuta `install.ps1` desde su nueva ubicación. Respalda `profiles.psd1` antes de eliminar la copia, ya que Git excluye ese archivo.

---

[Made by Karatekah](https://github.com/karatekah)
