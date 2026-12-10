# EV-PRAC-02 — Evaluación parcial de las unidades I y II

**Asignatura:** Ingeniería de Requerimientos (ISR-401)  
**Estudiante:** Robinson Jean Pierre  
**Paralelo:** B  
**Fecha:** 09/12/2026

## Contenido del repositorio

- `EV-PRAC-02/main.tex`: transcripción fiel de la prueba práctica escrita.
- `EV-PRAC-02/main.pdf`: PDF generado desde `main.tex`.
- `EV-PRAC-02/evidencias/`: fotografías de las hojas originales tomadas antes de entregar.

## Compilación

**Requisito:** MiKTeX / TeX Live con `pdflatex` instalado.

**Archivo principal:** `EV-PRAC-02/main.tex`

**Comando (desde la carpeta `EV-PRAC-02`):**

```bash
pdflatex -interaction=nonstopmode main.tex
```

Se puede ejecutar una segunda vez para asegurar que el documento quede estable:

```bash
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

**Dependencias LaTeX usadas:** `inputenc`, `fontenc`, `babel` (spanish), `geometry`, `longtable`, `booktabs`, `array`, `pdflscape`, `multirow`, `amsmath`.

El PDF incluido (`EV-PRAC-02/main.pdf`) fue generado con ese mismo comando.
