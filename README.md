# KeyPiano — Piano Práctica (Versión Web)

Versión web de **Piano Práctica**, idéntica a la aplicación de escritorio, construida con HTML, CSS y Web Audio API sin dependencias externas.

## Funciones

- **49 teclas (C2 – C6)** con samples reales de piano de cola incluidos en `samples.js` y 4 modos de sintetizador (`triangle`, `sine`, `square`, `sawtooth`).
- **Teclas mapeables** desde el modo mapear (con **Supr** para quitar y **Esc** para cancelar).
- **Soporte para ratón, teclado y pantalla táctil** (incluido deslizamiento / glissando).
- **Pedal de sustain** (botón en la barra superior, interruptor en herramientas o tecla **Espacio** si no está mapeada).
- **Controles de mezcla**: volumen, desvanecimiento (release) y reverb de sala.
- **Visualizador en canvas**: haces flotantes, aura y partículas.
- **Temas y notación**: tema oscuro/claro y notación `C · D · E` o `Do · Re · Mi`.
- **Presets y copias de seguridad**: guardado automático en `localStorage`, presets nombrados y exportar/importar JSON.

## Mapeo por defecto

| Tecla | Nota |
|---|---|
| `A` `W` `S` `E` `D` `F` `T` `G` `Y` `H` `U` `J` | C4 – B4 |
| `K` `O` `L` `P` `Ñ` | C5 – E5 |

## Cómo usarla

- **Online (GitHub Pages)**: activa Pages en `Settings → Pages → Source: Deploy from a branch → main / (root)`.
- **Local**: abre `index.html` directamente en tu navegador o sírvelo con cualquier servidor estático:
  ```bash
  npx serve .
  ```

> Nota: Los navegadores bloquean la reproducción automática de audio hasta la primera interacción; al pulsar cualquier tecla o hacer clic en el piano, el sonido se activa automáticamente.
