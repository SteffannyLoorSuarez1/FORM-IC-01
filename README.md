# FORM-IC-01 - Investigación individual

## Tema

Arquitectura de microservicios: caso Zalando y el patrón Parallel Run.

## Objetivo

Analizar un caso real de migración hacia microservicios, identificando sus motivaciones, beneficios, dificultades y posibles aplicaciones al Proyecto Fin de Curso.

## Estructura del repositorio

- main.tex: documento principal.
- secciones/: contenido del informe.
- referencias/: bibliografía en formato BibTeX.
- investigacion/: notas de lectura y verificación de fuentes.
- evidencias/: capturas relacionadas con la investigación.

## Requisitos de compilación

- Distribución LaTeX (MiKTeX o TeX Live).
- pdfLaTeX.
- Biber.
- Paquetes babel, geometry, graphicx, booktabs,
  csquotes, biblatex e hyperref.

## Compilación

Ejecutar desde la raíz del repositorio:

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

El documento resultante se genera como main.pdf.