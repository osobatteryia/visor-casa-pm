# Visor 3D · Casa 2 pisos · P&M Constructora

Visor 3D interactivo de una casa de dos pisos diseñada por **P&M Constructora** (La Serena y Coquimbo, Chile). Sirve para revisar con el cliente el proyecto de ampliación a segundo piso: recorrerlo por dentro, probar opciones y descargar imágenes para renders.

## Qué se puede hacer

- **Orbitar o recorrer** la casa en primera persona, con lente ajustable y zoom.
- **Probar opciones del 2º piso**: moverlo de 5 en 5 cm, ver cómo cambia la rasante (DDU 148, referencial) y guardar, renombrar, exportar o importar cada opción en `.json`.
- **Ver cotas** en el modelo, que se actualizan al mover muros.
- **Ocultar elementos** (techumbre, puertas, ventanas, muros) y elegir terminaciones del balcón.
- **Guardar vistas para render** con luz de día o atardecer, y descargar PNG de 1536 × 1024 junto con un prompt de texto para generar renders con IA.
- Consultar el **set de planos** del proyecto.

## Versiones

| Ruta | Qué es |
|---|---|
| `/` (`index.html`) | Visor del proyecto con los planos de la propuesta. |
| `/real/` | Visor basado en el plano real de la casa (edificio de 5,10 × 9,61 m) con el 2º piso propuesto. |
| `/real/revision/` | Igual que `/real/`, pero en modo revisión: no lee ni guarda nada en la memoria del navegador, para mostrarlo sin cambios guardados. |

## Contenido

- `planos/` y `real/planos/`: láminas en PNG (plantas, muros, amoblado, fachadas, corte, escalera, puertas y ventanas) y el set completo en PDF.
- `iconos/` y `manifest.webmanifest`: se puede instalar como app en el celular (PWA).

## Cómo verlo

Es un sitio estático (incluye `.nojekyll` para GitHub Pages). Abre `index.html` desde un servidor web o publícalo en GitHub Pages.

## Tecnología

HTML y JavaScript con Three.js (módulos ES). Las medidas de rasante y normativa son referenciales y deben confirmarse con la Dirección de Obras Municipales.
