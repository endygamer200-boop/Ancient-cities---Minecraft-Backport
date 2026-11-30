# Ancient Cities (Forge 1.12.2)

Ancient Cities + Warden + Sculk + Deepslate para Minecraft 1.12.2.
ModID: `ancientcities`  ·  Paquete: `com.ancientcities`

## Compilar en GitHub (sin instalar nada)
1. Crea un repositorio nuevo en GitHub y sube **el contenido** de esta carpeta (que `build.gradle` y `src/` queden en la raiz).
2. Ve a la pestaña **Actions** -> "Build mod" (se ejecuta solo al hacer push; tambien con "Run workflow").
3. Al terminar, abre la ejecucion y descarga el artefacto **AncientCities-1.12.2** (contiene el .jar).
   Usa el `ancientcities-1.12.2-1.0.0.jar` (no el `-sources`).

## Compilar en local
1. Descarga el **MDK de Forge 1.12.2-14.23.5.2860** (files.minecraftforge.net) y descomprimelo en una carpeta nueva (necesitas JDK 8; el MDK trae `gradlew`).
2. Borra del MDK la carpeta `src/` y el `build.gradle`, y copia encima **este** `src/` y `build.gradle`.
3. En esa carpeta:
   - `gradlew setupDecompWorkspace`
   - `gradlew build`  -> el jar queda en `build/libs/`
   - Para probar: `gradlew runClient`
   - IntelliJ: `gradlew genIntellijRuns` y abre como proyecto Gradle.

## Contenido
- Bloques: familia deepslate (bloque, cobbled, polished, bricks, tiles, chiseled, cracked, reinforced + escaleras/losas/muros),
  sculk, sculk vein (simplificada), sculk sensor, sculk catalyst, sculk shrieker, soul lantern.
- Item: echo shard. Efecto: Darkness (con oscurecimiento de pantalla).
- Warden (huevo en el creativo): 500 HP, oye vibraciones (sin vista), sistema de ira, sonic boom, emerge.
- Vibraciones: pasos, romper/colocar bloques, daño, caidas, muertes, abrir puertas/cofres.
- Ancient City: se genera bajo tierra (Y base 14) en el overworld, ensamblada con los bloques jigsaw de los .nbt originales.

## Pendiente / aproximaciones
- Sonidos: originales (de w.zip) para Warden (ambiente, agitado, enfadado, rugido, latido, olfateo, tentaculos, sonic boom...), sculk, sensor, shrieker, catalyst, vein y deepslate. Se declaran en `assets/ancientcities/sounds.json`.
- Modelo del Warden portado a mano (ModelWarden.java): si se ve raro, ajusta offsets ahi.
- Sculk vein = capa plana (no multicara). Sculk sensor sin tentaculos visibles.
- Candles/campfire/lectern/lever/soul fire de las estructuras se sustituyen (antorcha/aire).
- Texturas/estructuras son de Mojang: uso personal, no las redistribuyas.
