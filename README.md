# 66 millones de años: el último vuelo
**Asignatura:** Taller de Diseño de Interfaces (2026) | Universidad Adolfo Ibáñez  
**Entrega:** Proyecto Final · Unidad 3: Interfaces Gráficas  
**Estudiante:** Martín Donoso  
**Profesor:** Jorge Forero  
**Concurso:** Chile Re-Descubre · Congreso Futuro (ACHIPEC, CRTIC)

- **Experiencia publicada:** https://martindonoso2005-cell.github.io/el-ultimo-vuelo/
- **Cápsula audiovisual (1 min, 16:9, MP4 H.264):** [ver video](video/capsula-el-ultimo-vuelo.mp4) · [verlo en el navegador](https://martindonoso2005-cell.github.io/el-ultimo-vuelo/video/capsula-el-ultimo-vuelo.mp4)
- **Guion técnico completo:** [GUION.md](GUION.md)

---

## Objetivos
- Crear una experiencia **WebXR inmersiva de 60 s** para el concurso Chile Re-Descubre sobre un hito científico chileno.
- Explicar de forma emocional y rigurosa que **las aves son dinosaurios** que sobrevivieron a la extinción.
- Hacer partícipe al espectador: **elige** al superviviente cuyo linaje sigue.
- Funcionar en computador, celular y visor VR, con audio espacial y sin archivos pesados.

## Público y contexto de uso
Público general y escolar del Congreso Futuro y del concurso Chile Re-Descubre, que ve la experiencia en su celular o en un visor VR en un stand. Dura un minuto, así que funciona en una fila de espera o en una visita breve. Se recomienda usar audífonos.

---

## Tema elegido
**Aves, los últimos dinosaurios** (hito del libro *Hecho en Chile. 50 ideas, descubrimientos e innovaciones*).

## Descripción conceptual
Experiencia inmersiva web de 60 segundos en 3D Low Poly, en primera persona y con audio espacial. El espectador viaja al final del Cretácico, presencia el impacto del asteroide de Chicxulub y la extinción masiva K-Pg, y **elige a uno de los tres pequeños dinosaurios emplumados que sobreviven**. A partir de esa elección ve evolucionar su linaje durante millones de años hasta llegar al presente, en Chile, donde lo reconoce convertido en un ave actual: un cóndor, un pingüino o un picaflor.

**Idea central:** las aves no son solo descendientes de los dinosaurios: son dinosaurios avianos que siguen vivos entre nosotros.

El relato se conecta con Chile a través de fósiles y especies locales: *Pelagornis chilensis* (Bahía Inglesa), pingüinos gigantes fósiles, titanosaurios de Atacama, araucarias que ya existían en el Mesozoico, y aves actuales como el cóndor andino, el flamenco chileno, el pingüino de Humboldt y el picaflor.

### Estructura narrativa (60 s)
| Tiempo | Escena |
|---|---|
| 0:00–0:10 | Un mundo lleno de vida: titanosaurios, pterosaurios, tiranosaurio y pequeños dinosaurios emplumados |
| 0:10–0:22 | El impacto: el asteroide cruza el cielo, impacta en Yucatán y el polvo cubre el planeta |
| 0:22–0:34 | El silencio y los supervivientes: el espectador elige a un aviano |
| 0:34–0:48 | El paso del tiempo: el ave elegida evoluciona y aparecen nuevos linajes |
| 0:48–1:00 | Los últimos dinosaurios: el presente en Chile y el mensaje final |

### Rigor divulgativo
Los datos científicos usados (impacto de Chicxulub hace unos 66 millones de años, asteroide de unos 10 km, desaparición de cerca del 75 % de las especies, pterosaurios que no eran dinosaurios, supervivencia de aves pequeñas y de dieta flexible) están detallados en la sección *Notas científicas* de [GUION.md](GUION.md).

## Instrucciones de uso e interacción
1. Abre la [experiencia publicada](https://martindonoso2005-cell.github.io/el-ultimo-vuelo/) y usa audífonos: el sonido es espacial.
2. Toca **Comenzar el viaje**.
3. Mira a tu alrededor en 360°:
   - **Computador:** arrastra con el mouse.
   - **Celular:** mueve el teléfono (giroscopio).
   - **Visor VR:** toca el botón de gafas VR.
4. Cuando caiga la ceniza, **elige a un superviviente**:
   - **Computador:** haz clic en el ave.
   - **Celular:** toca el ave.
   - **VR:** míralo fijamente 1,2 s (retícula) o apúntalo con el control y aprieta el gatillo.
   - Si no eliges, la historia continúa sola.
5. Al final, **Volver a vivirlo** reinicia la experiencia.

### Abrirla en local
WebXR necesita un servidor (no basta con doble clic en el HTML):
- **Windows:** doble clic en `iniciar.bat` (usa Python) y se abre `http://localhost:8765`.
- **Manual:** `python -m http.server 8765` dentro de esta carpeta.

## Proceso e iteraciones
1. **Guion técnico** segundo a segundo, con las notas científicas que lo respaldan ([GUION.md](GUION.md)).
2. **Escena y modelos Low Poly** hechos por código, para que la experiencia pese menos de 150 KB y cargue rápido en el celular.
3. **Voz en off descartada:** la primera versión tenía narración, pero se quitó para dejar el relato como texto en pantalla, que también se lee en VR y no depende del idioma ni del volumen.
4. **Dinosaurios más realistas** y un rayo de luz sobre los supervivientes, para que el espectador sepa dónde mirar al momento de elegir.
5. **Herramientas de producción:** `?t=` para saltar a un segundo y `?captura=1` para generar imágenes sin textos, usadas para la portada y la cápsula.

| | | |
|---|---|---|
| ![Cretácico](docs/escena-cretacico.jpg) | ![Impacto](docs/escena-impacto.jpg) | ![Presente en Chile](docs/escena-presente.jpg) |
| 0:06, un mundo lleno de vida | 0:17, el impacto | 0:52, el presente en Chile |

---

## Tecnologías empleadas
- **A-Frame 1.6** (arquitectura Entity-Component sobre Three.js) y **WebXR** para la escena 3D y el modo VR.
- **Interacción por mirada (gaze):** retícula con tiempo de fijación, además de clic, toque y controles VR.
- **Web Audio API** con panoramización **HRTF** para el audio espacial. Todo el sonido se genera por código, sin archivos de audio.
- **Modelos Low Poly procedurales** en JavaScript (terreno, montañas, árboles, dinosaurios y el "ave paramétrica" que evoluciona). No usa modelos externos y la escena pesa menos de 150 KB.
- **HTML, CSS y JavaScript**, publicado con **GitHub Pages**.

## Estructura del código
```
index.html          escena A-Frame, cámara, cursores y controles VR
css/estilo.css      pantallas de inicio y fin
js/lowpoly.js       modelos procedurales (terreno, montañas, árboles,
                    dinosaurios y el "ave paramétrica" que evoluciona)
js/sonido.js        audio espacial generado con Web Audio (sin archivos)
js/experiencia.js   línea de tiempo de 60 s, escenas, interacción y textos en pantalla
GUION.md            guion técnico segundo a segundo y notas científicas
iniciar.bat         servidor local en Windows
video/capsula-el-ultimo-vuelo.mp4   cápsula audiovisual de 60 s para el concurso
```

## Cápsula audiovisual
[Video de 60 s](video/capsula-el-ultimo-vuelo.mp4), horizontal 16:9 (1920×1080), MP4 H.264 con audio AAC. Está grabado desde la propia experiencia, con su imagen y su sonido espacial. Muestra el relato completo y la interacción: en el segundo 28 el espectador elige al superviviente que se convierte en cóndor andino.

## Para editar
- Saltar a un segundo: `index.html?t=34` (y `&auto=1` para que parta sola).
- Desde la consola: `UV.seek(50)` congela la escena en ese segundo.
- Textos en pantalla y sus tiempos: arreglo `LINEAS` en `js/experiencia.js`.
- Colores del cielo, la niebla y la luz por escena: objeto `ENV` en `js/experiencia.js`.
- Especies (proporciones y colores): objeto `SP` en `js/lowpoly.js`.

## Textos
No hay voz en off: el relato se lee en pantalla, como subtítulos dentro del campo visual (también visibles en VR). El sonido es solo ambiente, efectos y música.
