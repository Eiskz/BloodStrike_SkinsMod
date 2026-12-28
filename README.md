
# Hautwechsel

**Hautwechsel** es un proyecto experimental para adaptar modelos y skins a *Blood Strike* en Linux, usando 3DMigoto en un entorno offline. El nombre del repositorio es `BloodStrike_SkinsMod` para que sea fácil de encontrar; el nombre del proyecto es **Hautwechsel**.

> **Estado:** proyecto abandonado. Esta página describe el flujo de trabajo y los problemas conocidos. El programa y sus instaladores ya no forman parte de esta copia, así que estas instrucciones no bastan para instalar una skin desde cero sin recuperar el código y las herramientas originales.

## Qué hace y qué no hace

La idea era reemplazar visualmente un personaje con un modelo externo y mantener el esqueleto, las animaciones y las poses que entrega el juego. El flujo se pensó para Linux y pruebas offline. No convierte cualquier archivo automáticamente: un `.blend`, `.fbx` o `.zip` puede necesitar limpieza, materiales, mapeo de huesos y ajustes manuales antes de servir.

La compatibilidad depende de cómo esté armado cada modelo. Que un archivo abra en Blender no significa que vaya a funcionar en el juego. Un paquete puede carecer de cara, texturas, pesos de vértices o piezas que en el mod original se cargaban desde el juego base.

## Preparar una skin

1. **Haz una copia de trabajo del paquete.** Conserva el ZIP original sin modificar. Extrae los archivos en una carpeta separada y revisa qué contiene: mallas, texturas, materiales, esqueletos y archivos de configuración. No cambies todavía los archivos del juego.
2. **Identifica las piezas del personaje.** Separa mentalmente cabeza/cara, cabello, cuerpo, ropa, accesorios y partes que deban ocultarse. Comprueba si la cara y las texturas están realmente incluidas. Si el paquete depende de recursos del juego base, anótalos: el modelo externo por sí solo no los reemplaza.
3. **Revisa la malla y los materiales en Blender.** Comprueba escala, orientación, normales, materiales y que no haya piezas invisibles o transparentes por una configuración equivocada. Evita aplicar cambios destructivos al único original.
4. **Alinea el modelo con el esqueleto de destino.** El objetivo es que la malla siga los huesos originales del juego. Empareja cada hueso del modelo con su equivalente del esqueleto de destino y verifica que las piezas tengan pesos válidos. No basta con escalar el personaje para hacerlo encajar: una escala desigual puede adelgazar el cuerpo, aplastar el torso o deformar la cadera.
5. **Comprueba accesorios y ropa por separado.** Una pieza solo puede alternarse dentro del juego si el mod y el formato de instalación incluyen una variante seleccionable (por ejemplo, una condición o grupo de recursos). Que el modelo tenga cuernos o ropa en Blender no crea por sí solo un selector en el juego.
6. **Prepara el paquete de mod.** Coloca mallas, texturas y configuración en la estructura que espera 3DMigoto y revisa referencias, nombres y rutas. Evita mezclar archivos de dos variantes de la misma skin.
7. **Prueba offline y corrige una cosa por vez.** Primero revisa la pose quieta; después animaciones, cambios de arma y cámara. Anota qué archivo y qué ajuste cambiaste para poder volver atrás si algo empeora.

## Ajustar las manos en primera persona

Las manos de primera persona necesitan atención aparte. Su pose cambia según el arma y la acción, así que una captura con cuchillo no describe necesariamente el agarre de una espada o un arma de fuego. No reutilices una pose como si sirviera para todas las armas.

1. En una sesión privada y offline, equipa el arma que quieres probar y cambia a primera persona.
2. Captura un dump con el arma visible y en la pose que quieres corregir. Guarda cada dump con un nombre claro, por ejemplo `fps_cuchillo`, `fps_espada` o `fps_rifle`, junto con una nota de la acción usada.
3. Localiza en el dump la geometría de las manos/brazos y la referencia de pose del juego. Conserva una copia intacta del dump. Si cambian arma o animación, genera una captura nueva en vez de asumir que el buffer anterior aplica.
4. Asocia la mano y cada falange con los huesos correspondientes del esqueleto original. Comprueba pulgar, índice, medio, anular y meñique por separado; un mapeo general de la palma puede dejar dedos rígidos, cruzados o doblados al revés.
5. Ajusta la pose de reposo y la orientación de los dedos para que coincidan con el agarre del arma. No corrijas una mano moviendo toda la malla si el error está en una falange concreta. Mantén los pesos y la jerarquía de huesos coherentes para que las animaciones sigan funcionando.
6. Prueba varias acciones con esa misma arma: reposo, movimiento, ataque/uso y transición de cámara si aplica. Luego repite el proceso para cada tipo de arma que tenga un agarre distinto.
7. Si la mano se ve bien quieta pero se rompe al animar, revisa primero el mapeo, los pesos y la jerarquía de huesos. Si solo falla con un arma, compara con un dump de esa arma antes de tocar el resto.

