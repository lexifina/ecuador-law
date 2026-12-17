# Estructura

`leyes/<anio>/<slug>/`, `decretos/`, `acuerdos/`, `resoluciones/`, `reglamentos/`, `ordenanzas/`, `normas/`: una carpeta por norma, un archivo por articulo (`art-NNN.md`), `preambulo.md`, `disposiciones.md`; `texto.md` cuando el texto no esta dividido en articulos. El anio es el de la publicacion en el Registro Oficial. Maximo 1.000 entradas por carpeta.

`constitucion/`: la Constitucion, un archivo por articulo. El Codigo Civil, el COIP y cinco leyes organicas con historial de versiones estan en `leyes/<anio>/` con su nombre corto: `leyes/2005/codigo-civil/`, `leyes/2014/coip/`, `leyes/2023/lotaip/`, `leyes/2023/ley-transformacion-digital/`, `leyes/2025/ley-inteligencia/`, `leyes/2025/ley-personas-discapacidad/`, `leyes/2025/ley-competencia-desleal/`. Estaban en la raiz hasta el 17 de diciembre de 2026, cuando pasaron a `leyes/` en un commit de solo renombres (`Kind: documentation`); los commits anteriores las tienen en su ruta antigua. `data/paths.json` asigna a cada carpeta antigua su carpeta actual, y `tools/on.py` (y `tools/vigente_el.py`) leen una norma por cualquiera de los dos nombres (`python tools/vigente_el.py 2020-01-01 coip 140`).

Fecha de cada commit: mediodia (America/Guayaquil) del dia de entrada en vigor: la publicacion en el Registro Oficial (Codigo Civil art. 6) salvo que el propio texto fije otra; si el texto difiere su vigencia o no hay fecha fiable, la norma se retiene. Nunca la fecha de descarga.

Fuentes: Asamblea Nacional (leyes aprobadas, edicion del Registro Oficial); FAOLEX (copia secundaria, etiquetada `Source-status`). No se incluyen medidas individuales (nombramientos, delegaciones, condecoraciones). Las firmas con nombres se omiten.
