# Danganronpa V3 en español

Parche de traducción para la versión de Windows de *Danganronpa V3: Killing Harmony*. Requiere tener el juego instalado.

La versión vigente es **[v0.1.5](https://github.com/zephhhhhhh/danganronpa-v3-es/releases/tag/v0.1.5)**. Añade los rótulos e introducciones de las ejecuciones de los capítulos 3–6, incluida Gokuhara, y sus nombres definitivos en la galería. Conserva el audio y las ejecuciones 1 y 2. El instalador automático enlazado abajo ya obtiene esta versión: vuelve a abrir el mismo ejecutable y selecciona la modalidad con gráficos y vídeos traducidos. Su consulta del catálogo v0.1.5 se ha verificado; la comprobación en partida queda pendiente.

La actualización **v0.1.4** incorpora los textos actuales de la historia principal, ajustes de coherencia y la excepción de «Kiyo». Es acumulativa y sirve para actualizar desde v0.1.0–v0.1.3. El actualizador se ha probado con las cuatro versiones y ambas modalidades; la comprobación en partida continúa pendiente. Incluye un JSON con 1.276 entradas únicas de la auditoría global, sin confundirlas con el total histórico de correcciones.


## Instalador automático de Windows (C#)

[Descarga Instalador-V3-ES-Automatico.exe](https://github.com/zephhhhhhh/danganronpa-v3-es/releases/download/v0.1.4/Instalador-V3-ES-Automatico.exe). Ábrelo, selecciona `Dangan3Win.exe` y elige una de las dos modalidades. Consulta el catálogo firmado del proyecto para instalar la versión vigente y verifica los paquetes antes de aplicarlos. Para recibir futuras actualizaciones, vuelve a abrir este mismo ejecutable.

**Versión para testers:** puede haber textos sin traducir o fallos visuales; comunica los errores por Discord. La prueba en partida sigue pendiente.

Si tenías el instalador C# anterior, este cambio de ejecutable es necesario una sola vez: la versión anterior llevaba el catálogo fijo dentro. Los paquetes v0.1.4 publicados se conservan. Se ha comprobado la descarga pública del nuevo ejecutable y la consulta/verificación de su catálogo remoto; también instalación, repetición, recuperación y cambio de modalidad con archivos de prueba.

SHA-256 del instalador automático: `d221a57c914098c72c40f2e68fa6b5eb1a4f85ae763dc7659e91a35c0168f7fb`.

## Instalación manual de la versión anterior (v0.1.4)

Los bloques siguientes conservan la instalación manual de v0.1.4. Para recibir también v0.1.5, utiliza el instalador automático anterior.

### Instalación desde cero

Cierra el juego. Abre PowerShell en la carpeta donde está `Dangan3Win.exe` y ejecuta este bloque.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    if (!(Test-Path -LiteralPath .\Dangan3Win.exe -PathType Leaf)) {
        throw 'Abre PowerShell en la carpeta que contiene Dangan3Win.exe.'
    }
    curl.exe -fL 'https://github.com/zephhhhhhh/danganronpa-v3-es/releases/download/v0.1.0/Parche-V3.zip' -o .\Parche-V3.zip
    if ($LASTEXITCODE -ne 0) { throw 'La descarga no se ha completado.' }
    if ((Get-FileHash -LiteralPath .\Parche-V3.zip).Hash -ne '4ad870c54cc05b3331a363347b9e942e548324189ef21dc20f4e1eec78040f9e') {
        throw 'El ZIP no coincide con la version publicada.'
    }
    curl.exe -fL 'https://github.com/zephhhhhhh/danganronpa-v3-es/releases/download/v0.1.4/Actualizacion-V3-v0.1.4.zip' -o .\Actualizacion-V3-v0.1.4.zip
    if ($LASTEXITCODE -ne 0) { throw 'La descarga no se ha completado.' }
    if ((Get-FileHash -LiteralPath .\Actualizacion-V3-v0.1.4.zip).Hash -ne '9019e8f5edb156745fa068928432f060a83ec8187f7972d0b4be1d76dd16b777') {
        throw 'El ZIP no coincide con la version publicada.'
    }
    Expand-Archive -LiteralPath .\Parche-V3.zip -DestinationPath . -Force
    Expand-Archive -LiteralPath .\Actualizacion-V3-v0.1.4.zip -DestinationPath . -Force
    powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Parche-V3\Instalar-parche.ps1
    if ($LASTEXITCODE -ne 0) { throw 'El instalador se detuvo. Revisa el mensaje anterior.' }
    powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Actualizacion-V3\Actualizar-parche.ps1
    if ($LASTEXITCODE -ne 0) { throw 'La actualizacion se detuvo. Revisa el mensaje anterior.' }
}
```

- **1.** Textos, gráficos y vídeos traducidos.
- **2.** Solo textos y fuentes, con los gráficos y vídeos originales en una instalación limpia.

Selecciona la misma modalidad en el instalador base y en el actualizador.

Abre el juego y selecciona inglés si aparece la opción de idioma. El ZIP base incluye las instrucciones y los créditos.

### Actualizar desde v0.1.0–v0.1.3

Con el juego cerrado, abre PowerShell en la carpeta de `Dangan3Win.exe` y ejecuta este bloque. Sirve para v0.1.0, v0.1.1, v0.1.2 y v0.1.3. Descarga únicamente la actualización acumulativa (18,4 MB). Elige la misma opción que usaste en la instalación original.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    if (!(Test-Path -LiteralPath .\Dangan3Win.exe -PathType Leaf)) {
        throw 'Abre PowerShell en la carpeta que contiene Dangan3Win.exe.'
    }
    curl.exe -fL 'https://github.com/zephhhhhhh/danganronpa-v3-es/releases/download/v0.1.4/Actualizacion-V3-v0.1.4.zip' -o .\Actualizacion-V3-v0.1.4.zip
    if ($LASTEXITCODE -ne 0) { throw 'La descarga no se ha completado.' }
    if ((Get-FileHash -LiteralPath .\Actualizacion-V3-v0.1.4.zip).Hash -ne '9019e8f5edb156745fa068928432f060a83ec8187f7972d0b4be1d76dd16b777') {
        throw 'El ZIP no coincide con la version publicada.'
    }
    Expand-Archive -LiteralPath .\Actualizacion-V3-v0.1.4.zip -DestinationPath . -Force
    powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Actualizacion-V3\Actualizar-parche.ps1
    if ($LASTEXITCODE -ne 0) { throw 'El instalador se detuvo. Revisa el mensaje anterior.' }
}
```
