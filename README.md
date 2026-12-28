<p align="center">
  <img src="docs/images/nofame-banner.png" alt="N O F A M E Loot Council" width="920">
</p>

<p align="center"><strong>Addon de botín para la hermandad N O F A M E en WoW Forever</strong></p>

> [!IMPORTANT]
> Descarga **`NOFAME-Loot-Council-Forever.zip`** en **Assets** de la versión más reciente. Dentro vienen el addon y la herramienta de Warcraft Logs. [Ir a Releases](https://github.com/Othrondir/NOFAMELootCouncil/releases)

## 1. Instala el addon

1. Cierra WoW y descomprime el ZIP.
2. Copia **`RCLootCouncil`** a `World of Warcraft\_forever_\Interface\AddOns`. Si ya existe, muévela primero fuera de `AddOns` como copia de seguridad. Deja **`tools`** donde descomprimiste el ZIP.
3. En WoW, activa **N O F A M E Loot Council** en **AddOns**.

> [!TIP]
> Prueba el addon fuera de grupo y de combate. Escribe **`/rc demo`** y pulsa **Start** para ver una votación simulada.

Instala NOFAME en el equipo del raid leader y en el de quienes votan en el council. Los demás raiders pueden seguir usando RCLootCouncil oficial. Si usas un gestor de addons, pon RCLootCouncil en **Ignore** para evitar que sustituya el fork.

## 2. Carga los datos de Warcraft Logs

Solo hace falta hacerlo en el equipo de quien comparte los datos con el council.

### Primera vez · Crea el cliente en Warcraft Logs

1. Instala [Python 3.8 o posterior](https://www.python.org/downloads/). En el instalador de Windows, marca **Add Python to PATH**.
2. Inicia sesión en [Manage Your Clients](https://www.warcraftlogs.com/api/clients/) y pulsa **Create Client**.
3. Rellena el formulario.
   - En **Application name**, escribe `NOFAME Loot Council - Guild log sync`.
   - Deja **Redirect URLs** vacío. Si el formulario pide una URL, escribe `http://localhost`.
   - Deja desmarcada la casilla **Public Client**.
4. Pulsa **Create** y copia el **Client ID** y el **Client Secret** que te muestra Warcraft Logs.

### Crea el archivo `.env` en Windows

1. En la carpeta donde descomprimiste el ZIP, abre **`tools\wcl_sync`**. Ahí verás `sync.bat` y la plantilla `.env.example`.
2. Haz una copia de **`.env.example`** en esa misma carpeta y renómbrala **`.env`**. Activa **Extensiones de nombre de archivo** en el Explorador para comprobar que se llama exactamente `.env`, sin `.txt` al final.
3. Abre `.env` con el **Bloc de notas**. Pega el **Client ID** después del primer `=` y el **Client Secret** después del segundo. Sustituye los valores de ejemplo por los tuyos.

   ```dotenv
   WCL_CLIENT_ID=tu-client-id
   WCL_CLIENT_SECRET=tu-client-secret
   ```

4. Guarda con **Ctrl+S**. El archivo `.env` debe quedar al lado de `sync.bat`.

> [!NOTE]
> Guarda tu `.env` solo en tu equipo. Comparte el ZIP original del release con el council.

### Antes de la raid · Abre `sync.bat` en Windows

1. Abre el **Explorador de archivos** y ve a la carpeta donde descomprimiste el ZIP. Entra en **tools** y luego en **wcl_sync**.
2. Haz **doble clic en `sync.bat`**. Si Windows oculta las extensiones, lo verás como **sync**. Se abrirá una ventana de comandos.
3. Deja la ventana abierta hasta ver **Copied to the clipboard**. Si aparece **Waiting for Warcraft Logs**, espera. El sincronizador continuará solo a la hora que indica. Cuando te pida pulsar una tecla, puedes cerrar la ventana.
4. En WoW, escribe **`/rc guild`**, pulsa **Import**, pega con **Ctrl+V** y pulsa **Accept**. Si la herramienta guardó el archivo pero falló el portapapeles, abre **`guild_data.txt`** en la misma carpeta y copia todo su contenido.

## 3. Reparte el botín

El raid leader elige a los votantes con **`/rc council`** y pulsa **Start** en la sesión de botín. Los raiders responden **Interested** o **Pass**. Para dar el objeto al recomendado, el responsable pulsa **Award**.

Basado en [RCLootCouncil de Potdisc](https://github.com/evil-morfar/RCLootCouncil2).

---

<p align="center"><strong>Nos vemos en la raid.</strong></p>

<p align="center">
  <img src="docs/images/elpo-jon-feliz-navidad.gif" alt="Elpo Jon pregunta dónde está el signup" width="480">
</p>
