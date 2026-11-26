# Piano Profesional Plus — v5.1

Un piano virtual profesional y **accesible** para Windows, desarrollado en Python con
PyGame (pygame-ce). Está pensado especialmente para personas ciegas o con discapacidad
visual: cada acción se anuncia por síntesis de voz, todos los menús se pueden recorrer
sin ratón y el teclado, el MIDI y el mando (gamepad) están plenamente integrados.

El mando es un **control exclusivo de efectos y expresión**: nunca graba, reproduce,
importa/exporta, activa el looper o el auto-acorde ni abre menús. Las acciones de
archivo y configuración se hacen siempre desde el teclado.

La ventana es de 1200×700 px y muestra dos octavas (principal y secundaria), el estado
del ritmo, el efecto, el pedal, el looper, la grabación, la barra de *pitch bend*, el
volumen de nota del mando y un panel de diagnóstico. El bucle corre a 120 FPS y el audio
a 44,1 kHz / 16 bit / estéreo con 2048 canales mezcladores.

---

## Índice

1. [Instalación y ejecución](#1-instalación-y-ejecución)
2. [Fuentes de sonido](#2-fuentes-de-sonido)
3. [Teclado del PC](#3-teclado-del-pc)
4. [Ratón](#4-ratón)
5. [MIDI](#5-midi)
6. [Mando / gamepad](#6-mando--gamepad)
7. [Calibración y diagnóstico del mando](#7-calibración-y-diagnóstico-del-mando)
8. [Menús](#8-menús)
9. [Ritmo, batería, arpegiador, looper y auto-acorde](#9-ritmo-batería-arpegiador-looper-y-auto-acorde)
10. [Grabación, importación y exportación](#10-grabación-importación-y-exportación)
11. [Efectos](#11-efectos)
12. [Pitch, volumen, velocity y ADSR](#12-pitch-volumen-velocity-y-adsr)
13. [Accesibilidad y retroalimentación](#13-accesibilidad-y-retroalimentación)
14. [Archivos y rutas de datos](#14-archivos-y-rutas-de-datos)
15. [Dependencias y empaquetado](#15-dependencias-y-empaquetado)
16. [Limitaciones conocidas](#16-limitaciones-conocidas)

---

## 1. Instalación y ejecución

### Ejecutable (recomendado)

El proyecto se distribuye como carpeta con PyInstaller (one-folder):

```
C:\Users\robert\Documents\piano\dist\piano\piano.exe
```

Copia **toda** la carpeta `dist\piano` (no solo el `.exe`) a donde quieras. Debe
contener, junto al ejecutable, la subcarpeta `_internal\` con:

- `_internal\piano_sounds\` — las 84 muestras OGG del piano.
- `SDL3.dll`, `sndfile.dll`, `libfluidsynth-3.dll` — bibliotecas nativas.
- El resto de archivos y carpetas generados por PyInstaller.

Para reconstruirlo desde el código fuente:

```bat
cd C:\Users\robert\Documents\piano
python -m PyInstaller piano.spec --noconfirm
```

### Ejecutar desde Python

```bat
cd C:\Users\robert\Documents\piano
python piano.py
```

Requisitos: Python 3.10+ en Windows y los paquetes `pygame-ce`, `numpy`, `mido`,
`fluidsynth` y `accessible_output2` (ver [sección 15](#15-dependencias-y-empaquetado)).

Al arrancar, la aplicación comprueba automáticamente si hay una versión nueva en
GitHub (`robertramirez-cmd/PianoProfesionalPlus`) y abre la página de *releases* en el navegador.
Desde el menú «Buscar Actualización» se fuerza la comprobación: si hay una versión
nueva, se descarga **solo el `.exe` compilado** del release, se verifica (cabecera,
tamaño y suma SHA-256 cuando GitHub la publica) y se pide confirmación por voz
(`S` = instalar, `N` = cancelar). Al confirmar se guarda una copia `.bak`, se
reemplaza el ejecutable y se relanza automáticamente. Nunca se descargan fuentes:
el actualizador ignora los assets `source.zip` / `source.tar.gz`.

---

## 2. Fuentes de sonido

Puedes tocar con cualquiera de estas fuentes y cambiar entre ellas con las flechas:

| Fuente | Detalle |
|---|---|
| **Piano incluido** | 84 muestras OGG en `piano_sounds\` (junto al script o en `_internal\` dentro del ejecutable). |
| **Samples propios** | Carpetas con `.wav`, `.ogg`, `.mp3` (se recorren recursivamente). El nombre de la carpeta es el nombre del instrumento. Soporta `seq_position` (*round-robin*), capas por velocity (`lovel`/`hivel`) y re-muestreo de la nota más cercana si falta un sample. |
| **SF2 (SoundFont)** | Requiere FluidSynth (DLL incluida). Detección automática de bancos de batería (canal 9, banco 128). Si el preset pedido no existe, busca entre los 128 presets y los bancos 0/128. Se guarda la ruta, el preset, el banco y el canal. |
| **SFZ** | Parser sencillo con `<group>`/`<region>`, `sample=`, `pitch_keycenter`/`key`, `lovel`, `hivel` y `seq_position`. Al cargarlo se selecciona automáticamente como sonido principal y secundario. |
| **8 sintetizadores internos** | Seno, triángulo, cuadrada, seno+armónicos, sierra, pulso 25 %, órgano y EDM. Se generan en memoria de forma perezosa al seleccionarlos. |
| **Batería sintetizada** | Kick, snare, hat, crash, ride, toms y clics de metrónomo generados con numpy. |

Las muestras de batería se reconocen por el nombre de carpeta (`bateria_*`) o por
palabras clave en el nombre del archivo (`kick/bombo`, `snare/caja`, `hat/platillo`,
`crash`, `ride`, `cowbell`, `tom1/2/3`, etc.).

### Cambiar de instrumento

- **Flecha derecha / izquierda**: cambia el sonido de **ambas** octavas a la vez.
- **Ctrl+flecha derecha / izquierda**: cambia solo la sección **principal / secundaria**.
- **Ctrl+flecha arriba / abajo**: recorre los presets del SF2 activo.

El mando ya no cambia de instrumento: sus controles están reservados a efectos y
expresión (ver [sección 6](#6-mando--gamepad)).

---

## 3. Teclado del PC

Mapeo por defecto (configurable en el menú «Configurar Teclas»):

| Tecla | Nota (octava principal) | Tecla | Nota (octava secundaria) |
|---|---|---|---|
| Q | do | A | do |
| W | re | S | re |
| E | mi | D | mi |
| R | fa | F | fa |
| T | sol | G | sol |
| Y | la | H | la |
| U | si | J | si |
| I | do agudo | K | do agudo |
| 2 | do# | L | re agudo |
| 3 | re# | Z | do# |
| 5 | fa# | X | re# |
| 6 | sol# | V | fa# |
| 7 | la# | B | sol# |
| | | N | la# |

### Atajos completos

| Tecla | Acción |
|---|---|
| `F1` | Exportar partitura (TXT `version:2`). |
| `Ctrl+F1` | Importar grabación MIDI (multiinstrumento). |
| `F2` | Grabar / parar. |
| `Ctrl+F2` | Exportar grabación MIDI. |
| `F3` | Reproducir / parar. |
| `Ctrl+F3` | Asignar el instrumento actual a todos los eventos grabados. |
| `F4` | Exportar audio WAV. |
| `Ctrl+F4` | Convertir la pista de fondo a MIDI (detección de onset por RMS). |
| `F5` | Importar partitura (TXT o PDF con texto extraíble). |
| `F6` | Cambiar la **fuente de sonido del ritmo** (sintetizador / MIDI / SF2 / batería custom). |
| `F7` | Importar pista de fondo (WAV/OGG). |
| `Ctrl+F7` | Borrar la pista de fondo. |
| `F8` | Iniciar / detener el ritmo. |
| `F9` | Cambiar el patrón rítmico. |
| `F10` | Calibrar el mando (asistente con voz, beeps y vibración). |
| `Ctrl+F10` | Mostrar / ocultar el diagnóstico del mando. |
| `F11` | Cambiar modo de auto-acorde: single → major → minor. |
| `F12` | Activar / desactivar el looper. |
| `Ctrl+F12` | Activar / desactivar el arpegiador. |
| `Ctrl+Shift+F12` | Cambiar el modo del arpegiador (up / down / random). |
| `TAB` | Cambiar de efecto (22 tipos). |
| `↑` / `↓` | Subir / bajar octava. |
| `←` / `→` | Cambiar sonido global. |
| `Ctrl+←` / `Ctrl+→` | Cambiar sonido de la sección secundaria / principal. |
| `Ctrl+↑` / `Ctrl+↓` | Preset SF2 anterior / siguiente. |
| `SHIFT` (izq. o der.) | Mantener para pedal de sustain. |
| `ESPACIO` | Seguro de tono: congela el pitch bend actual. |
| `ALT` | Abrir / cerrar el menú. |
| `ESC` | Confirmación de salida (`S` = sí, `N` = no). |
| `INSERT` / `SUPR` | BPM +5 / −5. |
| `HOME` / `END` | Ataque +50 / −50 ms (0–2000 ms). |
| `REPÁG` / `AV PÁG` | Release −50 / +50 ms (50–3000 ms). |

Atajos de parámetros del efecto activo:

| Tecla | Parámetro | Tecla | Parámetro |
|---|---|---|---|
| `P` / `O` | Frecuencia LFO −/+ | `.` / `,` | Profundidad +/− |
| `M` / `-` | Feedback +/− | `+` | Distorsión + |
| `\` / `ñ` | Distorsión − | `9` / `0` | Bit crush −/+ |
| `^` / `` ` `` | Eco: repeticiones −/+ | `4` / `1` | Eco: decaimiento −/+ |
| `[` / `]` | Frecuencia del filtro −/+ | `;` / `/` | Q del filtro −/+ |

Dentro de los menús: `↑`/`↓` navegan, `Enter` ejecuta y `ESC` cierra o retrocede.
El mando **no** navega menús: START/GUIDE intercambia las ranuras de efecto A/B.

---

## 4. Ratón

Mantener pulsado el **botón izquierdo** controla el *pitch bend* según la posición
vertical del cursor (arriba = tono más alto, abajo = más bajo). Es el único uso del
ratón: **no se puede tocar con el ratón**. Si el mando está conectado y el stick
izquierdo está activo, el mando tiene prioridad y un clic accidental no le quita el
control del tono. El seguro de tono (`ESPACIO` / L3) congela también el pitch del ratón.

---

## 5. MIDI

### Entrada

Se abre el último dispositivo MIDI de entrada detectado. Se procesan:

- **Note On / Note Off** (canales 0–15) → toca o suelta la nota, con su velocity.
- **CC0 / CC32** → banco (MSB/LSB); **program_change** → instrumento por canal.
- **CC64** → pedal de sustain.
- **CC1** → profundidad del vibrato. Con `none` se envía **0**: las notasSF2 no se tiñen con modulación.
- **CC7** → volumen global.
- **CC74** / **CC10** → parámetros del efecto (según el efecto activo); vuelven a 64 al desactivarlo.
- **CC91** → reverb; solo se envía >0 con el efecto `reverb`, si no, **0**.
- **Pitch Bend** → rango clásico de ±2 semitonos (respeta el seguro de tono).

La batería entrante por el canal 9 se enruta al sonido de batería correspondiente.

### Reproducción multiinstrumento

Cada evento guarda **tiempo, nota, modo, velocity, canal, banco y programa**. La
reproducción respeta el instrumento original de cada evento: se asigna un canal
FluidSynth distinto por combinación `(SoundFont, banco, programa)` y el canal 9 queda
reservado para batería. Así, un mismo archivo puede tocar piano, bajo y batería a la vez.

El comportamiento se elige en el menú (opciones 15 y 16) y se guarda en `config_piano.json`:

| Modo | Descripción |
|---|---|
| `archivo` (predeterminado) | Usa el canal, banco, programa y SoundFont guardados en el archivo. |
| `actual` | Toca toda la secuencia con el instrumento seleccionado ahora. |
| `sf2_fijo` | Fuerza un único SoundFont para todas las notas melódicas. |

Orden preferido de SoundFonts para MIDI: `sf2_fluidr3_gm`, `sf2_generaluser-gs`,
`sf2_musescore_general`, `sf2_weedsgm3`.

### Salida

Se abre el dispositivo MIDI de salida por defecto. La batería del ritmo usa el canal 9.
Los archivos exportados son MIDI tipo 1 a 120 BPM, con `control_change` de banco,
`program_change` por canal y velocity por nota. Se añade un meta evento de texto
`SoundFont: nombre | ruta` para que, al importar el archivo, se vuelva a cargar el
SoundFont original. Los archivos MIDI antiguos de 5 campos siguen siendo compatibles.

---

## 6. Mando / gamepad

Se usa la API SDL GameController de pygame-ce (`pygame._sdl2.controller`) con respaldo
a joystick crudo para mandos no reconocidos. Se detectan y clasifican:

- **Sony**: PlayStation 3, 4, 5, DualShock, DualSense, Sixaxis.
- **Nintendo**: Switch Pro, Joy-Con, GameCube, N64.
- **Xbox**: Xbox One, Series, compatible.
- **Steam**: Steam Deck, Steam Controller, Steam Input.
- **Genéricos**: 8BitDo, GameSir, Flydigi, Logitech, Razer, Hori, etc.

Hay **conexión y desconexión en caliente** (*hotplug*): se detectan al instante mediante
eventos SDL y, como respaldo, con un sondeo cada 1,5 s. Al conectar se anuncia el nombre
y tipo por voz, se enciende el LED en cian y (si el mando lo soporta) vibra una vez.

### Controles (solo efectos y expresión)

| Control | Acción |
|---|---|
| **Stick izq. horizontal** | *Pitch bend*; el último valor queda **retenido** hasta pulsar R3 (L3 lo bloquea). |
| **Stick izq. vertical** | Cambia los **semitonos del pitch** de forma **escalonada y retenida** (1-24). Arriba sube, abajo baja; al soltarlo el valor **se queda fijo** en el semitono elegido, sin saltos ni vueltas al centro. Tiene zona muerta (0,25), histéresis por dirección y repetición acelerada según la deflexión. No es volumen ni velocity. R3 lo reinicia. |
| **L2 / LT** | Bajar el **volumen de nota** (0–100 %). |
| **R2 / RT** | Subir el **volumen de nota** (0–100 %). |
| **Stick der. X / Y** | Control **continuo y relativo** de los parámetros del efecto activo. Tiene zona muerta ancha (0,22) para ignorar la deriva del stick y se procesa a 20 Hz: el valor se queda donde lo dejas y no produce lag. Con `none`, `tremolo` o `sidechain` el eje Y no hace nada, para que nunca parezca un control de volumen. |
| **A / Cruz (PS)** | Mantener: pedal de sustain; al soltarlo se libera. |
| **B / Círculo** | Siguiente efecto de la ranura activa. |
| **X / Cuadrado** | Activar / desactivar (*bypass*) el efecto. |
| **Y / Triángulo** | Restablecer los parámetros del efecto a sus valores por defecto. |
| **L1 / LB** (mantener) | Bajar la cantidad de reverb con paso fino (0,02). |
| **R1 / RB** (mantener) | Subir la cantidad de reverb con paso fino (0,02). |
| **Cruceta ↑ / ↓** (mantener) | Siguiente / anterior efecto, con repetición mientras se mantiene. |
| **Cruceta ← / →** (mantener) | Bajar / subir la intensidad del efecto con paso fino y repetición. |
| **L3** | Seguro de tono (congela el pitch). |
| **R3** | Reinicia el *latch* de tono, el *latch* de semitonos, el seguro y el *bend* a cero. |
| **START / GUIDE** (Options / Plus) | Intercambiar las ranuras de efecto **A** y **B**. |
| **BACK mantenido + START / GUIDE** | Cambiar al siguiente **perfil por género** (sin menús). |
| **BACK / SELECT** (Share / Menos) | Anunciar el estado: perfil, ranura, efecto, reverb, volumen de nota y modo MIDI. |

**L2/R2 no cambian el volumen maestro**: modifican el volumen de cada nota (factor
aplicado a las muestras y a la velocity de FluidSynth). El volumen global sigue
controlándose desde el menú y MIDI CC7.

El mando **no** graba, reproduce, importa ni exporta, no activa el looper ni el
auto-acorde y **no abre menús**. En la confirmación de salida solo se aceptan `S` y `N`
del teclado.

### Ranuras de efecto A/B

Cada ranura recuerda su propio efecto, estado (activo/desactivado) y parámetros.
B, X, Y, LB/RB, la cruceta y el stick derecho editan **solo la ranura activa**;
START/GUIDE cambia entre A y B sin perder la configuración de ninguna.

### Perfiles por género

Hay siete perfiles que cargan de golpe dos efectos (A y B) con parámetros afinados:

| Perfil | Ranura A | Ranura B |
|---|---|---|
| **Neutro** (predeterminado) | `none` | `none` |
| **Electrónica** | `sidechain` | `pingpong` |
| **Jazz** | `reverb` | `chorus` |
| **Rock** | `distortion` | `wah_wah` |
| **Pop** | `chorus` | `echo` |
| **Reggaeton** | `sidechain` | `downsample` |
| **Trap** | `glitch` | `formant` |

El perfil **Neutro** deja el sonido original intacto: no aplica efectos, no envía
modulación CC1 ni reverb CC91 a los SoundFonts, y los efectos solo se aplican si los
seleccionas explícitamente con B, la cruceta, X o los atajos de teclado. Puedes seguir
editando libremente las ranuras después de elegir un perfil; los cambios se guardan.

Cambia de perfil en directo con:

- **`Ctrl+F9`** (teclado).
- **BACK mantenido + START/GUIDE** (mando).
- **Menú, opción 18**.

### Retroalimentación del mando

- **Vibración**: confirma la conexión, cada acción de botón, cada nota tocada (incluidas
  las notas MIDI y del arpegiador) y el resultado de la calibración. Se puede desactivar
  desde el menú «Retroalimentación háptica: ON/OFF».
- **LED**: se enciende en cian `(0, 255, 204)` al conectar.
- **Voz**: los avisos generales usa el lector de pantalla del sistema
  (`accessible_output2.Auto()`), mientras que las acciones del mando se envían por
  **SAPI5** de forma explícita. Si SAPI no está disponible, se usa el lector de pantalla.
  Activa o desactiva SAPI en el menú «Voz SAPI del mando» (opción 17). El estado
  anunciado incluye ahora el perfil activo.
- **Beeps**: confirmaciones de la calibración (agudo = paso detectado, grave = error).

---

## 7. Calibración y diagnóstico del mando

### Por qué calibrar

SDL puede normalizar, renumerar o invertir los ejes de forma distinta según el mando y
el driver. Si el stick izquierdo no mueve el tono, o mueve el tono el derecho, la
calibración aprende **qué eje físico real** controla cada función y lo guarda en la
configuración, asociado al **nombre del mando** (para que un mapa de PS4 no se aplique
a un mando distinto).

### Calibrar (F10 o menú «Calibrar mando»)

1. Conecta el mando y pulsa **F10**.
2. Suelta todos los controles; oirás un beep y sentirás una vibración antes de cada paso.
3. Mueve **completamente a la derecha y mantén** el stick izquierdo (eje del tono).
4. Mueve **completamente arriba y mantén** el stick izquierdo (eje de semitonos del pitch).
5. Repite con el stick derecho (horizontal y vertical).
6. Presiona a fondo **L2** y luego **R2** (gatillos de volumen de nota).
7. Al final, el asistente te pedirá **mover el stick izquierdo a la derecha otra vez**
   para *verificar* de verdad que el tono responde. Si falla, se restaura el mapa
   anterior y se te indica que lo intentes de nuevo; el mapa no se guarda si no funciona.

Cada captura exige una desviación sostenida (≥0,60 del recorrido) para evitar que un
movimiento ajeno asigne el eje equivocado. También se registra la posición de reposo
para compensar sticks desgastados o con deriva.

### Diagnóstico (Ctrl+F10 o menú «Diagnóstico de mando»)

Muestra un panel en pantalla con: nombre y tipo de mando, modo (SDL / compatibilidad),
mapa calibrado, **todos los ejes crudos**, ejes normalizados, L2/R2, volumen de nota,
pitch y su valor retenido, velocity, rango, ranura de efecto, estado de SAPI y origen
del *bend*. Las líneas largas se ajustan automáticamente para que no se oculte ningún eje.

Además se escribe `C:\Users\robert\Documents\PianoProfesional_Data\mando_diagnostico.txt`
con el estado completo (incluido el *mapping* SDL). El archivo se genera tras una lectura
real de los ejes, no vacío. Si el pitch sigue sin funcionar, adjunta ese archivo al
informar del problema.

---

## 8. Menús

Se abre **solo con ALT**. Se navega con `↑`/`↓`, se ejecuta con `Enter` y se cierra con
`ESC`. El mando no participa en los menús. Las opciones son:

1. **Voz: ON/OFF** — silencia o reactiva toda la síntesis de voz.
2. **Volumen: N%** — sube el volumen general en pasos del 20 %.
3. **Configurar Teclas** — reasigna las 26 notas del mapa de teclado.
4. **Cargar Carpeta de Samples (WAV/OGG)** — abre el selector de carpeta.
5. **Añadir Instrumento Externo (.sf2 / .sfz)** — abre el selector de archivo.
6. **Buscar Actualización** — comprueba GitHub.
7. **Mando: ON/OFF (tipo)** — activa o desactiva el mando.
8. **Zona muerta del mando: N.NN** — cicla 0,05 / 0,10 / 0,15 / 0,20 / 0,25 / 0,30 / 0,40.
9. **Retroalimentación háptica: ON/OFF** — activa o desactiva la vibración del mando.
10. **Calibrar mando (asistente)** — lanza F10.
11. **Rango de tono del mando: N semitonos** — cicla 1, 2, 3, 5, 7, 12, 15, 24.
12. **Diagnóstico de mando** — panel en pantalla + archivo de diagnóstico.
13. **Cerrar Menú**.
14. **Ver Lista de Comandos** — pantalla de ayuda.
15. **Modo reproducción MIDI: archivo / actual / sf2_fijo** — ver [sección 5](#5-midi).
16. **SoundFont para MIDI: nombre o automático** — elige el SF2 para el modo `sf2_fijo`.
17. **Voz SAPI del mando: ON/OFF** — activa la voz SAPI5 para el feedback del mando.
18. **Perfil del mando: nombre** — cambia al siguiente perfil por género (o `Ctrl+F9`).
19. **Idioma: Español/English/Deutsch** — traduce voz y pantalla al instante.
20. **Intensidad de vibración: N%** — cicla 0/25/50/75/100 %.
21. **Entrada MIDI: nombre o automática** — selecciona el puerto de entrada.
22. **Salida MIDI: nombre o automática** — selecciona el puerto de salida.
23. **Enviar notas a MIDI out: ON/OFF** — reenvía las notas tocadas.
24. **Repositorio de actualizaciones: propietario/repositorio** — escribe el repositorio
    de GitHub del que se descargará el `.exe`; se guarda en `config_piano.json`.

Los cambios se guardan automáticamente en `config_piano.json`.

---

## 9. Ritmo, batería, arpegiador, looper y auto-acorde

### Ritmo y batería

`SistemaRitmo` trabaja a 16 pasos (semicorcheas) con BPM de 40 a 300 (por defecto 120).
Patrones disponibles: `metronomo`, `rock`, `techno`, `pop`, `vals` (3/4), `hiphop` y
`jazz`. F8 inicia/para, F9 cambia el patrón e INSERT/SUPR ajusta el BPM. La salida puede
ser sintetizador interno, MIDI (canal 9), SF2 o un banco de batería personalizado/SF2;
F6 rota la fuente. El stick derecho del mando ya no modifica el BPM.

### Arpegiador

Ctrl+F12 lo activa; Ctrl+Shift+F12 cambia entre `up`, `down` y `random`. Toca una nota
cada corchea a partir de las notas que mantengas pulsadas (teclado, MIDI o mando).

### Looper

F12 activa el *overdub*: las nuevas grabaciones no borran las anteriores y las marcas
de tiempo se envuelven con el periodo de 16 pasos `(60/BPM)*16`. El mando no controla
el looper.

### Auto-acorde

F11 cicla `single → major → minor`. El acorde mayor añade +4 y +7 semitonos; el menor
añade +3 y +7. No se aplica a la batería ni a las notas generadas por el arpegiador.

---

## 10. Grabación, importación y exportación

| Función | Atajo | Formato / detalle |
|---|---|---|
| Grabar / parar | `F2` | Anuncia el número de notas al parar. No se puede grabar durante la reproducción. |
| Reproducir / parar | `F3` | Respeta canal, banco, programa y velocity de cada nota; restaura el instrumento original al terminar. |
| Exportar MIDI | `Ctrl+F2` | `grabacion_midi_<timestamp>.mid` (tipo 1, multiinstrumento, con meta `SoundFont`). |
| Importar MIDI | `Ctrl+F1` | Vía `mido`; canal 9 → batería; velocity < 50 se realza +40; lee el SoundFont guardado. |
| Convertir pista | `Ctrl+F3` | Cambia el instrumento de todos los eventos grabados. |
| Exportar WAV | `F4` | `grabacion_full_<fecha>.wav`, 44,1 kHz/16 bit/estéreo, con efectos y render SF2 fuera de línea, normalizado a 0,95. |
| Exportar partitura | `F1` | TXT `version:2`: tempo real, compás y notas `inicio:duración:velocidad:nota:modo:canal:banco:programa`. Conserva polifonía y multiinstrumento. |
| Importar partitura | `F5` | Acepta TXT `version:2` y **PDF con texto extraíble** (`pypdf`). Corrige `mis→f#`, admite notas `3c`/`c3`, polyteclas, canal 9, banco/programa/velocity, ignora líneas malformadas, limita tamaño y pide confirmación antes de sobrescribir. `Ctrl+F5` la muestra en pantalla. |
| Importar pista de fondo | `F7` | WAV/OGG; se mezcla al 50 % en el WAV exportado. |
| Borrar pista de fondo | `Ctrl+F7` | — |
| Convertir fondo a MIDI | `Ctrl+F4` | Detección de onset por RMS → notas de bombo inyectadas en la grabación. |

Ninguna de estas funciones se puede iniciar desde el mando. Todos los archivos se
guardan en la carpeta de datos (ver [sección 14](#14-archivos-y-rutas-de-datos)).

---

## 11. Efectos

22 efectos (`none` + 21) que se recorren con **TAB** en el teclado o con **B** /
la cruceta ↑↓ en el mando:

`none`, `vibrato`, `tremolo`, `phaser`, `flanger`, `chorus`, `distortion`, `reverb`,
`echo`, `radio`, `bit_crush`, `reverse`, `autopan`, `ring_mod`, `wah_wah`,
`octave_fuzz`, `sidechain`, `pingpong`, `downsample`, `tape_stop`, `glitch`, `formant`.

Los seis efectos añadidos están pensados para electrónica, jazz, rock, pop, reggaeton y
trap: `sidechain` (bombeo de ganancia), `pingpong` (eco alternado izquierda/derecha),
`downsample` (reducción de tasa de muestreo), `tape_stop` (frenada/parada de cinta),
`glitch` (fragmentos y saltos aleatorios) y `formant` (coloración vocal por formantes).
El antiguo efecto `robot` se ha eliminado.

Procesado DSP con numpy: modulación por índices (vibrato/phaser/flanger/chorus),
ganancia (tremolo/wah/sidechain), `tanh` (distorsión/radio/octave_fuzz), retardos
(reverb/echo/pingpong), cuantización (bit crush/downsample), inversión (reverse),
panelado (autopan), frenado de cinta (tape_stop), fragmentación (glitch) y filtros de
formante (formant).

Cada efecto tiene parámetros propios (frecuencia LFO, profundidad, delay, feedback,
distorsión, etc.) ajustables con los atajos de la [sección 3](#3-teclado-del-pc), con el
stick derecho del mando (control relativo a 20 Hz con zona muerta anti-deriva) o con
la cruceta ←→. LB/RB ajustan la reverb con paso fino. Al soltar el stick se anuncian
los valores por voz (con 1,2 s de descanso entre avisos). Los CC de FluidSynth se
reenvían como máximo cada 0,30 s para no recalcular la reverb en cada frame.
**CC1 solo envía modulación con `vibrato` y CC91 solo reverb con `reverb`**; con
cualquier otro efecto (o con `none`) ambos quedan a 0 para no alterar el instrumento
original. CC74 y CC10 vuelven a 64 al desactivar el efecto que los usa.
Hay **dos ranuras independientes A/B** que se intercambian con START/GUIDE y
**siete perfiles por género** que se cambian con `Ctrl+F9` o BACK+START.

---

## 12. Pitch, volumen, velocity y ADSR

### Pitch bend

- Valor global en `[-1, 1]` que vuelve al centro por decaimiento (`×0,9` por frame).
- **Rango ±2 semitonos** para MIDI, ratón y mando. El mando tiene su propio rango,
  también **±2 semitonos por defecto** (configurable de 1 a 24 solo desde el menú,
  opción 11). Con el mando el cambio se aplica con **portamento suave** (~150 ms)
  para que el salto de tono sea natural y melodioso en el piano, no brusco.
- Con el mando, el último valor del stick queda **retenido**: no vuelve al centro al
  soltarlo. L3 bloquea el valor y R3 lo reinicia a cero; el seguro de tono (`ESPACIO`)
  congela el valor también frente al MIDI.
- En **SoundFonts SF2** se aplica RPN 0 (rango en semitonos) y `pitch_bend` por canal,
  y se envía **antes del `noteon`** para que las notas nuevas nazcan afinadas con el bend.
- En **samples / SFZ** se aplica re-muestreo con interpolación lineal en tiempo real;
  la curva del stick es suave (`valor × (0,62 + 0,38·|valor|)`) para que se note desde
  el centro de la zona muerta.

### Volumen y velocity

- `VOLUMEN_GLOBAL` por defecto 0,7. Se ajusta desde el menú o MIDI CC7 y se envía CC7
  a los 16 canales FluidSynth. **L2/R2 no lo modifican**.
- **Volumen de nota** (0–100 %, inicial 100 %): se ajusta con **L2/R2**. Escala la
  ganancia de cada muestra y la velocity enviada a FluidSynth; al llegar a 0 se
  silencian las notas en curso.
- La **velocity** (1–127) es la fuerza de **cada nota**: teclado = 127, MIDI = la
  recibida, samples propios = la del archivo. El stick izquierdo vertical **no** es
  velocity: controla los semitonos del pitch. No es el volumen global ni el de nota.

### Ataque, release y pedal

- Ataque 0 ms y release 100 ms por defecto, ajustables con HOME/END y REPÁG/AV PÁG.
- Pedal de sustain con SHIFT, CC64 o A del mando. Varias fuentes pueden mantenerlo a
  la vez sin pisarse (`FUENTES_PEDAL`).

---

## 13. Accesibilidad y retroalimentación

- **Síntesis de voz** mediante `accessible_output2.Auto()` (NVDA, JAWS, SAPI, etc.)
  para los avisos generales y el menú «Voz: ON/OFF» silencia o reactiva **toda** la voz.
- **SAPI5 explícita** para el feedback del mando: vibración, altavoz y voz se
  complementan. Se activa por defecto si está disponible y se controla con la opción
  17 del menú. Los objetos COM de SAPI se usan desde un único hilo para evitar fallos
  aleatorios; si no hay SAPI, el mando habla por el lector de pantalla.
- Por defecto los avisos se encolan para que el lector los lea completos; los avisos
  críticos (calibración, confirmaciones) se dicen de inmediato interrumpiendo la cola.
- **Beeps** generados con numpy para confirmaciones y errores.
- **Vibración y LED** del mando (ver [sección 6](#6-mando--gamepad)).
- **Interfaz visual** con colores de alto contraste y nombres de nota en pantalla; el
  ratón se captura (`set_grab`) para evitar pérdidas de foco.
- **Registro de errores** en `crash_log.txt` para diagnóstico.

---

## 14. Archivos y rutas de datos

Carpeta de datos: **`C:\Users\robert\Documents\PianoProfesional_Data`** (se crea sola).

| Archivo | Contenido |
|---|---|
| `config_piano.json` | Carpetas de samples, rutas SF2/SFZ, presets, ajustes del mando (habilitado, deadzone, mapa de ejes + id, retroalimentación, rango de pitch), modo MIDI, SoundFont MIDI, puertos MIDI, idioma, voz SAPI y repositorio de actualizaciones. |
| `mando_diagnostico.txt` | Estado real de ejes, botones, volumen de nota, latch de tono y mapeo SDL del mando. |
| `crash_log.txt` | Errores de ejecución. |
| `grabacion_midi_<timestamp>.mid` | Grabaciones MIDI exportadas (multiinstrumento). |
| `grabacion_full_<fecha>.wav` | Audio exportado. |
| `partitura_<fecha>.txt` | Partituras exportadas (`version:2`). |
| `piano_actualizacion_<versión>.exe.download` | `.exe` descargado antes de instalar una actualización. |
| `piano_instalar_actualizacion.bat` | Script temporal que reemplaza el ejecutable y lo relanza. |

La carpeta de recursos (`piano_sounds\`) debe estar junto al script al ejecutar desde
Python, o dentro de `_internal\` en la distribución empaquetada. En Windows se añade
automáticamente el directorio del script a `PATH` y a `os.add_dll_directory()` para
cargar las DLLs incluidas.

**No se guardan en la configuración**: el mapa de teclas personalizado, el volumen, el
efecto activo ni el BPM (se reinician al cerrar). Sí se guardan el rango de pitch del
mando, el modo MIDI, el SoundFont elegido y el estado de SAPI.

---

## 15. Dependencias y empaquetado

**Obligatorias**: `pygame-ce` (con `mixer`, `midi`, `joystick` y `_sdl2.controller`),
`numpy`, `mido`, y la biblioteca estándar (`tkinter`, `json`, `urllib`, `wave`, etc.).

**Opcionales (detectadas en tiempo de ejecución)**:

- `fluidsynth` + `libfluidsynth-3.dll` — SoundFonts SF2.
- `accessible_output2` — síntesis de voz (lector de pantalla y SAPI5).
- `pygame._sdl2.controller` — mando SDL (hay respaldo a joystick crudo).
- `pypdf` — importación de partituras en PDF.
- `fluidsynth` (Python) para el render SF2 fuera de línea.

`piano.spec` incluye `piano_sounds`, las DLLs (`binaries = [('*.dll', '.')]`), los
*hidden imports* `mido.backends.pygame`, `pygame._sdl2`, `pygame._sdl2.controller` y
`pypdf`, y `collect_all('accessible_output2')`. El resultado es una carpeta en
`dist\piano\`. Para publicar una actualización, crea un release de GitHub con
**únicamente** `piano.exe` como asset (nunca `Source code (zip/tar.gz)` ni archivos
`.py`), etiquetado como `vX.Y`; el actualizador solo descarga el `.exe`.

---

## 16. Limitaciones conocidas

1. **No hay exportación a PDF**: «Exportar Partitura» genera un TXT con formato propio;
   los PDF solo se pueden **importar**, y solo si contienen texto seleccionable (no
   partituras dibujadas como imagen).
2. El **ratón solo controla el pitch**; no sirve para tocar notas.
3. El **mapa de teclas personalizado no se persiste** entre sesiones.
4. **F6** cambia la fuente de sonido del ritmo, no pone el teclado en modo batería (el
   modo batería se alcanza recorriendo los sonidos con las flechas).
5. **Ctrl+←/→** cambian el sonido por sección, no la octava (la octava es ↑/↓).
6. La **vibración** requiere modo SDL GameController; en el respaldo a joystick crudo
   depende de que el driver exponga `rumble` (muy poco común). El LED y la voz funcionan
   igualmente.
7. El **pitch en vivo de SFZ/samples** es aproximado (re-muestreo); en **SF2** es exacto
   mediante RPN y `pitch_bend`.
8. La duración máxima de nota y el volumen general no se guardan en la configuración.
9. Si faltan los archivos de `piano_sounds\`, el modo piano suena en silencio.
10. Las DLLs incluidas son para **Windows**; el código es multiplataforma, pero el
    empaquetado está preparado para Windows.
11. El mando **no puede abrir menús ni iniciar acciones de archivo**: usa el teclado.
12. La reproducción multiinstrumento depende de que estén cargados los SoundFonts
    mencionados en el archivo MIDI; si faltan, se usa el SF2 preferido disponible.

---

*Piano Profesional Plus v5.1 — Creado para que cualquiera, con o sin visión, pueda
tocar, grabar y crear música.*


---

## Novedades de esta versión

- **Semitonos estables**: el stick izquierdo vertical usa pasos relativos con zona muerta, histéresis y retención; al soltarlo ya no se descontrola ni vuelve al centro. R3 lo reinicia.
- **Partituras y PDF**: exportación/importación v2 probadas con 3001 notas polifónicas, canal 9, banco/programa y velocity; importación de PDF con texto (`pypdf`); caché de reproducción para partituras largas.
- **Idiomas sin spanglish**: frases y plantillas completas en español, inglés y alemán para voz, menús, pantalla y mensajes dinámicos; menú opción 19, persistente.
- **Actualizaciones GitHub**: descarga exclusiva del `.exe` compilado, verificación de cabecera/tamaño/SHA-256, confirmación por voz, copia `.bak`, reemplazo y relanzamiento. Repositorio configurable en la opción 24 del menú. El release no incluye fuentes.
- **Mando**: stick izquierdo vertical = semitonos del pitch (1-24); stick derecho Y = frecuencia LFO; X = parámetro principal. L2/R2 = volumen de nota, nunca maestro.
- **Auto-calibración**: al conectar un mando sin mapa guardado se intenta calibrar en segundo plano; F10 sigue disponible para el asistente guiado.
- **Vibración configurable**: menú opción 20 (0/25/50/75/100 %), persistente.
- **MIDI IN/OUT**: selección por nombre, reintento automático, canal/banco/programa/CC entrantes, pitch bend sostenido y reenvío opcional a MIDI out (opciones 21-23).
- **SAPI**: interrupción real purgando la voz en curso al encolar; sin `sleep` en el hilo principal.
- **Código**: sin comentarios ni docstrings; MIDI en vivo, partituras e i18n extraídos a `midi_io.py`, `partituras.py` e `i18n.py`.
