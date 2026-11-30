# FORM-IC-01 - Investigación individual

## Tema

Arquitectura de microservicios: caso Zalando y el patrón Parallel Run.

## Objetivo

Analizar un caso real de migración hacia microservicios, identificando sus motivaciones, beneficios, dificultades y posibles aplicaciones al Proyecto Fin de Curso.

## Estructura del repositorio

- main.tex: documento principal.
- `main.pdf`: informe compilado.
- secciones/: contenido del informe.
- referencias/: bibliografía en formato BibTeX.
- investigacion/: notas de lectura y verificación de fuentes.
- evidencias/: capturas relacionadas con la investigación.

## Requisitos de compilación

- Distribución LaTeX (MiKTeX o TeX Live).
- pdfLaTeX.
- Biber.
- Paquetes LaTeX: inputenc, fontenc, babel (español),geometry, graphicx, booktabs, csquotes, biblatex, biblatex-ieee e hyperref.


## Compilación

Ejecutar desde la raíz del repositorio:

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

El documento resultante se genera como main.pdf.
La compilación se realizó en Windows 11 utilizando MiKTeX, pdfLaTeX y Biber. Las referencias bibliográficas se presentan en estilo IEEE.