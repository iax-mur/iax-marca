# AGENTS.md — notas para futuros agentes

Contexto del repositorio de identidad visual del **IES Alfonso X el Sabio** (Murcia)
y de la submarca **IAX 190**. Recoge lo aprendido al construir el manual de marca,
para no volver a descubrirlo.

## Dónde vive el trabajo de IAX 190

- Manual maestro: `/Users/c/Desktop/IAX 190/Manual de marca IAX190.ai`
- Generador único: `/Users/c/Desktop/IAX 190/Herramientas/construir.py`
- Manual base: `.../Manual base/01..11-*.svg` y `.../preview/Manual-IAX190-base.pdf`
- Documentación del proyecto: `README.md`, `01-analisis-del-archivo-ai.md`,
  `02-flujo-de-trabajo.md`, `03-artes-finales.md`, `04-manual-base.md`
- En este repo: `Submarcas/Marca 190IAX/` con las versiones del isologo, el
  logotipo, la tipografía Moglan y el PDF temporal del manual.

## Hechos que ahorran tiempo

- **El `.ai` es un PDF 1.6 con capas OCG**. Se lee con **PyMuPDF**
  (`get_ocgs()`, `get_drawings()`, `get_text("dict")`); no hace falta Illustrator
  para extraer vectores.
- **El desvanecido del «0» no es un degradado de trazo**: es una máscara radial
  del color del fondo (centro en el escudo, radio 141 pt). En SVG con fondo se
  reproduce con un `radialGradient`; en versión transparente, con `<mask>` de
  luminancia.
- **Rasterizar con librsvg (`rsvg-convert`)**. `cairosvg` no aplica bien esa
  máscara y produce artefactos.
- **No hay Photoshop instalado** (solo Illustrator 2025). Los PSD se convierten a
  PNG plano con `sips`; los *smart objects* no se pueden sustituir por script.
- El `.ai` tiene **9 mesas**: 1 rótulo de TV (1920×1080), 2 logotipos A4 y 6
  rótulos 16:9. El «PDF compatible» solo guarda las mesas: el contenido fuera de
  mesa no aparece en el stream.
- Los rótulos del manual se dibujan **en coordenadas de su mesa**, con marco de
  recorte 16:9 exacto; el rótulo de TV va abajo con margen.
- **Puente JSX**: `osascript` con `tell application id "com.adobe.illustrator"`.
  Usar `UserInteractionLevel.DONTDISPLAYALERTS` y evitar `saveAs` / `exportFile`
  (abren diálogos aunque estén suprimidos). Volcar geometría sin guardar.
- **Terminología**: **isologo** = «190» + escudo (versión principal, desde 4 cm de
  alto); **logotipo** = «190(IAX)» (versión pequeña, desde 2 cm). No confundirlos.
- El logotipo usa los **trazos reales del «190»** y compone «(IAX)» con Moglan y
  trazos finos de ras a ras del alto.
- **En textil la impresión es a una tinta blanca**: el isologo va blanco entero y
  con el «0» **punteado** (`isologo_punteado()` en `construir.py`); el degradado
  no es serigrafiable ni sublimable. Las prendas de los mockups van teñidas al
  azul de marca `#002028`.
- **Tres composiciones del isologo** (ver `construir.py`, `COMPOSICIONES`):
  **original** (degradado radial + escudo del `.ai`, escudo +0), **general**
  (mismo degradado, escudo **+0.6 u**) y **para vinilado y serigrafía** (trama de
  puntos, escudo **+1.1 u**). El engrosado se aplica solo al escudo (`path()` con
  `stroke` del mismo color y uniones redondas); los trazos finos del escudo miden
  0.5–1.5 u, por eso +0.6 ya se nota. Se exportan con
  `python3 construir.py --composiciones DIR`.
- **Receta de la trama (V2 aprobada, no cambiar sin pedirlo)**: retícula hexagonal
  de paso **4.4 pt**; origen `x0=294.16`, `y0=333.9077`, filas cada
  `4.4*√3/2=3.8103`, filas alternas desplazadas 2.2; se recorre solo
  `x ∈ [CLIP.x0, bbox del «0».x1 + paso/2]`, `y ≤ bbox del «0».y1`. Tonos:
  `d = distancia a (439.1869, 420.9989)`; solo se dibuja si `d < 141`; radio
  `4.4 * 0.70 * clamp((d-94)/(141-94))^0.42`. En la máscara, el círculo negro va
  a `141 − 0.55*4.4 = 138.58` para que el primer anillo de puntos solape el trazo
  macizo y no quede muesca. El corte es circular y concéntrico con el escudo (no
  recto): es lo que hace que el «0» no parezca una «C».
- Fuente **Moglan** en `~/Library/Fonts/Moglan.ttf` y en este repo; Montserrat en
  `Recursos de marca/`.
- La carpeta de OneDrive real **no lleva espacios** en el nombre:
  `OneDrive-InstitutodeEducaciónSecundariaAlfonsoXelSabio-...`. Las rutas que
  pega el usuario pueden llevar espacios o acentos descompuestos.

## Editar el manual

```bash
cd "/Users/c/Desktop/IAX 190/Herramientas"
python3 construir.py --solo-manual   # 11 páginas A4 + PDF unido
```

- No regenerar `Artes finales/` sin que se pida.
- Cada página es un SVG con capas (`data-name` + `inkscape:groupmode="layer"`).
- Los mockups textiles se recomponen con `Herramientas/mockups.py` (PSD → PNG con
  `sips`, teñido al azul de marca, inpaint del diseño antiguo y pegado de la marca
  blanca) y se embeben en base64 en `10-aplicaciones.svg`. Son cuatro: isologo
  punteado en sudadera (pecho) y camiseta (espalda), y logotipo 190(IAX) al pecho
  izquierdo en sudadera y camiseta frontal. Los PSD se reducen antes a 1600 px
  con `sips -Z 1600` (4000×4000 la sudadera, 2400×1800 las camisetas) porque las
  coordenadas de las máscaras están ajustadas a esa medida.
- Validar con `xmllint` y revisar las previews PNG antes de dar por cerrado.

## Publicación

- PDF temporal: `Submarcas/Marca 190IAX/Manual-IAX190-base-temporal.pdf`.
- Rama de trabajo: `submarcas/marca-190-versiones-isologo`; PR contra `master`.
- No escribir archivos que no se hayan pedido.
