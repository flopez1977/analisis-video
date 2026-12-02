# Procedencia de cada plano y cómo rehacerlo

Referencia opcional para el informe. Úsala cuando el usuario pregunte **si un vídeo (o un
plano) está rodado, hecho con IA o hecho con código**, o **cómo se podría rehacer**. Para
un análisis normal no hace falta cargarla.

Todo lo de aquí se aplica **mirando los fotogramas en local**. Nada de este documento
justifica subir el vídeo a ningún servicio: si con los fotogramas no se puede decidir, se
dice «no se puede confirmar» y se da la pista que falta.

> Adaptado y traducido de `skills/rea-video/references/taxonomy.md`, `remake.md` y
> `audio.md` del proyecto [rea-video](https://github.com/JuneYaooo/rea-video) (commit
> `966fe40`, licencia Apache-2.0, © JuneYaooo). Cambios: traducción al español, recorte a lo
> que se puede juzgar mirando fotogramas, eliminación de las órdenes de su CLI, de la subida a
> modelos externos y de las recomendaciones de herramientas de pago y de su patrocinador.

---

## 1. Las 11 clases de plano

| Clase | Qué es | Pistas | Cómo se rehace |
|---|---|---|---|
| Rodado | Cámara o móvil real | Grano de sensor que cambia entre fotogramas, cámara en mano, 50/60 fps nativos, manos, texto y gente del fondo correctos, física creíble (tela, líquidos, choques) | Rodándolo (material del cliente) o aproximándolo con IA imagen→vídeo |
| Vídeo IA | Generado por un modelo de vídeo | Textura de foto sin grano de sensor, cámara que «flota» suave, dedos, texto u objetos que se deforman, bordes que «hierven», piel y luz demasiado perfectas, final que se congela | Generación con primer y último fotograma (protocolo KSPMN) |
| Avatar | Presentador digital | Plano fijo frontal, solo se mueven boca y cabeza, guiado por el audio | Voz sintética + avatar |
| 3D | Render 3D | Materiales limpios y estables, geometría que no se deforma, fondo que no está congelado píxel a píxel, sombras entre objetos | Blender/C4D, o IA aproximada |
| Código | Motion graphics hechos con código o plantilla | Muchas zonas planas, pocos colores, muchos bordes rectos, fondo congelado y solo se mueven elementos sueltos, sin textura de material (degradados suaves, colores planos saturados, brillos sobre fondo oscuro, campos de color de shader), partículas o líneas finas sobre negro | **HyperFrames** (ver tabla de la sección 5) |
| Captura de pantalla | Grabación o captura de una interfaz | Grandes zonas claras, mucho texto pequeño, poca saturación, botones e iconos, desplazamiento de página completa | Grabar la interfaz real (la pone el usuario) |
| Foto con movimiento | Una imagen fija con zoom o desplazamiento | Toda la imagen se mueve como un bloque rígido, sin nada que se mueva por dentro y sin rastro de 24 fps | Una imagen + zoom/desplazamiento con ffmpeg o HyperFrames |
| Imagen fija | Fotograma congelado | El 85 % o más de los fotogramas son idénticos | Una imagen |
| Animación 2D | Dibujos animados | Solo a ojo: trazo y colores planos estables, personajes con actuación, a menudo «a dos» (cambia cada dos fotogramas) | Hoja de personaje + primer y último fotograma; para boca y gestos exactos, After Effects / Live2D / Spine |
| Stop motion | Animación fotograma a fotograma con objetos reales | Solo a ojo: material real (plastilina, fieltro, papel), movimiento a saltitos, parpadeo ligero entre fotogramas, la misma luz sobre el mismo objeto | Rodarlo de verdad (cámara fija, unas 12 fotos por segundo); la IA solo lo imita |
| Película o serie | Fragmento de cine, TV o serie | Solo a ojo: actores o series reconocibles, iluminación profesional, plano/contraplano con varias cámaras, muchos figurantes y decorados, logo de cadena o de plataforma, imagen panorámica metida entre bandas negras | Buscar el original (**los derechos son de la productora: para uso comercial hace falta licencia**), o rodar algo equivalente |

Reglas:
- **Rodado** solo vale para lo que grabó el autor o el cliente. Lo que sale de una película o
  serie es siempre **Película o serie**, aunque parezca rodado.
- Animación 2D, stop motion y película o serie solo se deciden mirando. Si hay dudas, se
  marcan «por confirmar».

## 2. Retoques con IA sobre material rodado

Si la base es rodada (o stop motion), se mira además si la han retocado con IA:

| Retoque | Qué buscar |
|---|---|
| Cambio de cara | Borde de la cara y nacimiento del pelo que parpadean, tono o luz de la cara distintos del cuello, rasgos que se desplazan de perfil |
| Doblaje labial / cambio de texto | Boca y mandíbula que no acompañan, dientes borrosos, la zona de la boca con otra calidad de imagen |
| Restilizado completo | Movimiento de persona real pero imagen de anime, óleo o plastilina, con textura que «nada» entre fotogramas |
| Cambio de ropa | Textura de la ropa que parpadea, borrosa donde toca los brazos |
| Cambio de fondo | Halo o dientes de sierra en el pelo, luz de la persona y del fondo en direcciones distintas, perspectiva del fondo incorrecta |
| Añadir o quitar objetos | Bordes del objeto que parpadean, sombras que faltan |
| Retoque de belleza | Piel demasiado lisa, líneas rectas del fondo que se curvan junto a la cara |

