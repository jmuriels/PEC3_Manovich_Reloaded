# PEC3. Visionando el futuro con las gafas de Manovich
## Redescubriendo la hibridación

**Autor:** Javier Muriel Sánchez  
**Asignatura:** Cultura Digital (20.644)  
**Titulación:** Grado en Multimedia, Universitat Oberta de Catalunya (UOC)  
**Semestre:** 2026-1  
**Última actualización:** 12 de diciembre de 2026

> Documento en elaboración. Se publica para compartir avances y recibir comentarios. Los apartados pendientes están señalados expresamente.

## Índice

- [Planteamiento](#planteamiento)
- [Estado del trabajo](#estado-del-trabajo)
- [Caso 1. Polycam](#caso-1-polycam)
- [Caso 2. StageCraft](#caso-2-stagecraft)
- [Comparación y conclusiones comunes](#comparación-y-conclusiones-comunes)
- [Referencias iniciales](#referencias-iniciales)
- [Comentarios y colaboración](#comentarios-y-colaboración)
- [Uso de inteligencia artificial](#uso-de-inteligencia-artificial)
- [Licencia](#licencia)

## Planteamiento

El software transforma tanto las imágenes que producimos como las operaciones con las que trabajamos sobre ellas. Este ensayo analiza esa transformación mediante Polycam y StageCraft, con la representación del espacio y las decisiones audiovisuales como hilo conductor.

Para situar el análisis, conviene distinguir tres conceptos. En «Comparación entre apariencia y función», Manovich (2013, cap. 1) recoge la definición de **remediación** de Bolter y Grusin: la representación de un medio en otro. Al estudiar los medios informáticos, propone atender también a su funcionamiento: qué operaciones permiten realizar y cómo transforman prácticas anteriores.

En «Comparación entre hibridez y multimedia» (cap. 3), explica que una presentación **multimedia** puede reunir medios que conservan sus lenguajes y técnicas. En la **hibridación**, sus técnicas, interfaces y formas de representación se integran en una experiencia nueva y coherente. Una página con texto, fotografías y vídeos puede mantener separadas las operaciones de cada medio. Analizar una hibridación requiere explicar cómo interactúan y se reconfiguran. Estas perspectivas pueden solaparse: reconocer continuidades con medios anteriores o compartir varios formatos es compatible con estudiar esa integración.

El concepto de **remezclabilidad profunda** amplía este enfoque a la interacción entre técnicas, métodos de trabajo y formas de representación, además de los contenidos (Manovich, 2013, cap. 5, «Una remezclabilidad profunda»).

Polycam permite capturar un entorno físico y explorarlo después como modelo 3D texturado. StageCraft, aplicado a la primera temporada de *The Mandalorian*, conecta los entornos digitales con la cámara, la iluminación y los decorados del rodaje físico. Los casos permiten examinar cómo el software vincula la fotografía, el espacio 3D y la producción audiovisual, y cómo esa relación interviene en la exploración y construcción de la imagen.

El análisis combina dos pruebas propias de Polycam con documentación audiovisual y académica sobre StageCraft, atendiendo a las posibilidades y los límites de cada sistema.

## Estado del trabajo

| Parte | Estado |
|---|---|
| Elección de los casos | Publicada en el foro del aula |
| Polycam | Segundo borrador publicado con dos pruebas propias, cinco imágenes y referencias; pendiente de revisión final |
| StageCraft | Segundo borrador publicado con dos figuras (tres fotogramas), pies y textos alternativos; pendiente de revisión final |
| Introducción común | Publicada; distingue remediación, multimedia e hibridación y presenta la relación entre los casos |
| Comparación y conclusiones comunes | Segunda versión publicada como avance; pendiente de revisión final del conjunto |
| Referencias y declaración de IA | Actualizadas con los avances de ambos casos; registro de interacciones pendiente de completar |

## Caso 1. Polycam

**Estado:** segundo borrador publicado como avance; pendiente de revisión final del conjunto.

### Una captura que permite cambiar de punto de vista

Una fotografía convencional conserva el punto de vista de la toma. Polycam permite construir un modelo de un espacio u objeto y examinarlo desde otros ángulos. Analizo su captura LiDAR con iPad mediante dos pruebas personales: el salón y una silla. Me interesa cómo articula apariencia fotográfica, profundidad y geometría en una representación que se puede explorar y editar.

### Cómo se construye la representación

En este modo, el sensor LiDAR aporta profundidad y la cámara registra imágenes. El software construye una malla 3D, formada por vértices y caras, que se presenta con texturas. Polycam documenta la generación de esta malla ([s. f.-b](https://learn.poly.cam/hc/en-us/articles/36655587097620-How-to-Use-Space-Mode-with-LiDAR-enabled-devices)). Su ficha de exportación describe también mapas de profundidad y parámetros de cámara ([s. f.-a](https://learn.poly.cam/hc/en-us/articles/38276871185044-How-to-Extract-Raw-Data-and-What-Is-Included)). Estas fuentes permiten identificar tipos de datos del sistema; mis observaciones se centran en el modelo resultante.

### Dos pruebas personales

Primero intenté capturar el salón caminando alrededor de los muebles. Después recorté las zonas donde aparecían la cocina y los dormitorios. Me sorprendió poder examinar el espacio desde distintos puntos de vista. Algunas zonas quedaron incompletas y las patas de las sillas aparecían deformadas o aparentemente unidas, incluso al girar el modelo en Clay, sin texturas.

Realicé una segunda captura LiDAR de una silla y la aislé mediante un recorte posterior en Polycam. Guardé dos ángulos en Texture y Clay y una fotografía real de referencia. Aquí se distinguen las cuatro patas, aunque persisten irregularidades visibles, especialmente en el respaldo y algunos contornos bajo el asiento. Los protectores grises de las patas y las piezas de madera bajo el asiento pertenecen a la silla real.

### La hibridación de la representación

En «Comparación entre hibridez y multimedia», Manovich (2013, cap. 3) describe la integración de técnicas, interfaces y formas de representación en una experiencia nueva y coherente. Una galería de fotografías junto a un modelo 3D podría mantener ambos medios separados; en Polycam, la apariencia capturada forma parte de la superficie tridimensional que exploramos. La captura digitaliza el objeto, y la hibridación permite analizar cómo se reconfigura su representación.

Al girar el modelo, el visor calcula una nueva vista a partir de la geometría texturada. La apariencia registrada permanece vinculada a las superficies y se representa desde la posición de una cámara virtual. Así puedo examinar el objeto desde otros puntos de vista después de capturarlo. Justifico la hibridación por esa dependencia entre apariencia, geometría y operaciones.

En «Estrategias de hibridación» (cap. 3), Manovich contempla representaciones híbridas con técnicas de interacción ya existentes. Sitúo aquí el argumento principal de Polycam. Photosynth aparece en el libro como antecedente de reconstrucción espacial a partir de fotografías; Polycam permite estudiar esa relación mediante otro caso y un procedimiento LiDAR.

En «Una remezclabilidad profunda» (cap. 5), Manovich analiza la interacción entre técnicas y métodos de distintos medios. Aplico esta idea a Polycam: la captura fotográfica aporta la apariencia; la geometría condiciona cómo se muestra desde cada posición. La textura queda integrada en las operaciones espaciales del modelo, incluido su recorte. Esta relación entre técnicas sustenta una lectura complementaria a la clasificación como representación híbrida.

### Límites y decisiones

La comparación Texture/Clay de la figura 1 permite observar la apariencia texturada y las irregularidades de superficie. Las ondulaciones aparentes del respaldo se aprecian mejor en Clay, que también incorpora sombreado. Smrčková y colaboradores documentan modelos texturados reconocibles con limitaciones en detalles; en su estudio, las cadenas de un monumento no aparecían en el modelo Polycam LiDAR ([2024, apartado 3.2](https://www.mdpi.com/2075-5309/14/5/1279)). Es un contraste pertinente entre objetos y condiciones diferentes.

| Texture A | Clay A |
| --- | --- |
| ![Silla de la segunda prueba con la apariencia del tapizado, la madera y el suelo.](PEC3_Polycam_recursos/silla_textura_A.png) | ![Misma silla desde un ángulo comparable sin texturas, con irregularidades visibles especialmente en el respaldo.](PEC3_Polycam_recursos/silla_clay_A.png) |

*Figura 1. Segunda prueba: comparación cualitativa de Texture y Clay. Los encuadres y tamaños difieren; las vistas no permiten una superposición métrica. Capturas propias.*

![Fotografía lateral de la silla real que permite identificar sus elementos constructivos y los protectores de las patas.](PEC3_Polycam_recursos/silla_foto_referencia.jpg)

*Figura 2. Fotografía real de referencia, de autoría propia. Su vista lateral no reproduce exactamente los ángulos del modelo ni documenta de frente todo el respaldo. Copia de visualización del original HEIC.*

Segundo ángulo de apoyo: [Texture B](PEC3_Polycam_recursos/silla_textura_B.png) y [Clay B](PEC3_Polycam_recursos/silla_clay_B.png).

Mis pruebas son cualitativas: no he medido precisión ni determinado las causas de las irregularidades. Una zona negra en Clay tampoco demuestra un agujero. Las diferencias entre los dos escaneos no prueban que el recorte mejorase la reconstrucción. Recortar es una decisión de edición sobre qué conservar.

### Valoración personal

Como fotógrafo y editor de vídeo, me interesa la posibilidad de utilizar Polycam para explorar localizaciones y estudiar encuadres antes de grabar. Para ese uso, me bastaría un modelo reconocible del espacio, aunque tuviera algunas deformaciones. Poder examinarlo desde distintos puntos de vista me serviría como referencia para preparar el rodaje. De momento, considero Polycam una herramienta de experimentación.

Esta posibilidad conecta mi interés por la planificación audiovisual con la transformación analizada: la captura se convierte en una representación espacial que puedo seguir explorando. Su utilidad dependería de poder reconocer el espacio y estudiar esos encuadres a pesar de las irregularidades.

## Caso 2. StageCraft

**Estado:** segundo borrador con figuras y referencias, pendiente de revisión final del conjunto.

### Un escenario que forma parte de la imagen

En un rodaje, el escenario condiciona el encuadre y la iluminación. StageCraft permite trabajar con un espacio digital que interviene en esas decisiones durante la filmación. Su aplicación a la primera temporada de *The Mandalorian* ofrece un caso para analizar cómo la cinematografía, los gráficos 3D y las técnicas de iluminación se relacionan mediante software y transforman la producción audiovisual.

### Cómo funciona

StageCraft es la plataforma de producción virtual de ILM. En esta temporada, actores y decorados físicos compartían el plató con entornos digitales mostrados en pantallas LED. Unreal Engine intervenía en el renderizado en tiempo real, mientras el seguimiento de cámara permitía calcular la perspectiva correspondiente a su posición. Así se producía el paralaje: la variación aparente de las posiciones relativas de los elementos del entorno al cambiar el punto de vista. Las pantallas aportaban también luz y reflejos sobre actores, vestuario y objetos ([Grusby, 2020](https://www.ilm.com/groundbreaking-led-stage-production-technology-created-for-hit-lucasfilm-series-the-mandalorian/)).

### La hibridación de las técnicas

En «Comparación entre hibridez y multimedia», Manovich (2013, cap. 3) sitúa la hibridación en la reconfiguración de técnicas, interfaces y formas de representación que ofrece una experiencia coherente. Multimedia e hibridación pueden solaparse; reconocer esta última requiere explicar cómo se transforman y articulan las técnicas implicadas. En «Una remezclabilidad profunda» (cap. 5), el autor incluye también la combinación de métodos de trabajo y formas de expresión. Desde esta perspectiva, StageCraft puede analizarse a través de dos conexiones concretas.

La primera relaciona la cámara física con el espacio 3D. Su movimiento proporciona datos para actualizar la vista del entorno virtual y mantener la coherencia de la perspectiva desde el objetivo de rodaje. En el vídeo de ILM, el fragmento [3:38–3:47](https://www.youtube.com/watch?v=gUnxzVOs3rk&t=218s) muestra una cámara desplazándose sobre raíles y explica la aplicación de texturas fotográficas a la geometría 3D. Una operación cinematográfica queda vinculada al cálculo de una representación digital.

| En torno a 3:40 | En torno a 3:43 |
| --- | --- |
| ![Equipo de cámara sobre raíles a la derecha y monitor de rodaje en primer término.](PEC3_StageCraft_recursos/stagecraft_camara_0340.png) | ![Equipo en otra posición sobre los raíles y un encuadre diferente en el monitor de rodaje.](PEC3_StageCraft_recursos/stagecraft_camara_0343.png) |

*Figura 3. Cámara sobre raíles y monitor de rodaje en dos momentos de la secuencia, en torno a 3:40 y 3:43. Se aprecian cambios en la posición del equipo y en el encuadre mostrado en el monitor. Fotogramas de Industrial Light & Magic (2020). [Ver el fragmento 3:38–3:47](https://www.youtube.com/watch?v=gUnxzVOs3rk&t=218s).*

La segunda conexión afecta a la iluminación. En [3:23–3:35](https://www.youtube.com/watch?v=gUnxzVOs3rk&t=203s), se explica cómo la iluminación basada en imágenes, empleada en gráficos por ordenador, se aplica a un sujeto físico mediante las pantallas LED. El entorno representado adquiere una función material en el plató: contribuye a iluminar lo que la cámara registra. El espacio digital cumple así funciones conectadas: representa el escenario desde la cámara y contribuye a iluminar a quienes lo habitan físicamente. Dentro de las estrategias del capítulo 3, esta representación espacial híbrida articula el decorado físico con el entorno 3D para el rodaje. La remezclabilidad profunda permite explicar la conexión de sus técnicas y operaciones.

![Personajes y entorno de apariencia rocosa, con una segunda vista insertada en la esquina inferior izquierda.](PEC3_StageCraft_recursos/stagecraft_iluminacion_0329.png)

*Figura 4. Personajes y entorno, con una segunda vista insertada en la esquina inferior izquierda, en torno a 3:29. En esta secuencia, ILM explica la contribución de las pantallas LED a la iluminación de sujetos físicos. Fotograma de Industrial Light & Magic (2020). [Ver el fragmento 3:23–3:35](https://www.youtube.com/watch?v=gUnxzVOs3rk&t=203s).*

### Preparar antes para decidir durante

El cambio alcanza la organización del trabajo. Farris describe cómo los operadores podían modificar la escena, la iluminación y los efectos junto al equipo de dirección y fotografía ([Farris, 2020](https://www.unrealengine.com/blog/forging-new-paths-for-filmmakers-on-the-mandalorian)). El entorno digital se convierte así en un elemento sobre el que tomar decisiones durante el rodaje.

En su estudio general sobre producción virtual, [Swords y Willment (2024, pp. 1567–1568)](https://journals.sagepub.com/doi/pdf/10.1177/13548565241253903#page=11) describen el adelanto de decisiones y trabajo hacia la preproducción. Para nuestro caso, Holben documenta que los directores de fotografía elegían previamente cielos y condiciones de luz con el departamento de arte virtual, antes de que ILM preparara los entornos definitivos ([Holben, 2020](https://theasc.com/article/the-mandalorian/)). La capacidad de ajustar el resultado en plató se apoyaba en esa preparación compartida. Aquí sitúo otra dimensión de la remezclabilidad profunda: los métodos de diseño del entorno digital y de planificación cinematográfica se coordinan para construir una misma imagen.

### Posibilidades y límites

Los ajustes disponibles tenían condiciones. Parte de la iluminación, incluidas ciertas sombras, se había precalculado al preparar los entornos. Podían rotar el escenario y modificar intensidad o color, pero cambiar la altura del sol podía entrar en conflicto con las sombras ya calculadas. Además, las pantallas tenían dificultades para reproducir la luz solar directa sobre los sujetos, especialmente en planos generales; para determinadas escenas recurrieron a exteriores del estudio. También continuaron utilizando croma y composición posterior cuando era necesario ([Holben, 2020](https://theasc.com/article/the-mandalorian/)).

Estos límites ayudan a entender cómo las decisiones técnicas intervienen en las posibilidades creativas. El entorno permite trabajar durante la filmación sobre una representación preparada, con un margen concreto de modificación.

### Valoración personal

Como fotógrafo y editor de vídeo, me interesa poder ver y ajustar el resultado durante el rodaje, especialmente la relación entre el encuadre, el escenario y la iluminación. Esa posibilidad me parece útil para tomar decisiones viendo cómo afectan a la imagen. Al mismo tiempo, requiere preparar previamente los entornos y conocer sus posibilidades de modificación. Por eso, valoro el control visual que ofrece StageCraft junto con la planificación que exige: anticipar algunas decisiones puede facilitar otras durante la filmación.


## Comparación y conclusiones comunes

### Comparación

Los dos casos permiten relacionar la representación espacial con decisiones audiovisuales diferentes. El contraste se centra en las técnicas que se integran, las operaciones disponibles y las condiciones de cada sistema.

| Aspecto | Polycam, captura LiDAR con iPad | StageCraft, primera temporada de *The Mandalorian* |
| --- | --- | --- |
| Representación | Apariencia fotográfica vinculada a la geometría reconstruida de un espacio u objeto. | Entorno digital articulado con cámara, actores y decorados físicos. |
| Operaciones y decisiones | Explorar otros puntos de vista y recortar el modelo después de capturarlo. | Actualizar la perspectiva con la cámara y ajustar elementos del entorno y la iluminación durante el rodaje. |
| Énfasis del análisis | Representación híbrida: apariencia y geometría funcionan conjuntamente bajo operaciones espaciales. | Remezclabilidad profunda de técnicas y métodos de cinematografía, gráficos 3D e iluminación. |
| Condiciones y límites | Las formas reconocibles pueden presentar irregularidades; las pruebas propias no establecen precisión métrica. | Los ajustes dependen de entornos preparados y están condicionados por ciertas sombras precalculadas y por la dificultad para reproducir luz solar directa. |

### Conclusiones

Los dos casos muestran cómo el software transforma la relación entre representación espacial y decisiones audiovisuales. En Polycam, la apariencia capturada permanece vinculada a una geometría que puedo explorar y recortar. En StageCraft, la perspectiva del entorno digital se actualiza con el movimiento de la cámara y las pantallas contribuyen a iluminar lo que se filma. Estas conexiones permiten justificar la hibridación mediante la interacción entre técnicas, representaciones y métodos de trabajo (Manovich, 2013, caps. 3 y 5).

Las posibilidades de cada sistema dependen de cómo se construye y prepara la representación. Las irregularidades de Polycam obligan a valorar su utilidad para un propósito concreto; los ajustes de StageCraft se apoyan en decisiones y trabajo previos.

Como fotógrafo y editor de vídeo, valoro estas posibilidades a partir de las dos pruebas de Polycam y del estudio documental de StageCraft. Su utilidad para la creación audiovisual depende de las decisiones que permiten tomar y de comprender las condiciones de la representación sobre la que se trabaja.

## Referencias iniciales

- Farris, J. (2020, 20 de febrero). [*Forging new paths for filmmakers on “The Mandalorian”*](https://www.unrealengine.com/blog/forging-new-paths-for-filmmakers-on-the-mandalorian). Unreal Engine.
- Grusby, G. (2020, 20 de febrero). [*Groundbreaking LED stage production technology created for hit Lucasfilm series “The Mandalorian”*](https://www.ilm.com/groundbreaking-led-stage-production-technology-created-for-hit-lucasfilm-series-the-mandalorian/). Industrial Light & Magic.
- Holben, J. (2020, 6 de febrero). [*The Mandalorian: This Is the Way*](https://theasc.com/article/the-mandalorian/). American Cinematographer.
- Industrial Light & Magic. (2020, 20 de febrero). [*The Virtual Production of The Mandalorian Season One*](https://www.youtube.com/watch?v=gUnxzVOs3rk) [Vídeo]. YouTube.
- Manovich, L. (2013). *El software toma el mando* (Y. Garcia Porres, trad.). Editorial UOC. Edición digital consultada: capítulo 1, «Comparación entre apariencia y función»; capítulo 3, «Comparación entre hibridez y multimedia» y «Estrategias de hibridación»; capítulo 5, «Una remezclabilidad profunda».
- OpenAI. (s. f.-a). [*ChatGPT*](https://chatgpt.com/) [Herramienta de inteligencia artificial generativa]. Consultado el 12 de diciembre de 2026.
- OpenAI. (s. f.-b). [*Codex*](https://openai.com/codex/) [Asistente de inteligencia artificial]. Consultado el 12 de diciembre de 2026.
- Polycam. (s. f.-a). [*How to Extract Raw Data and What Is Included*](https://learn.poly.cam/hc/en-us/articles/38276871185044-How-to-Extract-Raw-Data-and-What-Is-Included). Polycam Help Center. Consultado el 12 de diciembre de 2026.
- Polycam. (s. f.-b). [*How to Use Space Mode with (LiDAR-enabled devices)*](https://learn.poly.cam/hc/en-us/articles/36655587097620-How-to-Use-Space-Mode-with-LiDAR-enabled-devices). Polycam Help Center. Consultado el 12 de diciembre de 2026.
- Smrčková, D., Chromčák, J., Ižvoltová, J., y Sásik, R. (2024). Usage of a Conventional Device with LiDAR Implementation for Mesh Model Creation. *Buildings, 14*(5), 1279. [doi:10.3390/buildings14051279](https://doi.org/10.3390/buildings14051279).
- Swords, J., y Willment, N. (2024). The emergence of virtual production – a research agenda. *Convergence: The International Journal of Research into New Media Technologies, 30*(5), 1557–1574. [https://doi.org/10.1177/13548565241253903](https://doi.org/10.1177/13548565241253903).

## Comentarios y colaboración

Las [Issues](https://github.com/jmuriels/PEC3_Manovich_Reloaded/issues) están disponibles para señalar dudas, proponer mejoras y comentar las fuentes o la argumentación. Se agradece indicar el apartado y explicar el motivo de la sugerencia. Las aportaciones que se incorporen al ensayo se reconocerán en el texto y en las referencias que correspondan.

## Uso de inteligencia artificial

Durante el desarrollo se ha utilizado [ChatGPT](https://chatgpt.com/) y [Codex](https://openai.com/codex/) (OpenAI, s. f.-a, s. f.-b) para localizar y contrastar documentación, explicar conceptos de Manovich, organizar el trabajo, elaborar y revisar borradores de ambos casos, examinar las capturas aportadas y preparar y publicar el repositorio. La ayuda ha incluido la redacción y revisión conceptual del texto.

Las dos pruebas de Polycam, los recortes de los modelos y la fotografía y capturas que las documentan fueron realizados por el estudiante. La elección de los casos y las valoraciones personales de Polycam y StageCraft han sido confirmadas por él.

Este documento continúa en revisión. El registro de interacciones se completará para reflejar las intervenciones efectivamente realizadas.

## Licencia

Los contenidos originales de este trabajo se comparten bajo la licencia [Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.es).

La licencia se aplica a los contenidos originales sobre los que el autor puede conceder estos permisos. Los materiales y recursos de terceros conservan sus propios derechos y licencias, y se identifican mediante las atribuciones y referencias correspondientes.

El texto de la licencia se encuentra en [LICENSE](LICENSE).