## Pruebas recomendadas

- **Tercera persona:** proporciones, cara, cabello, ropa, cadera, piernas y accesorios.
- **Movimiento:** caminar, correr, saltar y cualquier animación disponible. Busca clipping, piezas rígidas y mallas que se separen del cuerpo.
- **Cambio de arma:** revisa que el personaje no cambie de postura de forma incorrecta y que no desaparezcan piezas.
- **Primera persona:** prueba manos y dedos por separado con cada arma relevante.
- **Materiales:** revisa transparencias, caras invertidas, texturas faltantes y sombreado.
- **Alternativas de accesorios:** comprueba que cada variante tenga una forma real de activarse y desactivarse; no des por hecho que el juego lo permite solo porque la malla contiene esa pieza.

## Problemas conocidos

- Una cara ausente puede deberse a que el paquete no la incluye, a una dependencia del juego base o a una conversión incompleta; hay que inspeccionar los archivos para distinguirlo.
- Falda, cabello y accesorios pueden atravesar el cuerpo o quedar rígidos si no siguen huesos compatibles.
- Una malla que se ve estrecha o aplastada puede tener escala o pesos incorrectos. Cambiar solo la altura no recupera el volumen perdido.
- Las manos y los dedos dependen de la pose del arma y de la animación. Un único ajuste no garantiza compatibilidad con todos los agarres.
- No se llegó a una adaptación automática fiable para cualquier personaje ni a un sistema completo de accesorios intercambiables como el de un juego con soporte nativo.

##

## Plataforma

El flujo documentado se trabajó en **Linux**. No se preparó ni verificó una versión para Windows o macOS. La compatibilidad de Wine/Proton, el juego y 3DMigoto depende de cada instalación.

## Registro técnico del proyecto

Esta sección separa lo observado durante el trabajo de las instrucciones generales de 3DMigoto. El código local fue eliminado después; por eso no se pueden volver a comprobar nombres de menús, formatos propios del adaptador ni valores exactos de configuración.

### Datos que sí quedaron registrados

- Se trabajaba con *Blood Strike* en Linux y con pruebas privadas/offline.
- El lanzador usado para las pruebas fue `run.sh` dentro de `EISK-3Dmigoto-Offline`. Después de reinstalar el sistema, ese script falló porque esperaba `/usr/bin/umu-run`, que ya no estaba instalado. No quedó anotado qué versión de UMU/Proton ni qué dependencias adicionales usaba el paquete.
- Se usó la acción de dump de 3DMigoto con **F8**. Se hicieron capturas en distintas situaciones; una fue con cuchillo en primera persona y otras con katana en tercera persona. El usuario confirmó que la katana se veía bien tras aplicar el ajuste preparado para esa prueba.
- La pose de manos en primera persona cambia con el arma. Se señaló que los dedos seguían con problemas y que un dump de cuchillo no representa todos los agarres.
- La adaptación de Katya llegó a seguir los huesos/animaciones del juego mejor que las pruebas anteriores. Luego se hicieron ajustes visuales de proporción. Excalibur se probó con Katya y el usuario informó que se veía bien en esa prueba.
- En otros personajes se observaron fallos de cara, ropa/falda, materiales, proporciones y manos. Vesna mejoró en la zona de la cadera; Lucy continuó viéndose con poco volumen. Saber llegó a verse sin cara y con dedos de primera persona deformados. Esos resultados no equivalen a una compatibilidad universal.
- Se probó una capa local de análisis con `Qwen3.5-4B-Q4_K_M.gguf`, de modalidad de texto. La salida podía describir avisos, pero no inspeccionaba imágenes ni corregía por sí sola la geometría. No quedó registrado un fine-tuning completado. El plan de un modelo local/VLM quedó como trabajo futuro y luego se descartó al abandonarse el proyecto.

### Capturar un dump: procedimiento general de 3DMigoto

Los pasos siguientes describen el uso general de Frame Analysis documentado por 3DMigoto y herramientas compatibles; **no son una transcripción de la interfaz del adaptador borrado**.

