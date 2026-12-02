# AGENTS.md — notas para futuros agentes

Contexto del repositorio de identidad visual del **IES Alfonso X el Sabio** (Murcia)
y de la submarca **IAX 190**. Recoge lo aprendido al construir el manual de marca,
para no volver a descubrirlo.

## Dónde vive el trabajo de IAX 190

- Manual maestro: `/Users/c/Desktop/IAX 190/Manual de marca IAX190.ai`
- Generador único: `/Users/c/Desktop/IAX 190/Herramientas/construir.py`
- Manual base: `.../Manual base/01..10-*.svg` y `.../preview/Manual-IAX190-base.pdf`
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
- Fuente **Moglan** en `~/Library/Fonts/Moglan.ttf` y en este repo; Montserrat en
  `Recursos de marca/`.
- La carpeta de OneDrive real **no lleva espacios** en el nombre:
  `OneDrive-InstitutodeEducaciónSecundariaAlfonsoXelSabio-...`. Las rutas que
  pega el usuario pueden llevar espacios o acentos descompuestos.

## Editar el manual

```bash
cd "/Users/c/Desktop/IAX 190/Herramientas"
python3 construir.py --solo-manual   # 10 páginas A4 + PDF unido
```

- No regenerar `Artes finales/` sin que se pida.
- Cada página es un SVG con capas (`data-name` + `inkscape:groupmode="layer"`).
- Los mockups textiles se recomponen con `Herramientas/mockups.py` (PSD → PNG con
  `sips`, teñido al azul de marca, inpaint del diseño antiguo y pegado de la marca
  blanca) y se embeben en base64 en `09-aplicaciones.svg`. Son cuatro: isologo
  punteado en sudadera (pecho) y camiseta (espalda), y logotipo 190(IAX) al pecho
  izquierdo en sudadera y camiseta frontal.
- Validar con `xmllint` y revisar las previews PNG antes de dar por cerrado.

## Publicación

- PDF temporal: `Submarcas/Marca 190IAX/Manual-IAX190-base-temporal.pdf`.
- Rama de trabajo: `submarcas/marca-190-versiones-isologo`; PR contra `master`.
- No escribir archivos que no se hayan pedido.
