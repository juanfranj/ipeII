# IPE II · Centro de Estudio

Aplicación web de repaso y examen para la asignatura **Itinerario Personal para la Empleabilidad II** (FP Online, curso 2025–26).

🔗 **[Abrir en GitHub Pages](https://juanfranj80.github.io/IPE-II/)**

---

## Contenido

**640+ preguntas tipo test** organizadas en dos parciales:

### Primer Parcial — Temas 1–10
Mercado de trabajo, técnicas de selección, autoorientación profesional, marca personal, habilidades sociales, comunicación, gestión del tiempo, cultura emprendedora, innovación social y emprendimiento.

### Segundo Parcial — Temas 8–15
Espíritu emprendedor y formas jurídicas, sostenibilidad y transformación digital, innovación y gestión del conocimiento, la idea emprendedora, el plan de empresa, estrategias de marketing, inversión y financiación, estructura económico-financiera. Incluye el **Examen Final IPE II** (Temas 11–15).

---

## Modos de estudio

**Repaso por temas**
- Resumen del tema (iframe con HTML)
- Preguntas con feedback inmediato al responder
- Explicación de cada respuesta
- Contador de aciertos y fallos

**Examen simulado**
- Configura los temas y el número de preguntas
- Navegación libre entre preguntas
- Entrega y corrección automática
- Nota sobre 10 con revisión detallada

---

## Estructura del proyecto

```
├── index.html                  # Página de inicio
├── quiz-ipe2.html              # Primer parcial (Temas 1–10, 300 preguntas)
├── quiz-segundo-parcial.html   # Segundo parcial (Temas 8–15, 340 preguntas)
├── temas/
│   ├── Tema 1/resumen-tema1.html
│   ├── ...
│   └── Tema 15/resumen-tema15.html
└── Preguntas/
    ├── tema8-preguntas.md
    ├── tema9-preguntas.md
    ├── tema10-preguntas.md
    ├── tema11_preguntas.json
    ├── tema12_preguntas.json
    ├── tema13_preguntas.json
    ├── tema14_preguntas.json
    └── tema15_preguntas.json
```

---

## Tecnología

HTML, CSS y JavaScript puros — sin dependencias ni frameworks. Funciona directamente en el navegador sin servidor.