## 3. Pistas rápidas

| Lo que ves | Apunta a |
|---|---|
| Fotogramas idénticos de principio a fin | Imagen fija; si es una tarjeta plana, código |
| Toda la imagen se escala o desplaza como un bloque, sin nada que se mueva dentro | Foto con movimiento |
| Mucho color plano, pocos colores, bordes rectos; fondo quieto y solo se mueven elementos | Código (motion graphics) |
| Fotogramas repetidos cada 4-6 (24 fps pasados a 30) | Origen a 24 fps: IA, 3D o cine. No es un móvil grabando en nativo |
| Vídeo vertical con una franja panorámica entre bandas negras, título arriba y comentario abajo | Formato de «resumen de película» → probablemente película o serie (los cortos de IA «de cine» también ponen bandas: mirar) |
| «Año · «Título»», logo de cadena o marca de agua de plataforma, o cortes rápidos de piezas con color distinto | Montaje de película o serie |
| 50/60 fps nativos sin repeticiones | Casi siempre rodado con móvil o cámara |
| Grano visible que cambia y cámara en mano | Rodado |
| Casi sin color, con un puñado de colores, plano | Animación de interfaz o documento (código), no 3D |
| Sobre negro, todo lo claro son puntitos o líneas finas | Partículas, nube de puntos o malla de alambre (código) |
| Casi sin textura fina: degradados, colores planos saturados, brillos | Degradado, vectores o shader (código), no 3D, aunque se mueva todo |
| Panel claro lleno de letra pequeña | Captura de interfaz incrustada → material real |
| Zona grande casi negra pero con grano, y con caras | Rodado de noche o con poca luz |
| Cara que ocupa más del 6 % del encuadre todo el plano, hablando | Primer plano rodado o avatar |
| Marcador HUD de videojuego (barra de vida, minimapa, mira, cifras de daño) | Grabación de juego (captura de pantalla), no 3D. Cinemáticas sin HUD = 3D |

## 4. Parejas que se confunden

**Rodado frente a IA.** Es la pareja más difícil y **no se resuelve solo con medidas**: hay
que mirar. Rodado: grano que cambia, manos, texto y gente del fondo correctos, física
correcta. IA: piel y luz demasiado perfectas, gente o texto del fondo ilegibles, bordes que
hierven, movimientos lentos que flotan, final congelado.

**3D «de dibujos» hecho con IA frente a 3D de verdad.** El 3D real mantiene geometría y
material estables, el pelo y la tela se mueven con física, puede repetirse en bucle exacto.
La IA deforma ligeramente el objeto dentro del plano y la textura parpadea. Muchas cuentas de
«3D de dibujos» son IA: sin una etiqueta, solo se puede decir «tiende a».

**Partículas sobre negro frente a 3D, IA o noche.** Las partículas forman figuras (órganos,
cuerpos, planetas, moléculas) con miles de puntos o líneas sin superficie continua, a menudo
con rótulo de capítulo, flechas de anotación y números que cuentan. Al describirlas hay que
decir **qué forma dibujan, de qué color, cómo se mueven y dónde están los rótulos**: «fondo
de partículas» no sirve para rehacer nada.

**Degradados y brillos de código frente a 3D.** El código no tiene textura fina: degradados,
manchas de luz, tarjetas de cristal esmerilado, letras de neón, tarjetas que giran en 3D con
CSS, fractales. El 3D tiene textura de material (tela, madera, metal) y sombras entre
objetos. Un póster plano con grano de película añadido sigue siendo código.

**Código frente a captura.** Código: letra grande, colores de marca, vector nítido,
elementos que entran animados. Captura: fondo claro, letra pequeña y densa, botones e iconos
de interfaz, a menudo escalada o desplazada entera. Si una plantilla lleva una captura dentro,
la base es código y la captura se apunta aparte como material real.

**Foto con movimiento frente a zoom lento de IA.** La foto con movimiento cambia en cada
fotograma, sin el patrón de repeticiones de 24 fps. El zoom de IA sí lo tiene, y el sujeto
suele moverse un poco (respira, parpadea).

**Animación 2D frente a motion graphics de código frente a IA con aspecto de dibujo.** 2D:
hay personajes y actuación, trazo estable, a menudo «a dos». Código: textos, formas y UI que
entran con suavizado, sin personajes que actúen. IA: el trazo se mueve entre fotogramas, los
detalles se deforman.

**Stop motion frente a IA frente a rodado.** El stop motion mueve el mismo objeto real con
luz constante y saltitos, y tiene huellas y pelusas en el material. La IA que imita stop
motion cambia el propio material entre fotogramas (la plastilina «se desliza») y no tiene ese
ritmo a saltos real.

