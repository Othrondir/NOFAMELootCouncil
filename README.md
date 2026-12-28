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

| Cuándo | Qué hacer |
| --- | --- |
| **Primera vez** | Instala [Python 3.8 o posterior](https://www.python.org/downloads/) y crea un cliente en [Warcraft Logs](https://www.warcraftlogs.com/api/clients/). En `tools\wcl_sync`, copia `.env.example` a `.env` y rellena `WCL_CLIENT_ID` y `WCL_CLIENT_SECRET`. |
| **Antes de la raid** | Abre `tools\wcl_sync\sync.bat`. Cuando termine, en WoW escribe `/rc guild`, pulsa **Import**, pega con **Ctrl+V** y pulsa **Accept**. Si falla el portapapeles, copia el texto de `tools\wcl_sync\guild_data.txt`. |

## 3. Reparte el botín

El raid leader elige a los votantes con **`/rc council`** y pulsa **Start** en la sesión de botín. Los raiders responden **Interested** o **Pass**. Para dar el objeto al recomendado, el responsable pulsa **Award**.

Basado en [RCLootCouncil de Potdisc](https://github.com/evil-morfar/RCLootCouncil2).

---

<p align="center"><strong>Nos vemos en la raid.</strong></p>

<p align="center">
  <img src="docs/images/elpo-jon-feliz-navidad.gif" alt="Elpo Jon pregunta dónde está el signup" width="480">
</p>
