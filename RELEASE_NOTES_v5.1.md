# Piano Profesional Plus v5.1

Se distribuye **solo el ejecutable compilado** y sus recursos; este repositorio no contiene los archivos `.py` del programa.

## Novedades

- **Semitonos estables**: el stick izquierdo vertical usa pasos relativos con zona muerta, histéresis y retención. Al soltarlo, el valor se mantiene en el semitono elegido. R3 lo reinicia.
- **Partituras**: formato `version:2` con polifonía, tempo, compás, canal, banco, programa y velocity. Importación y exportación probadas con partituras largas.
- **PDF**: se pueden importar partituras en PDF con texto seleccionable.
- **Reproducción**: caché de eventos para partituras largas, sin reordenar en cada frame.
- **Idiomas**: español, inglés y alemán completos en voz, menús y pantalla, sin spanglish.
- **Mando**: exclusivo de efectos y expresión. L2/R2 controlan el volumen de nota (nunca el maestro); stick derecho X = parámetro principal, Y = frecuencia LFO.
- **Efectos**: 22 efectos (`none` + 21), ranuras A/B y perfiles por género. Sin `robot`. CC1/CC91 neutralizados salvo en `vibrato`/`reverb`.
- **MIDI**: entrada y salida multiinstrumento, selección de puertos por nombre, canal 9 para batería y reenvío opcional.
- **Voz SAPI**: interrupción real para cambios rápidos de menú.
- **Actualizaciones**: descarga exclusiva del `.exe`, verificación de cabecera/tamaño/SHA-256, confirmación por voz, copia `.bak`, reemplazo y relanzamiento.
- Repositorio de actualizaciones fijado a `robertramirez-cmd/PianoProfesionalPlus`.

## Archivos de esta release

- `piano.exe` — lo usa el actualizador integrado (se descarga y reemplaza el ejecutable actual).
- `PianoProfesionalPlus_v5.1.zip` — instalación completa para usuarios nuevos: contiene `piano.exe` y la carpeta `_internal`.

## Instalación

1. Descarga `PianoProfesionalPlus_v5.1.zip`.
2. Extrae **toda** la carpeta en el destino elegido.
3. Ejecuta `piano.exe`.

Para actualizar una instalación existente, abre el piano y usa el menú **Buscar Actualización**.

## Configuración del repositorio en el piano

Menú → opción **Repositorio de actualizaciones** → escribe `robertramirez-cmd/PianoProfesionalPlus` y pulsa Enter.
