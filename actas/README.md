# Acta Rápida

Aplicación de una sola página que convierte la transcripción de una reunión en línea en:

1. un acta formal (Helvetica, interlineado 1,5, texto justificado),
2. una lista de puntos clave,
3. los acuerdos adoptados, con responsable y plazo,
4. tareas editables con exportación a CSV o lista Markdown.

El acta se exporta a PDF (A4, Helvetica 10, interlineado 1,5, justificado), Word (.docx), Markdown y HTML, todo generado en el navegador.

## Origen de la transcripción

- Pegar texto copiado de Plaud, Microsoft Teams o Google Meet. Se reconocen los formatos habituales (`WEBVTT`, `[hh:mm:ss] Nombre:`, `Nombre  10:02 AM`, `Speaker 1  00:12:03`).
- Subir o arrastrar un archivo `.txt`, `.vtt` o `.srt`.
- Importar directamente una grabación desde el conector Plaud de claude.ai.

## Cómo funciona

La página se publica como artefacto en claude.ai y usa las capacidades del visor:

- `sample`: pide a Claude el acta en JSON con un esquema fijo. Transcripciones muy largas se analizan por tramos y después se redacta el acta a partir de las notas.
- `downloads`: guarda el acta en `.pdf` (jsPDF, Helvetica incorporada), `.docx` (paquete WordprocessingML construido con JSZip), `.md` o `.html`, y las tareas en `.csv`.
- `mcp`: conector `Plaud` (`list_files`, `get_transcript`) para importar grabaciones.

Abierta fuera de claude.ai, la página solo permite preparar y limpiar la transcripción.

El archivo `index.html` no lleva `<!doctype>` ni `<head>`: el publicador de artefactos añade ese esqueleto.
