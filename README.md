# Valle de Lúmina: instalación paso a paso

Necesitas **Minecraft Java 1.21.1 · NeoForge 21.1.262 · Java 21 de 64 bits**. Forge, Fabric y Bedrock no sirven para este pack.

## Consigue el pack

> **Dónde están las descargas:** en nuestro Discord, en el canal **instrucciones y archivos**, encontrarás los enlaces al pack y la información sobre qué carpetas debes descargar o extraer. En GitHub está la guía de instalación, no las carpetas del pack.

1. Si aún no tienes acceso, solicítalo desde la [web de la comunidad](https://jorgeesimoncommunity.club/) con tu nombre exacto de Minecraft.
2. Una vez autorizado, busca el mensaje fijado **Packs actuales de Valle de Lúmina** en el canal **instrucciones y archivos** de Discord. Descarga **un** archivo: **.mrpack** para Modrinth App, o **.zip** para instalación manual. Son dos formatos del mismo pack.
3. Usa únicamente el inicio de sesión de Microsoft para tu cuenta oficial. No escribas la contraseña de Microsoft en Discord, GitHub ni en formularios de instalación.

Este repositorio contiene la guía y las comprobaciones, no los archivos `.jar` del pack. El ZIP de instalación manual se localiza según el paso 2, no en **Code → Download ZIP** de GitHub.

## Opción 1: Modrinth App (la forma más fácil)

1. Descarga e instala [Modrinth App](https://modrinth.com/app).
2. Abre el menú de cuenta y elige **Añadir cuenta / Add account** o **Iniciar sesión / Sign in**. Completa el inicio de sesión de Microsoft con tu cuenta que tiene Minecraft Java.
3. Abre **Biblioteca / Library** y pulsa **+** para crear una instancia. Elige **Importar desde archivo / From file**, selecciona el **.mrpack** sin descomprimir y confirma.
4. Abre la instancia de **Valle de Lúmina**. Comprueba que muestra **1.21.1** y **NeoForge 21.1.262**, y pulsa **Jugar / Play**. Esta opción prepara Minecraft, NeoForge y Java: no instales el cargador por separado.

## Opción 2: Minecraft Launcher de Microsoft (instalación manual, Windows)

1. Instala el [Minecraft Launcher oficial](https://www.minecraft.net/es-es/download). Inicia sesión con la cuenta de Microsoft que tiene Minecraft Java y elige **Minecraft: Java Edition**.
2. En **Instalaciones → Nueva instalación**, selecciona **release 1.21.1** en **Versión**. Pulsa **Crear**, vuelve a la lista y pulsa **Jugar** en esa instalación. Cuando aparezca el menú principal, cierra el juego y el launcher.
3. Instala [Java 21 de 64 bits (Eclipse Temurin)](https://adoptium.net/temurin/releases?version=21). Selecciona **Windows**, **x64** (o **ARM64** para un equipo ARM) y el instalador de **Java 21**. Es necesario para abrir el instalador de NeoForge.
4. Descarga el [instalador oficial exacto de NeoForge 21.1.262](https://maven.neoforged.net/releases/net/neoforged/neoforge/21.1.262/neoforge-21.1.262-installer.jar). Ábrelo, selecciona **Install client** (no **Install server**), deja la carpeta que propone si usaste la instalación habitual de Minecraft y pulsa **OK**. Si Windows no abre el archivo, abre PowerShell en Descargas y ejecuta: `java -jar .\neoforge-21.1.262-installer.jar`. No copies este instalador a `mods`.
5. Abre el launcher y entra en **Java Edition → Instalaciones**. Marca **Modificadas / Modded** si está desmarcado. Edita el perfil de NeoForge o crea otro con el nombre **Valle de Lúmina** y selecciona la versión que diga **NeoForge 21.1.262**. En **Directorio del juego / Game directory**, elige una **carpeta nueva y vacía**, por ejemplo `Minecraft\Valle-de-Lumina` dentro de Documentos. Guarda. No uses la carpeta de una partida anterior.
6. Pulsa **Jugar** una vez con ese perfil para que cree sus carpetas. Cuando cargue el menú, cierra el juego. En el Explorador, abre el directorio del juego del paso 5; el icono de carpeta junto a la instalación también abre esa ubicación.
7. Haz clic derecho en el ZIP del pack y pulsa **Extraer todo**. Copia el **contenido extraído**, no el ZIP, al directorio del juego. `mods`, `config`, `defaultconfigs`, `resourcepacks` y `shaderpacks` deben quedar directamente dentro de **Valle-de-Lumina**. Abre `mods`: dentro van directamente los archivos `.jar`, no otro ZIP ni una segunda carpeta `mods`. Acepta reemplazar las configuraciones que se acaban de generar **solo en esa carpeta nueva**.
8. En el launcher, selecciona el perfil **Valle de Lúmina / NeoForge 21.1.262** y pulsa **Jugar**.

Si ya usas otro launcher compatible y autorizado, crea en él una instancia nueva con **Minecraft Java 1.21.1 + NeoForge 21.1.262 + Java 21** y sigue el paso 7 usando **su** directorio de juego. El ZIP no instala el launcher, no crea cuentas y no concede acceso al servidor.

## Opción 3: TLauncher (si ya lo usas, Windows)

1. Pulsa **TL MODS** abajo a la derecha. En la pantalla **Paquetes de Mods**, pulsa **Crear** en la barra superior. No busques NeoForge en la pestaña **Mods**: se elige al crear el perfil.
2. Pon **Valle-de-Lumina** como nombre y elige **NeoForge** como cargador, **1.21.1** como versión de Minecraft y **21.1.262** como versión de NeoForge. TLauncher puede sugerir otra versión: comprueba el número. Si no ofrece **21.1.262**, no elijas otra al azar; usa la opción 1 o 2 de esta guía.
3. Pulsa **Crear**, vuelve a la pantalla principal y selecciona **Valle-de-Lumina** en el desplegable inferior, junto a **Entrar al juego**. Inícialo una vez, espera al menú principal y cierra Minecraft.
4. Pulsa el icono de carpeta abajo a la derecha. Desde la carpeta del juego, entra en **versions → Valle-de-Lumina**. La ruta habitual en Windows es `%APPDATA%\.minecraft\versions\Valle-de-Lumina`. Si cambiaste el directorio, parte de la ubicación que abre el icono. **No uses la carpeta `mods` general de `.minecraft` para este perfil.**
5. En el canal **instrucciones y archivos** de nuestro Discord, descarga el **ZIP de instalación manual** del mensaje fijado y usa **Extraer todo**. Abre la carpeta extraída hasta ver `mods`, `config`, `defaultconfigs`, `resourcepacks` y `shaderpacks`. Copia esas carpetas directamente dentro de **versions → Valle-de-Lumina**, no el ZIP ni la carpeta exterior que las contiene. Los `.jar` deben quedar en `Valle-de-Lumina\mods\`, sin otro `mods` dentro. Si Windows pide combinar carpetas o reemplazar configuraciones, hazlo solo en el perfil nuevo.
6. Vuelve a abrir el perfil **Valle-de-Lumina**. No instales mods sueltos desde el catálogo ni los actualices: deben ser los mismos archivos del pack del servidor.

[Guía de NeoForge en TLauncher](https://tlauncher.org/en/how-install-neoforge.html) · [Dónde guarda TLauncher sus perfiles](https://tlauncher.org/en/where-to-find-mc-saves-folder.html)

## Entra al servidor

1. En Minecraft, pulsa **Multijugador → Añadir servidor**.
2. Escribe **Valle de Lúmina** y pega la dirección que aparece en tu mensaje de acceso o en la guía de Discord. Guarda y pulsa **Entrar al servidor**.
3. Si no entras, revisa primero la combinación **1.21.1 / NeoForge 21.1.262**, el pack instalado y el nombre exacto de Minecraft que registraste. No pulses **Actualizar todo** para arreglar versiones distintas. Si hay problemas gráficos, prueba primero con shaders desactivados.

## Comprueba el archivo descargado (opcional)

En Windows, abre PowerShell en la carpeta de descarga y ejecuta `Get-FileHash -Algorithm SHA256 .\nombre-del-archivo` con el nombre real del archivo. Para los dos paquetes de la edición **20261110**, las sumas correctas figuran en [SUMAS-SHA256.txt](SUMAS-SHA256.txt). Las versiones posteriores tendrán sumas distintas.

[Guía oficial de NeoForge](https://docs.neoforged.net/user/docs/client/) · [Ayuda de Minecraft Launcher](https://help.minecraft.net/hc/es-es/articles/23907917790093) · [Ayuda de Modrinth](https://support.modrinth.com/en/articles/8802250-modpacks-on-modrinth)