1. Arranca el juego en el entorno de prueba y confirma que 3DMigoto está cargado y en modo de análisis/caza (*Hunting*). En algunos paquetes de desarrollo aparece una superposición; su apariencia depende de la compilación y de `d3dx.ini`.
2. Deja al personaje, arma y cámara en la situación que quieres estudiar. Cierra menús que oculten la malla y evita que otros personajes tapen la pieza objetivo.
3. Pulsa **F8** para generar un Frame Analysis. 3DMigoto crea una carpeta con marca de tiempo en su ubicación de análisis. El juego puede congelarse mientras escribe los datos.
4. Para poder estudiar malla, índices y texturas, el análisis necesita incluir los recursos relevantes: vertex buffers (VB), index buffers (IB), texturas y, si se va a investigar deformación ósea, constant buffers (CB). La opción de análisis puede configurarse en `d3dx.ini` o en una sección de override; la sintaxis exacta depende de la versión/configuración y **no quedó guardada para Hautwechsel**.
5. Repite la captura con una sola variable distinta: arma, cámara o animación. Nombra cada carpeta o copia con etiquetas como `katya_3p_katana_idle` y `katya_1p_knife_idle`. No sustituyas un dump anterior hasta comparar qué recursos cambiaron.
6. Conserva el dump original de solo lectura. Trabaja con una copia y registra fecha, escena, arma, vista, pose y cambios activos. Un dump tomado con un mod habilitado puede capturar el resultado modificado; para una referencia base, desactiva los mods que alteren el objeto si el entorno lo permite.

3DMigoto puede escribir datos de buffers en formatos de texto/binarios y capturar CBs, pero el contenido depende de lo solicitado y de lo que el juego exponga en ese draw call. El nombre de una carpeta por sí solo no demuestra que contenga un esqueleto completo.

### Identificar malla, piezas y recursos del dump

1. Empieza por comparar archivos del mismo dump y por la secuencia de draw calls. Los nombres generados suelen incluir un número de draw y referencias/hash de recursos o shaders; el patrón exacto cambia por herramienta.
2. Relaciona el draw call con la pieza visible usando una sola pieza expuesta en pantalla, conteos de vértices/índices, textura y comparación entre capturas. No asumas que dos buffers con el mismo número de vértices son el mismo objeto.
3. Separa cabeza, cuerpo, ropa, cabello, arma y manos únicamente cuando el dump y el render confirmen que son draws distintos. Un personaje puede usar varios materiales o buffers para una misma región.
4. Importa los buffers con un importador de Blender compatible con ese formato. Las herramientas de la familia 3DMigoto/XXMI permiten importar pares VB/IB y datos de pose; los menús y presets varían. Mantén intactos los identificadores, grupos y datos personalizados que el exportador requiera.
5. Revisa UV, escala, orientación, normales y materiales después de importar. Una apariencia incorrecta en Blender puede ser por orden/orientación de ejes o conversión de texturas, no necesariamente por la malla fuente.

### Qué significa “sacar el esqueleto” de un dump

Un dump de malla **no garantiza** que incluya un esqueleto editable. Los vertex buffers pueden contener índices y pesos de huesos por vértice (datos de *blend indices/weights*); eso identifica influencias, pero por sí solo no define nombres, jerarquía ni huesos en pose de reposo. Los CBs pueden contener matrices óseas que el shader usa para deformar la malla. Un importador compatible puede reconstruir una armature en la pose capturada a partir de esos datos, pero esa pose es una muestra del instante del dump, no necesariamente el rig completo ni la pose de reposo original.

Flujo técnico general, si el dump realmente trae los datos necesarios:

1. Captura el personaje base en una pose clara y guarda VB, IB y CB de los draw calls que lo usan.
2. Importa VB/IB y anota qué grupos de vértices/índices de hueso aparecen. Comprueba que los índices y pesos estén en rangos válidos y que el importador no haya descartado atributos.
3. Importa los datos de pose/CB con una herramienta que reconozca el formato del juego. Verifica que la armature reconstruida coincida espacialmente con la malla en esa pose.
4. Usa esa armature como referencia de correspondencia. Para que la skin sobreviva animaciones, el mod debe conservar o reproducir el contrato de deformación que espera el shader/juego: grupos, índices, pesos y formato/orden de vértices que use el reemplazo.
5. No renombres, reordenes ni elimines grupos de huesos a ciegas. Si el exportador usa índices numéricos, cambiar el orden puede dirigir vértices a otro hueso aunque la malla parezca correcta en reposo.
6. Compara al menos una pose distinta. Si solo se capturó una pose y no se dispone de jerarquía/pose de reposo, no se puede afirmar que el rig reconstruido vaya a reproducir todas las animaciones.

