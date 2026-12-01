# Danganronpa V3 en español

Parche de traducción para la versión de Windows de *Danganronpa V3: Killing Harmony*. Requiere tener el juego instalado.

La actualización **v0.1.4** incorpora los textos actuales de la historia principal, ajustes de coherencia y la excepción de «Kiyo». Es acumulativa y sirve para actualizar desde v0.1.0–v0.1.3. El actualizador se ha probado con las cuatro versiones y ambas modalidades; la comprobación en partida continúa pendiente. Incluye un JSON con 1.276 entradas únicas de la auditoría global, sin confundirlas con el total histórico de correcciones.


## Instalador automático de Windows (C#)

[Descarga Instalador-V3-ES-CSharp-v0.1.4.exe](https://github.com/zephhhhhhh/danganronpa-v3-es/releases/download/v0.1.4/Instalador-V3-ES-CSharp-v0.1.4.exe). Versión para testers: puede haber textos sin traducir o fallos visuales; comunica los errores por Discord. Ábrelo, selecciona la carpeta que contiene `Dangan3Win.exe` y elige una de las dos modalidades. Descarga los paquetes publicados, verifica sus huellas SHA-256 e instala o actualiza el parche conservando las copias de recuperación. Para una instalación desde cero necesita hasta 1,35 GB de descarga y espacio adicional para las copias originales. La prueba automatizada cubre instalación, actualización, cambio de modalidad y protección de archivos modificados; la prueba en partida sigue pendiente.

SHA-256 del instalador: `823aa4651311a9fed3217a034979388c979858650b24acf7a14c3bd07d7ead26`.

## Instalación y actualización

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
