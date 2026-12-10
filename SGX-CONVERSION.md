# SGX Bolines - SGX.Spark

## Qué hace esta app

"SGX Bolines // Fluid Arcade Core" es un juego de bolines (canicas) con física propia en Three.js: el jugador elige uno de 6 bolines con retratos de la comunidad, apunta con un slingshot (clic sostenido y arrastre sobre su bolín, con cámara orbital libre) y dispara contra bolines enemigos con 1 a 3 HP. Los impactos restan energía, las carambolas encadenan, y un enemigo a 0 HP se inestabiliza 1.5 segundos y explota ("Overkill") arrastrando a los demás.

Sus funciones principales, según su código:

- Dos modos: SOLO (10 tiros contra 10 objetivos) y PVP por turnos (P1/P2 con marcador propio). Arena octagonal de muros con emisión amarilla y rejilla de 4000 unidades.
- Motor físico propio sobre el plano: fricción, rebotes elásticos contra muros y entre bolines, daño por velocidad, temporizador de muerte y conteo de impactos/kills/eficiencia.
- Tres pantallas (menú con selector de bolín, HUD de partida con estado/tiros/turnos y pantalla de fin con estadísticas) más un modal "Manual Táctico" con las reglas.
- Etiquetas flotantes (sprites de canvas) con el HP de cada enemigo y el identificador de cada jugador.

## Conversión SGX (qué se le hizo)

Conversión aplicada el 9 de diciembre de 2026, commit `9032ac66`. Esta app traía del piloto la capa v2 y la SGX Shell: ambas se retiraron por completo y la conversión se hizo desde su código original limpio, dentro de su propio archivo.

- **CSS oficial del MCP incluido:** bloque con el CSS exacto del SGX Design System (tokens `:root` y componentes `.sgx-*`) en el head, antes del CSS propio de la app, con la importación oficial de fuentes (Orbitron, Chakra Petch, Exo 2, Share Tech Mono). Sin bloques `@theme` de Tailwind v4 (esta app no usa Tailwind).
- **Barrido de paleta en su propio CSS (mismos selectores):** el cian `#00FFFF` pasó a `#00DDFF` en 16 sitios (sombra del glitch, titulares, botón de info, modal, tarjeta seleccionada, botón de info del HUD) y sus `rgba(0,255,255,...)` a `rgba(0,221,255,...)` en 10; el rosa de aborto y del glitch `#FF0055` pasó a la alerta oficial `#FFBB00` (4 sitios y sus rgba); el cobre viejo `#B87333` pasó al cobre oficial `#B87000` (clase `.copper`, botón PVP y su fondo); el fondo `#050508` y sus `rgba(5,5,8,...)` pasaron al negro base oficial `#050505`.
- **Fuentes a tokens:** el cuerpo pasó de `'Share Tech Mono', monospace` a `var(--font-mono)`; los botones a `var(--font-hud)` (Chakra Petch, la fuente oficial de botones); el titular glitch ganó `var(--font-display)` (Orbitron) y los `h2` `var(--font-hud)`.
- **Encabezado HUD del MCP integrado** en la pantalla de menú: índice `03` en mono, LED oficial con el color del pilar Spark (#B87000), `SGX.Spark // SGX Bolines` en Chakra Petch, nota `FLUID ARCADE CORE` en mono y línea de escaneo animada con el keyframes oficial. El botón principal "[ INICIAR CAOS ]" quedó envuelto en `sgx-glow`.
- **Identidad:** título `SGX.Spark // SGX Bolines`, favicon oficial `sgx-gear.svg` y theme-color #050505.
- Sistema: SGX Design System v2026.10 (MCP de Spatialgineers). La lógica del juego y su física no se modificaron (ver los únicos cambios de JavaScript, abajo).

## Cambios en JavaScript (solo valores visuales)

| Línea | Antes | Después |
|---|---|---|
| Config `SGX.Copper` / `SGX.Dark` (fog y clear color) | `0xB87333` / `0x050508` | `0xB87000` / `0x050505` |
| Luz principal (SpotLight) | `0xffffff` | `0xFFF9E2` (crema oficial) |
| Rejilla del suelo, segundo color | `0x0a1525` | `0x05080F` (navy oficial) |
| Etiqueta del jugador P2 | `#B87333` | `#B87000` |
| Emisión al morir y destello de daño (x2) | `0xFF0000` | `0xFFBB00` (alerta oficial) |
| Combo en estadísticas SOLO | `#00FFFF` | `#00DDFF` |
| Score P2 en estadísticas | `#B87333` | `#B87000` |
| Color de victoria "SECTOR LIMPIO" | `#00FFFF` | `#00DDFF` |
| Color de derrota "SYSTEM FAILURE" | `#FF0055` | `#FFBB00` |
| Color del título de ganador PVP (P2) | `#B87333` | `#B87000` |

El resto del script quedó byte a byte idéntico al original (física, IA de estados, input slingshot y OrbitControls intactos), verificado con diff del bloque script y `node --check`.

## Qué quedó sin migrar

- Los bolines enemigos conservan su color aleatorio por partida (`Math.random() * 0xffffff`): es el contenido del juego (cada enemigo se distingue por su color), no el chrome.
- Las luces ambiental y hemisférica se quedaron en blanco neutro: iluminan los bolines con texturas fotográficas de la comunidad; teñirlas alteraría los retratos, no la identidad de la app (el mismo criterio que en sgxmorph). La identidad de render entra por la luz principal crema, el fog y clear color al negro base, la rejilla navy y los muros en amarillo oficial.
- Los paneles conservan su sistema propio de cortes de 45 grados y fondos (ya dentro de la paleta tras el barrido); no se les añadió `sgx-panel` encima porque duplicaría reglas sin cambio visible, como en los pilotos.

## Cómo revertir

El estado previo a la conversión está en el commit anterior de este repo; la conversión es un solo commit.
