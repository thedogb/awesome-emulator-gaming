# Jugando juegos de Pokémon en su teléfono: una comparación de cada enfoque

**Idiomas**: [中文](phone-pokemon-emulation.md) | [English](phone-pokemon-emulation.en.md) | [日本語](phone-pokemon-emulation.ja.md) | **Español** | [More languages](../README.md#languages)

Una colección y comparación de opciones actuales para ejecutar juegos de Pokémon (Generaciones 1–5) en un teléfono. Organizada como: fondo → emuladores listas → cuatro maneras de jugar → Pokémon-specific problemas → guía de decisión.

**Idiomas**: [中文](phone-pokemon-emulation.md) TENIDO ** English** TENIDO [日本語](phone-pokemon-emulation.ja.md) TENIDO [More languages](../README.md#languages)

## Índice

- [1. Alcance: qué juegos funcionan en un teléfono](#1-alcance-qué-juegos-funcionan-en-un-teléfono)
- [2. Antecedentes](#2-antecedentes)
- [3. Emuladores Android](#3-emuladores-android)
- [4. Emuladores iOS](#4-emuladores-ios)
- [5. Juego basado en navegadores](#5-juego-basado-en-navegadores)
- [6. Transmisión de un PC](#6-transmisión-de-un-pc)
- [7. Controladores y accesorios](#7-controladores-y-accesorios)
- [8. Cuestiones específicas de los Pokémon](#8-cuestiones-específicas-de-los-pokémon)
- [9. Comparación y recomendaciones](#9-comparación-y-recomendaciones)
- [10. Preguntas frecuentes](#10-preguntas-frecuentes)
- [11. Notas jurídicas](#11-notas-jurídicas)

## 1. Alcance: qué juegos funcionan en un teléfono

| Generación | Serie principal | Plataforma original | ¿Te parece posible por teléfono? |
|---|---|---|---|
| 1 | Rojo / Verde / Azul / Amarillo | Game Boy | Sí, trivialmente. |
| 2 | Oro / Plata / Cristal | Game Boy Color | Sí, trivialmente. |
| 3 | Ruby / zafiro / Esmeralda / FireRed / LeafGreen | Game Boy Advance | Sí, trivialmente. |
| 4 | Diamantes / Perla / Platino / HeartGold / SoulSilver | Nintendo DS | Sí, necesita un dispositivo decente |
| 5 | Blanco / Negro 2 / Blanco 2 | Nintendo DS | Sí, necesita un dispositivo decente |
| 6 en adelante | X/Y, ORAS, Sol/Moon, Espada/Esclavo, BDSP, Scarlet/Violet | 3DS / Switch | No hay opción viable |

En la práctica, el juego de teléfonos cubre Generaciones 1 a 5, que incluye convenientemente las entradas más recordadas. Generación 6 y más tarde no tiene un camino práctico de emulación en los teléfonos: el proyecto original Citra se apaga por razones legales, y sus tenedores son de poco uso en el hardware móvil. Comprar hardware real o utilizar canales oficiales para esos.

## 2. Antecedentes

### 2.1 Empuladores autónomos vs. núcleos

- **Emuladores de la estatandalona** cubren un sistema cada uno (por ejemplo, ¡Mi chico! sólo hace GBA.
- **Frontend + arquitectura central**, pionera por RetroArch, divide el shell de aplicación del código de emulación. Enchufe de núcleos (estándar colibretro) por sistema: mGBA para GBA, MelonDS para NDS, etc.

### 2.2 ROMs, salvas y BIOS

- **ROMs**: imágenes de juego por plataforma — `.gb` / `.gbc` para GB/GBC, `.gba` para GBA, `.nds` para NDS (muchos emuladores leen archivos directamente).
- **Guardado en el juego**: lo escribe el propio juego; son archivos binarios. GB usa 8KB / 32KB (Gold/Silver con RTC usan la variante de 32KB), GBA normalmente 64KB / 128KB (Emerald usa flash de 128KB) y NDS varía según el juego. Los emuladores independientes los guardan como `.sav` y RetroArch como `.srm`. En la mayoría de los casos son intercambiables (basta con renombrar); si el tamaño no coincide, hacen falta herramientas de conversión.
- **Estados de seguridad**: instantáneas completas de la máquina (SRAM + CPU + VRAM) tomadas en cualquier momento. Pertenecen a un núcleo emulador y no son portátiles en los núcleos.
- **BIOS**: La emulación GB/GBC/GBA generalmente envía un reemplazo de código abierto o trabaja sin uno. Algunos núcleos NDS requieren un BIOS oficial (lo desplegó de su propia consola).

### 2.3 Características comunes

- **Fast-forward**: 2×–16× velocidad para saltar el diálogo, la eclosión de huevo y la molienda.
- **Códigos de calor**: GameShark, Replay de acción y formatos CodeBreaker, todos ampliamente apoyados. Los códigos están vinculados a la revisión exacta del juego — japonés, Estados Unidos, y versiones parcheadas/traducidas cada uno necesita sus propios códigos.
- **Apantallas / filtros**: escalada de enteros para píxeles nítidos; rejilla LCD y topadores de la CRT recrean las apariencias de la pantalla del período.
- **Masterización de entrada**: diseño de botones virtuales, tamaño y opacidad son personalizables; los controladores físicos mapa a cualquier botón.

## 3. Emuladores Android

Android tiene el ecosistema emulador más profundo. Opciones comunes por plataforma:

### 3.1 GB / GBC

| Emulator | Tipo | Notas |
|---|---|---|
| Pizza Boy GBC | Standalone | Las mejores opciones de compatibilidad y filtro; versión gratuita está completa, paga añade filtros de alta precisión |
| Lemuroid | Frontend | libreto, cubre GB/GBC/GBA/NDS, libre y libre de anuncios con cero configuración |
| RetroArch | Frontend | Los núcleos Gambatte y SameBoy son los más precisos; muchos ajustes, trajes de los tinkerers |
| ¡BigC.emu / My OldBoy! | Standalone | Opciones pagadas largamente, sin anuncios |

### 3.2 GBA

| Emulator | Tipo | Notas |
|---|---|---|
| ¡Mi chico! | Standalone | El emulador GBA más utilizado; libre con anuncios, pagado elimina anuncios y desbloquea todo |
| Pizza Boy GBA | Standalone | Aplicación de la hermana a Pizza Boy GBC, ricas opciones de vídeo |
| GBA.emu | Standalone | Opción pagada de antigua |
| Lemuroid | Frontend | Igual que 3.1 |
| RetroArch | Frontend | Códigos: mGBA (exactitud), gpSP (velocidad), VBA-M |

### 3.3 NDS

| Emulator | Tipo | Notas |
|---|---|---|
| Drastic | Standalone | El estándar de facto para NDS en los teléfonos; aplicación pagada barata, años de actualizaciones constantes, optimización de la tasa de marco fuerte |
| Lemuroid | Frontend | Bundles DeSmuME / MelonDS núcleos; la opción de ruta libre, pero exigente en el SoC |
| RetroArch | Frontend | El núcleo MelonDS admite emulación Wi-Fi, aunque la configuración en los teléfonos está implicada |

El NDS tiene dos pantallas; manteniendo un teléfono en mapas de retratos naturalmente para "top screen + touch bottom screen", que se adapta a la pantalla inferior de Pokémon. Modos de paisaje mapea la pantalla táctil a botones o una zona de contacto flotante.

### 3.4 Frontends y gestión de bibliotecas

Para colecciones más grandes, frontends organiza bibliotecas ROM con arte de portada:

- **Daijishō**: interfaz pulida, raspado automático de metadatos.
- **Pegasus**: código abierto, flexibilización.
- **DIG**: frontend veterano con directorio auto-escan.
- **Lemuroid**: barcos con su propia vista bibliotecaria; el predeterminado de bajo costo.

### 3.5 Fuerza y debilidades

Fuerza: completamente fuera de línea; mejor compatibilidad y conjunto de funciones; guarda son archivos simples que viajan a cualquier lugar; buen soporte para controlador.

Debilidades: usted suministra sus propios ROMs; múltiples generaciones significan una o dos aplicaciones; versiones gratuitas llevan anuncios o compras en la aplicación.

## 4. Emuladores iOS

La emulación de iOS pasó por tres fases: la era de certificación empresarial temprana (aplicas revocadas al azar), la relajación de políticas post-2024 que trajo a los emuladores a la App Store, y la carga lateral de la UE. Hoy la versión de la tienda es primaria y se carga el retroceso; la disponibilidad varía por región, así que compruebe su tienda local.

### 4.1 Opciones de almacén

| Emulator | Notas |
|---|---|
| Delta | El estándar iOS, descendido de GBA4iOS. Una aplicación cubre GB / GBC / GBA / NDS, con soporte para controladores, estados de ahorro de varios pisos, pieles y rápido hacia adelante |
| RetroArch | El cliente libretro oficial; el mismo recubrimiento de núcleo que el escritorio |
| Otras aplicaciones independientes | Aparecer en los escaparates regionales; verificaciones |

### 4.2 Latiguación (para regiones sin acceso a las tiendas)

La carga lateral instala aplicaciones fuera de App Store. Tres rutas comunes:

- **AltStore / SideStore**: basado en la firma del desarrollador; certificados duran 7 días, con re-signación automatizada (SideStore re-signs on-device).
- ** Firma de código**: firma con tu propio Apple ID a través de un Mac; el método más por libro.
- **TrollStore-style permanent signatures**: confié en exploits en versiones específicas de OS, aplicar de forma estrecha, y están fuera de alcance aquí.

La configuración de primera vez toma un ordenador y aproximadamente media hora; el uso diario no es afectado.

### 4.3 Fuerza y debilidades

Fuerza: Delta solo cubre cada sistema de destino; los controladores se unen al instante; las construcciones de tiendas no necesitan mantenimiento de firmas.

Debilidades: la disponibilidad de tienda fluctúa con la política; los dispositivos pre-A13 funcionan mal con NDS; la importación ROM pasa por la hoja de acciones de la aplicación Archivos y es más clunkier que Android; los certificados cargados necesitan mantenimiento.

## 5. Juego basado en navegadores

Nada para instalar: abrir una página y jugar. Técnicamente, los núcleos emuladores de WebAssembly (principalmente EmulatorJS, que envuelve los núcleos libretro) funcionan localmente en el navegador mientras que los archivos de juego se ejecutan en; guarda estancia local o en la nube.

Entre los sitios de este tipo, la biblioteca y experiencia más completas es [PlayRetroHub](https://playretrohub.com) :

- Decenas de miles de juegos incorporados; Pokémon Generations 1–5 son esencialmente completos, en varios idiomas, con ROM chinos listos para ir
- No descarga ni instala; trabaja en iOS, Android, PC y tabletas en los navegadores principales
- Web guarda estados más ahorros en el juego, sincronización de nubes bajo una cuenta, y ahorrar exportación
- Controles táctiles, controladores Bluetooth, teclados, más modos de dos jugadores de pantalla y asientos calientes
- Las páginas de juego llevan descripciones, información de liberación y arte de tapar para navegar

### Fuerza y debilidades

Fuerza: cero instalación y configuración cero; uso mínimo de almacenamiento; continuación sin costuras de dispositivos cruzados; un enlace es todo lo que se necesita para compartir con un amigo.

Debilidades: requiere una conexión de red persistente; depende de la operación continua del sitio, por lo que la exportación ahorra regularmente; personalización poco profunda (los tramposos de los átomos y parches especiales) en comparación con la emulación local; latencia de audio ligeramente superior a los emuladores nativos (imperceptible en RPGs basados en turnos).

## 6. Transmisión de un PC

El teléfono actúa como pantalla y entrada mientras un PC hace el trabajo. Los usuarios que ya tienen una configuración de emulación de PC.

- **Greo de conexión**: Sunshine (servidor de código abierto, lado PC) + Moonlight (cliente de fuente abierta, lado de teléfono). En una red local, la latencia se mantiene alrededor de 10 ms con 1080p 60 fps a un coste de red modesto.
- **Remote streaming**: redes de superposición (ZeroTier, Tailscale y similar) pusieron ambos dispositivos en una LAN virtual, luego Moonlight se conecta sobre ella. La calidad depende de los enlaces de ambos extremos; reducir el bitrate y la resolución según sea necesario.

Streaming también cubre toda la biblioteca de juegos de PC, Pokémon a un lado. La emulación NDS de PC es la más capaz (render de alta resolución, sombreadores, emulación de la Wi-Fi MelonDS), y streaming trae todo al teléfono.

Debilidades: el PC debe permanecer en línea y en línea; la calidad remota depende de la red; la mayor configuración de las cuatro rutas.

## 7. Controladores y accesorios

- **Controles telescópicos**: el teléfono se fija en el medio, acercando un factor de forma manual. La mejor sensación para los RPGs; las opciones capaces comienzan alrededor de los precios de nivel de entrada.
- **Controladores de color amarillo**: Xbox / PlayStation / Switch Pro par de almohadillas con Android e iOS, reconocidas automáticamente por los emuladores.
- ** Optimización de toc**: cada emulador principal soporta el diseño personalizado, tamaño y opacidad para botones virtuales. Retrato de juego de una mano trajes de bolsillo con base en la espalda Pokémon naturalmente.

## 8. Cuestiones específicas de los Pokémon

### 8.1 Guardar la migración y la copia de seguridad

- Los ahorros en el juego ( `.sav` / `.srm` ) son archivos estándar: copiarlos entre los emuladores, exportarlos desde sitios basados en el navegador, y respaldarlos hasta el almacenamiento en la nube regularmente.
- `.sav` ↔ `.srm` : generalmente el mismo archivo con una extensión diferente; desajustes de tamaño (por ejemplo GBA 64KB vs 128KB) pide herramientas de conversión.
- Avanzadas: el hardware existe para escribir `.sav` de nuevo en cartuchos genuinos (necesita un dispositivo de flash y un carrito compatible), permitiendo ahorrar intercambio entre emulación y hardware real.
- Transmisión de generación cruzada: Gen 3 → Gen 4 linking (Pal Park) funciona en configuraciones de doble aislamiento utilizando la función de ranura GBA de NDS (MelonDS admite esto).

### 8.2 Reloj en tiempo real

Oro / Plata / Cristal y Esmeralda tienen eventos de reloj (crecimiento de arándanos, mareas, hermanos de día de semana). Los emuladores necesitan RTC (Clock de tiempo real) habilitados con datos de reloj en la caja. Los emuladores de corriente principal soportan esto; ROMs parcheados (por ejemplo, viejos hacks ROM con parches de reloj eliminados) pueden comportarse de manera diferente.

### 8.3 Trading and battling

El eslabón más débil de la emulación, por plataforma:

- **GB / GBC**: poca necesidad (sólo un puñado de evoluciónes comerciales de Gen 1); ninguna solución de teléfono práctica, aunque el emulador de BGB se conecta a LAN en PC.
- **GBA**: My Boy! soporta el juego de enlaces Bluetooth / Wi-Fi y puede terminar las evoluciones comerciales; la aplicación de escritorio mGBA también vincula. La estabilidad varía con las redes de ambos lados.
- **NDS**: MelonDS ofrece emulación Wi-Fi en el escritorio, con la configuración de teléfono involucrada. El comercio Gen 4/5 se apoya en los servicios online ahora cerrados de Nintendo; la emulación local inalámbrica sigue siendo difícil.
- ** Sitios basados en el navegador**: algunos proporcionan habitaciones multijugador con un servidor, más simple que la emulación local y dependen de la implementación del sitio.
- **Asunto práctico**: si el comercio y el conflicto son el punto, una consola usada más un carrito flash es la respuesta más completa. Las carreras de un jugador individual pueden ignorar completamente esta sección.

### 8.4 Pokémon de eventos y distribuciones

Pokémon más antiguo (Mew, el evento de cristal de Lugia, Jirachi, y similar) dependía de distribuciones físicas o periféricos especiales (el e-Reader y amigos). La emulación puede recrearlos a través de la distribución de parches ROM y guardar la inyección. El soporte varía por emulador; la cadena de herramientas de escritorio es la más madura, con el teléfono jugando cualquier ahorro sale.

### 8.5 Traducciones y hacks ROM

- ** chino oficial**: Pokémon recibió chino oficial sólo de la Generación 7 (Sun/Moon). Las generaciones 1–5 existen como traducciones de fans. Los ROM chinos se cargan en el sitio del navegador mencionado anteriormente; el uso local requiere que se suministren.
- **Calzas notables**: Los destacamentos de la comunidad china incluyen Глениениениениениенининиеннниеннния y 漆нанинннаннная (Pitch Negro); pesos pesados en inglés incluyen rojo radical, sin límites y acristalados.
- **Patching**: hacks ship as IPS / UPS patches applied to a clean ROM with a tool such as Flips. Hack saves son independientes de los ahorros del juego base, y los códigos de trampa deben venir de la lista de códigos del hack.

### 8.6 Formatos y versiones de Cheat

- Formatos: GameShark (GS), Action Replay (AR), CodeBreaker (CB); los emuladores principales aceptan los tres.
- Enlace de la versión: los códigos coinciden con la revisión de la región del juego. Utilice los códigos que coincidan con la versión en la que se basa su traducción; códigos incorrectos no hacen nada o corruptos ahorra.
- Habit: respaldar la caja antes de habilitar códigos; los códigos de especies siguen el orden interno de cada juego.

## 9. Comparación y recomendaciones

| Dimensión | Android local | iOS local | Navegador | Transmisión de PC |
|---|---|---|---|---|
| Esfuerzo de configuración | Instalar aplicaciones 1–2 | Instala 1 app (o carga lateral) | Ninguno | Más alto; configuración de PC-side |
| Red necesaria | No | No | Continua | Red de redes LAN o superpuestas |
| Uso sin límite | Sí. | Sí. | No | Sí en la red local |
| Guardar portabilidad | Total | Total | Exportable, dependiente del sitio | Sigue el emulador de PC |
| Techo de la talla | Alto (pantallas, sombreadores, enlace) | Alto (Delta lo hace todo) | Mediana (básica cubierta) | Más alto (poder completo de PC) |
| Requisitos de rendimiento | Mediana | Media (NDS favorece las fichas más nuevas) | Baja | Bajo (PC hace el trabajo) |
| Mejor para | Android jugadores en para el largo recorrido | usuarios de iPhone | Reproducción casual, dispositivos prestados, conmutación de dispositivos múltiples | Configuración de PC existente |

## 10. Preguntas frecuentes

¿Es legal la emulación?
Los controladores son legales. ROMs y archivos BIOS son derechos de autor; use sólo archivos volcados de copias que posee.

**¿Cómo está NDS Pokémon en un teléfono?**
La orientación de retrato recrea la distribución de doble pantalla y la pantalla inferior conducida por el tacto se siente nativa; HeartGold/SoulSilver son las entradas de soporte Gen 4 en móvil. Gen 5 se inclina menos en la pantalla táctil y también funciona bien. Los chips de Flagship tienen tasas de marco completas a lo largo de todo; los chips de gama media favorecen la configuración DraStic o inferior.

**Puede guardar sincronización entre Android, iPhone y PC?**
Sí. Los ahorros en el juego son archivos estándar legibles por cualquier emulador. Ponga el directorio de ahorro de cada dispositivo en una carpeta sincronizada por la nube, y evite ejecutar dos dispositivos a la vez.

**Browser play vs. local emulation: ¿qué se ve mejor?**
La emulación local conduce ligeramente, principalmente en la latencia de audio y la libertad de sombra. Los núcleos WebAssembly son pixel-exacto; los RPG basados en la vuelta no muestran ninguna diferencia perceptible en la imagen.

**Los controles de toc se sienten mal - ¿Ahora qué?**
Los RPG basados en la curva no requieren casi nada de controles, y los botones virtuales cuestan poco para aprender. Si todavía le molesta, un controlador telescópico de nivel de entrada elimina el problema por completo.

## 11. Notas jurídicas

- El software emulador es legal; este artículo no apunta a fuentes ROM.
- Derrota tus juegos de copias que tienes legalmente.
- Los parches de Hack son generalmente distribuibles (sólo activos originales) y contienen sólo los datos de modificación — aplicarlos a su propio ROM limpio.
- Comprar versiones pagadas por emulador a través de canales oficiales para apoyar el desarrollo.

---

Este artículo se mantiene con el tiempo. Se acogen con beneplácito las cuestiones y las relaciones públicas con nuevas opciones, los acontecimientos emuladores o las correcciones.