**Límite de lo registrado:** no quedó documentado que Hautwechsel reconstruyera una armature completa desde CBs, ni un procedimiento probado de extracción de jerarquía/pose de reposo para *Blood Strike*. La estabilidad observada de Katya se consiguió siguiendo los huesos originales del juego, pero el código y los pasos exactos de esa adaptación ya no están disponibles. No se debe presentar el flujo general anterior como una función verificada del programa.

### Adaptar una malla al rig original sin romper animaciones

La regla que guio el trabajo fue conservar el movimiento del esqueleto original en vez de imponer una animación fija al personaje externo. Una animación fija o una pose importada como si fuese el rig completo puede coincidir en una captura y fallar al cambiar de arma o reproducir otra animación.

Antes de exportar, revisa estos puntos:

- **Correspondencia:** cada grupo que afecta la malla debe apuntar a la influencia correcta del esqueleto destino. Revisa cuello/cabeza, hombros, codos, muñecas, pelvis, muslos, rodillas y tobillos por separado.
- **Pesos:** los pesos de cada vértice deben sumar de forma válida según lo que admita el formato. Evita vértices sin influencia, influencias sobrantes o pesos repartidos por una costura entre lados distintos.
- **Topología:** conserva el orden/atributos esperados por el exportador. Si se agrega geometría o se cambia la topología, asegúrate de que todos los vértices nuevos tengan grupos/pesos y UV correctas.
- **Transformaciones:** aplica y compara escala, rotación y origen de manera consistente entre referencia y modelo nuevo. No compenses un problema de escala con pesos o con cambios en la armature.
- **Articulaciones:** inspecciona hombros, codos, muñecas, caderas y rodillas en poses dobladas. Las superficies que cruzan articulaciones necesitan transición de pesos; copiar el peso de un único hueso suele producir pliegues o pellizcos.
- **Ropa y cabello:** decide qué huesos existentes deben mover cada pieza. No inventes huesos dinámicos esperando que el juego los anime: solo funcionarán si el juego/rig contiene y actualiza esas transformaciones, o si hay un sistema específico que lo haga.
- **Prueba escalonada:** valida reposo, una pose con articulaciones dobladas, locomoción y cambio de arma. Corrige un problema a la vez y guarda una versión intermedia antes de cada cambio.

### Reutilizar un hueso animado del personaje original

Durante el trabajo se propuso reutilizar en una pieza nueva la influencia de un hueso original que ya tuviera movimiento. El ejemplo fue tomar la influencia de un hueso del cabello que se mueve y asignarla a vértices de una falda para que esa zona siguiera el movimiento existente. También se observó que huesos distintos pueden moverse con amplitudes diferentes: una influencia demasiado intensa en una zona que debería moverse poco puede estirar o deformar la malla.

Técnicamente, hay que distinguir **índice/ID**, **hueso** y **peso**:

- El **ID o índice** identifica un hueso dentro del esqueleto que el juego usa. En un modelo exportado puede aparecer como un grupo de vértices/índice de influencia. El número solo tiene sentido respecto al orden y al esqueleto de destino.
- La **influencia** indica qué vértices siguen ese hueso.
- El **peso** indica cuánto afecta ese hueso a cada vértice, normalmente junto a otras influencias.
- Copiar el ID no crea ni duplica por sí mismo la animación. Hace que los vértices se refieran a la transformación del hueso existente, siempre que el formato/exportador conserve correctamente ese ID y el juego actualice ese hueso.

Procedimiento de ajuste:

1. En el dump/importación del personaje original, identifica un hueso que sí se mueva durante la animación que quieres aprovechar. Compruébalo comparando capturas en dos poses; un solo dump estático no demuestra que el hueso tenga movimiento.
2. Registra el nombre y el ID/índice tal como aparecen en el esqueleto/importador. No copies el número de otro modelo o de otra versión sin comprobar que ambos usan el mismo orden de huesos.
3. En la malla nueva, asigna ese grupo/ID solo a la región que deba seguir el movimiento. Para una falda, empieza por pocos vértices de una sección pequeña y conserva influencias apropiadas en cintura/cadera.
4. Ajusta los pesos gradualmente y con transiciones entre vértices vecinos. No asignes peso completo a toda la falda de golpe: si el hueso del cabello tiene un arco o amplitud grande, la tela puede salir disparada o atravesar el cuerpo.
5. Prueba en el juego la animación que mueve ese hueso y compara el resultado con la captura base. Revisa reposo, movimiento leve y movimiento amplio; inspecciona costuras, cintura y borde de la falda.
6. Si la deformación es excesiva, reduce el peso o limita la influencia a una zona menor. Si la falda queda rígida, verifica que el ID corresponda al hueso animado correcto y que el exportador no haya reordenado los grupos.
7. Guarda una variante por cambio y valida otras animaciones. Un hueso que funciona para un movimiento puede producir clipping en otro.

