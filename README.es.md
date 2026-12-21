<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="rv-checkpoint-plus" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/rv-checkpoint-plus/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/rv-checkpoint-plus?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-RV%20There%20Yet%3F-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/rvthereyet/mods/79"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · **Español** · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

La queja más común en las reseñas negativas de Steam: solo puedes guardar en puntos de control fijos. Un mal salto, un
fallo o un oso, y todo el grupo vuelve atrás; además, recargar tira a la basura las reparaciones hechas desde entonces.

RV Checkpoint+ añade:

| Tecla | Qué hace |
|---|---|
| **F5** | **Guardado rápido.** Guarda la autocaravana al momento: daños, reparaciones, objetos encima, inventario y dónde está. |
| **F9** | **Carga rápida.** Te devuelve a tu último guardado rápido, no al punto de control. |
| **Mayús+F9** | **Copias de seguridad.** El mod guarda las 3 últimas copias de la partida del juego (una en cada guardado rápido y punto de control). Mayús+F9 las lista (pulsa otra vez para las más antiguas) y F9 restaura la elegida. Una partida rota ya no arruina la expedición. |
| **F8** | **Menú de puntos de control.** Vuelve a cualquier punto anterior, por ejemplo para buscar un objeto olvidado. F8 otra vez retrocede más, F9 va, o espera para cancelar. La autocaravana conserva sus reparaciones actuales. |
| **F7** | **Rescatar autocaravana.** ¿Volcada, atascada o caída a través del mundo? La primera pulsación la libera. Una segunda en pocos segundos la pone sobre sus ruedas en el último lugar seguro. |
| **F6** | **Desatascar.** Te pone junto a la puerta de la autocaravana. **Mayús+F6** lleva a todos los jugadores a la autocaravana. |
| (auto) | **Las reparaciones se guardan** unos segundos después de reparar la autocaravana, así que recargar ya no las deshace. |
| (auto) | **Hasta 8 jugadores.** El anfitrión puede dejar entrar hasta 8 jugadores en vez de los 4 del juego (`max_players` en `config.lua`). |
| (auto) | **En tu idioma.** Los mensajes siguen el idioma del juego (español, inglés, ruso, alemán, polaco, portugués de Brasil, chino simplificado); `language` en `config.lua` elige otro. |

Más detalles:
- **El fin de partida conserva tu guardado rápido.** Si la autocaravana se destruye, el juego se reinicia y el mod devuelve
  la autocaravana y a los jugadores a tu guardado rápido, no al punto de control.
- **Salir a mitad de ruta.** Pulsa F5, sal y luego usa *Cargar partida*: sigues desde el guardado rápido.
- **Los guardados rápidos antiguos caducan.** Un nuevo punto de control sustituye al anterior. Una partida nueva con un nombre antiguo ignora el archivo viejo.
- **Sin guardados rotos.** El mod no guarda mientras la autocaravana está en el aire o de lado.
- **Carga segura.** La autocaravana se coloca recta sobre sus ruedas, los jugadores vuelven alrededor de ella (en el suelo,
  nunca en el aire) y nadie recibe daño mientras carga un guardado rápido.

## Instalación
El mod funciona con **UE4SS**. Sin él no pasa nada, y Vortex no instala UE4SS por ti.

**Lo más fácil:** descarga `RVCheckpointPlus-<versión>-with-UE4SS.zip` y descomprímelo en la carpeta del juego
(`...\steamapps\common\RV There Yet?`, la que tiene `Ride.exe`). Ya trae UE4SS y el mod en su sitio. Inicia el juego;
al pulsar F5 aparece un mensaje.

**A mano / ya tienes UE4SS:**
1. Copia `dwmapi.dll` y la carpeta `ue4ss` de una
   [versión experimental reciente de RE-UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental-latest) junto a
   `RV There Yet?\Ride\Binaries\Win64\Ride-Win64-Shipping.exe`. Las versiones antiguas de UE4SS pueden no arrancar con el juego v1.4.