**Película o serie frente a «microdrama» con IA frente a rodado propio.** Película: actores
reconocibles, iluminación de rodaje, muchos figurantes, texto legible en carteles y pantallas,
logos de cadena. Microdrama de IA: caras demasiado perfectas, personajes que se parecen entre
sí, manos, dientes y texto mal, fondo con poca gente y borroso, planos de 5-10 s de una sola
persona. Los avisos tipo «efectos de la película» aparecen también en vídeos de IA: no son
prueba. Rodado propio: el autor o el cliente en cámara, móvil o equipo pequeño, sin decorados.

**Cómic animado.** Viñetas fijas solo con zoom y desplazamiento → foto con movimiento.
Viñetas con parpadeos, pelo o boca animados → animación 2D. Trazo que se mueve y detalles que
se deforman → IA.

## 5. Cómo rehacer, plano a plano

Principios (estos son los que importan):

1. **Primero se dice el tipo de vídeo** (presentador a cámara, producto en mesa, corto de IA,
   montaje al ritmo de la música…), y luego los pasos en el orden en que se produce ese tipo.
2. **Solo se escriben datos medidos en este vídeo** (encuadre, luz, ritmo de corte, estilo de
   subtítulos, de dónde sale el sonido). Nada de cifras «de experiencia» que no salgan de aquí.
3. **El rotulado va aparte.** Subtítulos, textos decorados y pegatinas no se meten en la
   generación: el modelo solo genera la imagen limpia y el rotulado se pone al final encima.
   Así el texto no sale borroso y cambiar el texto no obliga a regenerar.
4. **La actuación se describe con lo que se ve.** En los prompts van gestos y expresiones
   concretos («frunce el ceño y aparta la mirada»), no etiquetas como «triste», y sin
   exagerarlos. Si el plano tiene diálogo, primero se hace la voz con su entonación y la
   imagen sigue a la voz.
5. **Planos de IA seguidos, en una sola generación** cuando se pueda: cada generación por
   separado es otra ocasión de que el personaje cambie de cara.
6. **Sonido en tres pistas**: voz (con la entonación de cada frase), música (tempo, tonalidad
   y estado de ánimo) y efectos (en sus momentos exactos).

Por clase de plano:

| Clase | Ruta en casa |
|---|---|
| IA | Protocolo KSPMN (`~/Claude/imagen-video-top/`), con coste aprobado antes de generar |
| Foto con movimiento / imagen fija | Una imagen y el movimiento medido (ffmpeg o HyperFrames) |
| Código | HyperFrames, con cortes y transiciones según el ritmo medido y el maquetado y la paleta del original. Partículas → Three.js; campos de color → GLSL; degradados → CSS blur; gráficos → SVG/D3 |
| Baile o acción | Usar el original como vídeo de referencia del movimiento, no primer y último fotograma |
| Material real (rodado, capturas) | Lista de lo que tiene que aportar el cliente |
| Película o serie | Licencia del original o rodaje propio equivalente. Nunca se reutiliza sin licencia |

## 6. Sonido: ¿generado con IA o de librería?

Lo que se puede decir **escuchando** (con `oido-musical` para separar voz y música en local):

| Tipo de vídeo | Voz | Música | Efectos |
|---|---|---|---|
| Videoclip (todo el vídeo es una canción cantada) | La de la canción | Sobre todo **IA** (Suno y similares) | Librería |
| Vídeo IA con sonido nativo | Del modelo de vídeo | Música añadida | Del modelo de vídeo |
| Rodado | Directo o doblaje real | Música de librería | Directo |
| Narrador o presentador + música de fondo | Voz sintética o locutor | **Tiende** a librería (por confirmar) | Librería |
| Solo música | — | Librería | Librería |

Pistas:
- **Cantar o hablar**: cantar sostiene notas (más de 160 ms en un mismo tono) y repite el
  estribillo; una locución no.
- Si **la letra habla del producto, del personaje o de la historia del vídeo**, es casi
  seguro una canción hecha a medida con IA.
- Si **el ruido de fondo salta justo en cada corte**, el sonido va pegado a cada clip: es
  sonido nativo del modelo de vídeo o sonido directo.
- Música **cortada en seco a volumen completo** al final → tema de librería recortado.
- IA cantada: dicción borrosa, agudos metálicos, letra pegada a la imagen. Instrumental de
  IA: estructura que no cambia, final brusco o bucle empalmado.

**Trampa que hay que avisar siempre:** los vídeos hechos con flujos de IA usan mucho música de
Suno incluso para un fondo normal, y a oído no se distingue del instrumental de librería. Por
eso «música de fondo = librería» se escribe siempre como **«tiende a librería, por
confirmar»**, con cómo confirmarlo: la etiqueta de música de la publicación original
(TikTok/Instagram) o un reconocedor de canciones (si lo encuentra, es un tema existente; si no
lo encuentra, no demuestra que sea IA).

Si la música es una canción conocida, el plan para rehacerlo dice **«necesita licencia o
sustituir»**.
