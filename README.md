# ZoneDungeons

## Current version / Versión actual: 1.0.0-beta24

### English

Compatible with ZoneLevelUp 2.0.0. Forge 47.4.10+ is required. Update client and server together.

- Dungeon chests keep their loot profile and add personal ecosystem loot: 1 item, or 2 in dungeons of level 80+.
- MasmorrasZ chests hold useful materials and rewards based on dungeon level.
- Loot caps protect the server economy.

### Español

Compatible con ZoneLevelUp 2.0.0. Requiere Forge 47.4.10 o posterior. Actualiza cliente y servidor a la vez.

- Los cofres conservan su perfil de botín y añaden botín personal: 1 objeto, o 2 en mazmorras de nivel 80 o más.
- Los cofres de MasmorrasZ dan materiales útiles y premios según el nivel de la mazmorra.
- Los topes de botín protegen la economía del servidor.

[Files on CurseForge / Archivos en CurseForge](https://www.curseforge.com/projects/1762213/files)

## Previous documentation / Documentación anterior

The versions named below are historical. / Las versiones citadas abajo son históricas.

## 1.0.0-beta15 · Entradas y edición / Entrances and editing

### Español

Las entradas pueden quedar lejos de la primera sala. Los corredores permiten llegar al siguiente encuentro y las salas futuras siguen cerradas hasta que corresponda. Puedes editar una expedición publicada mediante sus comandos de administración. Los cambios se guardan en un borrador hasta validar y publicar; se respalda el original. El editor se bloquea durante una partida activa y permite descartar cambios pendientes.

Instala beta15 en cliente y servidor, con ZoneLevelUp beta29-r70 o posterior de la rama beta29 en ambos lados. Minecraft Forge 1.20.1 y Java 17.

### English

Entrances can sit farther from the first room. Corridors allow travel to the next encounter while later rooms remain closed. Edit a published expedition with its admin commands. Changes stay in a draft until validated and published, with a backup of the previous definition. Active sessions lock editing. Pending changes can be discarded.

Install beta15 on client and server, with matching ZoneLevelUp beta29 builds at r70 or later. Minecraft Forge 1.20.1 and Java 17.

### Archivos / Files

- [Servidor / Server](https://www.curseforge.com/minecraft/mc-mods/zonedungeons/files/9730365)
- [Cliente / Client](https://www.curseforge.com/minecraft/mc-mods/zonedungeons/files/9730375)
- [Notas de la versión / Release notes](RELEASE-2026-11-21-beta15.md)

## Historial / Previous releases

## 1.0.0-beta14 · Forge 1.20.1 · Java 17

### Español

La dificultad de expediciones y arenas se fija al entrar según el equipo. Las sesiones activas conservan su dificultad. La versión conserva MasmorrasZ y las configuraciones existentes.

Instala beta14 en ambos lados. Requiere Forge 47.4.10–47.x y ZoneLevelUp beta29-r70 o posterior de la rama beta29 en ambos lados. Empareja el cliente y servidor de LevelUp.

### English

Expedition and arena difficulty now use the party state at entry. Active sessions keep their chosen difficulty. The release keeps MasmorrasZ and the existing configurations.

Install beta14 on both sides. Requires Forge 47.4.10–47.x and ZoneLevelUp beta29-r70 or later in the beta29 line on both sides. Use the matching LevelUp client and server.

## Archivos de esta versión / Files for this version

- [Servidor / Server](https://www.curseforge.com/minecraft/mc-mods/zonedungeons/files/9671090)
- [Cliente / Client](https://www.curseforge.com/minecraft/mc-mods/zonedungeons/files/9671104)

[Notas de versión / Release notes](RELEASE-2026-11-17.md)

<details>
<summary>Documentación de versiones anteriores / Earlier release documentation</summary>

Shared RPG dungeons in a dedicated expedition dimension. MasmorrasZ adds seven medieval structures, timed sessions, guardian fights, shared chests and a weekly leaderboard.

Mazmorras RPG compartidas en dimensión de expediciones. MasmorrasZ añade siete estructuras medievales, sesiones con tiempo, guardianes, cofres compartidos y clasificación semanal.

## Historical notes · Current release / Entrega actual — 2026-11-08

| Side / Lado | Version / Versión |
|---|---|
| Server / Servidor | 1.0.0-beta10 |
| Client / Cliente | 1.0.0-beta10 |

**Compatibility / Compatibilidad:** Compatible with LevelUp r57/r58 protocol 60 / Compatible con LevelUp r57/r58 protocolo 60.

[Downloads / Descargas](https://www.curseforge.com/projects/1762213/files) · [Release / Novedades](RELEASE-2026-11-08.md) · [Configuration / Configuración](CONFIGURATION.md)

## English

Minecraft 1.20.1, Forge 47.4.10–47.x, Java 17. ZoneLevelUp beta29-r57 or newer below beta30 is required on both sides; this release set uses r58. Core 2.1.4–2.x is needed by LevelUp server, not directly by the Dungeons client. Crates currency and Corail Tombstone are optional integrations; no Trek installation is required.

Beta10 adds seven shared MasmorrasZ for levels 20/40/60/80/100/120/150, entered without ZParty. A five-minute queue starts with five players or its enrolled group when time expires. Guardians open all shared chests on victory; defaults grant each member 100 virtual coins and 500 exact LevelUp XP. Death retains the same session with native respawn and five-second ordinary-damage protection; `/zsalir` is voluntary exit. Weekly wins close Monday 00:00UTC with a default 500-coin first-place prize. Install the beta10 pair and LevelUp r58 pair on Forge 47.4.10+. Core is required through LevelUp server only; preserve dungeon/player data and review broad default loot before use.

Use LevelUp → MUNDO → MasmorrasZ or `/masmorrasz lista`, then `/masmorrasz entrar nivel_20` when eligible. Leave with `/zsalir`. Operators configure each tier and reload only when no session/preparation is active.

## Español

Minecraft 1.20.1, Forge 47.4.10–47.x, Java 17. ZoneLevelUp beta29-r57 o posterior menor que beta30 en ambos lados; esta tanda usa r58. Core 2.1.4–2.x lo exige LevelUp servidor, no directamente Dungeons cliente. Crates y Corail Tombstone son integraciones opcionales; no requiere instalar Trek.

Beta10 añade siete MasmorrasZ compartidas para niveles 20/40/60/80/100/120/150, sin ZParty. Espera cinco minutos o empieza con cinco inscritos. Vencer al guardián abre todos los cofres compartidos; premio inicial 100 monedas virtuales y 500 XP exactos por miembro. Morir conserva sesión, reaparición nativa y cinco segundos de protección ordinaria; salida voluntaria `/zsalir`. Top semanal cierra lunes 00:00UTC y premia inicialmente al primero con 500 monedas. Instala pareja beta10 y LevelUp r58 en Forge 47.4.10+. Core solo mediante LevelUp servidor; conserva datos y revisa el amplio botín predeterminado.

Usa LevelUp → MUNDO → MasmorrasZ o `/masmorrasz lista`, y `/masmorrasz entrar nivel_20` si cumples requisitos. Sale con `/zsalir`. Operadores ajustan niveles y recargan sin partidas/preparaciones activas.

## Updating / Actualizar

Stop the affected instance, back up world/configuration and replace only the previous same-mod/same-side JAR. Keep one JAR per mod per instance and preserve player data. / Detén la instancia correspondiente, respalda mundo/configuración y sustituye solo el JAR del mismo mod y lado. Conserva un JAR por mod e instancia y los datos de jugador.

## Validation scope / Alcance de verificación

The delivery records 877 isolated Forge checks, including 14 structural/fluid checks. A separate real Corail Tombstone 9.1.4 lab records 42 checks using simulated players, not network players or automatic grave creation on death. Full production-modpack gameplay/performance remains unverified.

La entrega registra 877 comprobaciones Forge aisladas, incluidas 14 de estructura/fluidos. Corail Tombstone 9.1.4 real obtuvo 42 pruebas con jugadores simulados, no conectados ni creación automática de tumba al morir. Falta gameplay/rendimiento del modpack de producción.

## Rights / Derechos

Original ZONE code/assets © Elgochogms; existing third-party licenses and notices remain applicable. Public documentation repository. / Código y recursos originales ZONE © Elgochogms; se conservan licencias y avisos de terceros. Repositorio de documentación pública.


## Previous documentation / Documentación anterior

[Beta9 release guide / Guía beta9](RELEASE-2026-11-03-r2.md) · [Historical beta9 server / Servidor beta9 histórico](https://www.curseforge.com/minecraft/mc-mods/zonedungeons/files/9427364) · [Historical beta9 client / Cliente beta9 histórico](https://www.curseforge.com/minecraft/mc-mods/zonedungeons/files/9427356). Use the current pair above for beta10. / Para beta10 usa la pareja actual indicada arriba.

</details>
