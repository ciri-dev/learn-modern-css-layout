# Learn Modern CSS Layout

**Learn Modern CSS Layout** es una guía práctica y visual para aprender las técnicas de CSS moderno utilizadas en diseños web actuales. Cada concepto se explica en una página breve, con ejemplos editables y una vista previa en tiempo real.

El proyecto está escrito únicamente con HTML, CSS y JavaScript. No utiliza frameworks, compiladores ni dependencias externas.

## Características

- Conceptos cortos organizados por tema.
- Demostraciones interactivas que permiten editar CSS y ver el resultado al instante.
- Indicadores de compatibilidad mediante el símbolo de Baseline.
- Navegación entre las páginas de forma secuencial.
- Diseño adaptable con tema claro y oscuro.
- Código accesible y compatible con tecnologías modernas del navegador.
- Una sola hoja de estilos compartida entre todo el sitio.

## Contenido

### Fundamentos

- [Cascada, especificidad y herencia](temas/cascada.html)
- [Selectores modernos](temas/selectores-modernos.html)
- [Unidades modernas](temas/unidades-modernas.html)
- [Box model y box-sizing](temas/box-model.html)
- [Flujo normal y display](temas/flujo-normal.html)
- [Propiedades lógicas](temas/propiedades-logicas.html)

### Layout

- [Centrar elementos](temas/centrar-elementos.html)
- [Position](temas/position.html)
- [Flexbox](temas/flexbox.html)
- [Flexbox: patrones y gap](temas/flexbox-patrones.html)
- [CSS Grid](temas/grid.html)
- [Grid avanzado](temas/grid-avanzado.html)
- [Flexbox o Grid](temas/flexbox-vs-grid.html)
- [Aspect ratio y object-fit](temas/aspect-ratio.html)

### Responsive

- [Mobile first y viewport](temas/mobile-first.html)
- [Media queries](temas/media-queries.html)
- [Tipografía fluida con clamp()](temas/tipografia-fluida.html)
- [Container queries](temas/container-queries.html)
- [Preferencias del usuario](temas/preferencias-del-usuario.html)

### Organización

- [Variables CSS y theming](temas/variables-css.html)
- [Nesting nativo](temas/nesting.html)
- [Cascade layers](temas/cascade-layers.html)
- [BEM, utilidades y módulos](temas/metodologias.html)

### Extras

- [Transiciones y animaciones](temas/transiciones-animaciones.html)
- [View transitions y scroll](temas/view-transitions.html)
- [Accesibilidad en CSS](temas/accesibilidad.html)
- [Frameworks CSS](temas/frameworks.html)


## Cómo están hechas las demos

Cada página del directorio `temas/` incluye un bloque con una demostración. El contenido de la caja de texto se utiliza como CSS dentro de un `iframe`, por lo que los cambios aparecen de inmediato sin modificar el archivo original.

El proyecto usa también varias características modernas de CSS, entre ellas:

- Cascade layers con `@layer`.
- CSS nesting.
- Propiedades lógicas.
- `clamp()`, unidades de viewport y unidades de contenedor.
- `light-dark()` y `color-scheme`.
- Grid flexible con `minmax()`, `repeat()` y `auto-fit`.
- `container-type` y container queries.
- Preferencias de movimiento reducido y tema oscuro.

## Estructura del proyecto

```text
.
├── assets/          # Iconos e imágenes
├── css/
│   └── style.css    # Estilos compartidos y diseño del sitio
├── temas/           # Páginas de aprendizaje
├── index.html       # Portada y tabla de contenido
└── README.md
```

## Recursos y créditos

Este proyecto está inspirado en [Learn Layout](https://learnlayout.com/) y ha sido actualizado para enseñar CSS moderno.

Las explicaciones enlazan recursos adicionales de MDN en los temas correspondientes.

## Contribuciones

Las contribuciones son bienvenidas. Puedes proponer correcciones, mejoras en las explicaciones, nuevas demos o temas adicionales mediante una [issue](https://github.com/ciri-dev/learn-modern-css-layout/issues) o un pull request.