**Límite importante:** reutilizar un hueso del cabello en la falda comparte su transformación; no convierte ese hueso en un simulador de tela ni cambia su amplitud para la falda. La malla seguirá el movimiento que el juego ya aplica a ese hueso. Por eso conviene escoger un movimiento compatible y controlar qué vértices lo reciben y con qué peso. El registro anterior describe esta idea y sus riesgos, pero no conserva una tabla de IDs concretos ni un ajuste final probado para una falda específica.

### Manos: captura, mapeo y ajuste por arma

Lo registrado para Hautwechsel confirma un dump de cuchillo en primera persona y que los agarres cambian según arma. No se conservaron valores numéricos de rotación/posición de cada dedo ni una tabla completa de huesos; por eso no se publican números inventados.

Procedimiento repetible recomendado para ese tipo de ajuste:

1. Toma un dump independiente por arma y estado: reposo, acción/ataque si aplica y transición relevante. La captura de cuchillo solo valida el cuchillo.
2. Identifica si el draw incluye manos, antebrazos o ambos; evita confundir la mano del modelo con geometría del arma o con otra capa de la escena.
3. Establece la correspondencia de falanges en ambas manos. Revisa pulgar y cada dedo, además de muñeca y antebrazo. Comprueba izquierda/derecha por separado; una asignación espejada puede parecer aceptable en reposo y fallar al cerrar la mano.
4. Mantén la jerarquía de huesos que el juego usa. Ajusta la malla/pesos al rig de destino; no cambies la jerarquía base solo para que una pose capturada encaje.
5. Prueba el agarre con el arma equipada y compara con el dump base: palma, eje del arma, cierre de dedos, separación de falanges y clipping. Evalúa la vista dentro del juego, porque el encuadre y la transformación final no siempre coinciden con Blender.
6. Si la palma está bien pero un dedo se rompe, corrige su mapeo/pesos/pose de falanges sin desplazar toda la mano. Si falla todo el brazo, inspecciona primero muñeca, antebrazo, escala y correspondencia del rig.
7. Repite el ciclo después de cada corrección y prueba animación. Una captura estática correcta no demuestra que la mano funcione al moverse.

### Diagnóstico de errores observados

| Síntoma observado | Qué quedó registrado | Qué revisar primero |
| --- | --- | --- |
| Manos/dedos deformes en primera persona | Se informó el problema; hay dump de cuchillo y cambio de pose por arma. No se documentó una corrección universal. | Dump del arma concreta, asignación de falanges y prueba animada. |
| Personaje sin cara | Se observó en Saber; los análisis de texto plantearon hipótesis, no una causa comprobada. | Confirmar que la malla facial y sus texturas están en el paquete/dump, y revisar dependencias del juego base. |
| Falda o ropa con clipping | Se informó en Paimon y en otros paquetes. | Pesos, cobertura de malla, huesos que animan la tela y estados de movimiento. |
| Cadera/glúteos pellizcados o con poco volumen | Vesna mejoró; Lucy no quedó corregida. | Topología y pesos alrededor de pelvis/cadera; revisar en varias poses, no solo de frente. |
| Transparencia o interior visible | Se informó en Elegg. | Normales, caras duplicadas, material/alpha y orden de render; no hay una causa única registrada. |
| Proporciones delgadas o torso aplastado | Se observó en la adaptación de Meisho/Katya antes de ajustes posteriores. | Escala por eje, volumen de malla y pesos; no escalar solo en altura para compensar. |

Estas filas son pistas de diagnóstico, no diagnósticos confirmados para todos los modelos.

## Referencias técnicas

Estas referencias explican formatos/herramientas generales de la comunidad; no prueban qué versión o procedimiento exacto usó Hautwechsel:

- [XXMI Tools: importar un dump de personaje a Blender](https://wiki.divineskins.gg/en/docs/genshin-impact/models/import-into-blender)
- [XXMI Tools: importadores de dump, buffers y pose](https://wiki.divineskins.gg/en/docs/genshin-impact/tools/blender-add-on)
- [3DMigoto: repositorio y documentación del importador](https://github.com/rayshire/3dmigoto)
- [Frame Analysis y captura de buffers](https://leotorrez.github.io/modding/guides/hunting)