2. Copia la carpeta `RVCheckpointPlus` en `...\Win64\ue4ss\Mods\`. Ya incluye `enabled.txt`.
3. Inicia el juego.

Los ajustes están en `RVCheckpointPlus\Scripts\config.lua`: teclas, guardado automático tras reparar, guardado automático
por tiempo, copias de seguridad, límite de jugadores (`max_players`) y duración de los mensajes en pantalla.

## Multijugador
- Solo el **anfitrión** necesita el mod. En este juego las partidas y los puntos de control son del anfitrión. Los jugadores sin el mod pueden unirse.
- La autocaravana se mueve con el teletransporte de red del propio juego, así que todas las copias se mueven igual.
- Los jugadores se mueven con el `TeleportPlayerTo` del propio juego.
- Probado en cooperativo como anfitrión + un amigo (dos copias del juego). El amigo también puede tener el mod: su F6
  funciona y las teclas del anfitrión solo le avisan.

### Más de 4 jugadores (1.3.0)
- El mod del anfitrión sube el límite de jugadores del juego de 4 a **8** (`max_players = 8` en `config.lua`, cualquier
  valor de 4 a 8; 4 = el límite propio del juego). Solo el anfitrión necesita el mod; los amigos se unen como siempre.
- **Unirse por IP:** probado con 2, 4, 5, 6, 7 y 8 jugadores (un PC, 8 copias del juego): todos entran, reciben un
  personaje y ven a los demás; un 9.º jugador recibe "server full".
- **Sesiones de Steam:** el lobby de Steam crece de verdad a 8 plazas (comprobado en el propio lobby). Unirse a una
  sesión de Steam con 5 o más cuentas de Steam distintas aún no se ha podido probar en un solo PC.
- **Sesiones de Epic (EOS):** el juego envía el mismo tamaño nuevo a la sesión, pero no se ha probado.
- La autocaravana tiene 7 asientos (conductor + 6). Tras una recarga, el juego sienta a la gente en los 6 asientos de
  pasajero; con 7 u 8 jugadores, el resto va de pie. Quien va de pie dentro viaja con la autocaravana cuando se mueve,
  como en el juego normal (comprobado a baja velocidad).
- Guardado rápido / carga rápida, F8 (punto de control anterior) y F6 / Mayús+F6 funcionan con hasta 8 jugadores: cada
  uno vuelve a su sitio y nunca se coloca a dos jugadores en el mismo lugar.

## Desinstalar
Borra `ue4ss\Mods\RVCheckpointPlus`. Los guardados rápidos están en su carpeta `saves`. Tus partidas normales nunca se
cambian, salvo por la función de guardado del propio juego.

## Compatibilidad
- Probado con la versión del juego **v1.5.0.23622** (UE 5.6) y UE4SS v3.0.1-1218, Mabutts Valley.
- Otros mods que cambian el límite de jugadores: RV Checkpoint+ solo sube el límite, nunca lo baja.
- No sustituye archivos del juego ni usa mods pak. Si deja de funcionar tras una actualización, actualiza primero UE4SS.
- El juego se cierra nada más arrancar después de añadir otro mod: puede que el mismo cargador DLL esté en
  `Ride\Binaries\Win64` con dos nombres (por ejemplo `version.dll` y `winmm.dll`). Deja el que pide el otro mod y
  cambia el segundo a `.off`. `dwmapi.dll` es UE4SS, que RV Checkpoint+ necesita: ese se queda.

## Cambios
Consulta la [página en inglés](README.md#changes).

## Créditos
- Mod creado por Claude (IA de Anthropic) para [ImmortalSouull](https://www.nexusmods.com/profile/ImmortalSouull), que lo probó en el juego y lo publica.
- UE4SS del equipo UE4SS-RE.
- RV There Yet? de Nuggets Entertainment.

## Licencia
© 2026 ImmortalSouull. Todos los derechos reservados — este mod **no es de código abierto**. Solo se publica aquí en GitHub y en [Nexus Mods](https://www.nexusmods.com/rvthereyet/mods/79). Puedes jugarlo, mostrarlo en vídeos y directos (indica el mod, su autor ImmortalSouull y la página de donde lo descargaste, con enlace) y añadirlo a Nexus Collections. Volver a subirlo, versiones modificadas, traducciones y reutilizar el código requieren mi permiso — Discord: **immortal_souul**. Condiciones completas: [LICENSE](LICENSE); partes de terceros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
