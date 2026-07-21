# 🎛️ Nautilus Lab — Web Audio Synth & Sequencer

> **Nautilus Lab** es un entorno de producción musical web interactivo y ligero impulsado por **Tone.js**, **Tailwind CSS** y **WebGL (Shaders)**. Permite crear bases rítmicas, manipular un sintetizador monofónico estilo Bass Line en tiempo real con el teclado de tu computadora y exportar tus sesiones.

---

## ⚡ Características Principales

* **🥁 Secuenciador de Pasos (16-Step Sequencer):**
  * Control de 3 pistas de percusión: *Hi-Hat*, *Snare* y *Kick*.
  * Selector de longitud de patrón (8 o 16 pasos).
  * Presets rítmicos precargados: `Tech House`, `Breakbeat` y `Minimal`.
  * Animación e indicación visual de paso en tiempo real (*Neon Tracker*).

* **🎚️ Mezclador de Audio (4-Channel Mixer):**
  * Faders verticales responsivos con soporte para pantalla táctil y arrastre de ratón.
  * VU Meters animados estilo neón para monitoreo visual de canales (`MOOG-X`, `HI-HAT`, `SNARE`, `KICK`).

* **🌊 Sintetizador Bass Liner (MonoSynth):**
  * Control dinámico de **BPM** (60 - 180) mediante slider continuo.
  * **Presets de sonido precargados:**
    * 🥷 `Acid Bass` (Sawtooth con resonancia alta)
    * 🌌 `Deep Sub` (Sine con frecuencias graves)
    * ⚡ `Cyber Saw` (Square para líneas agresivas)
  * Perilla interactiva de **Cutoff Filter** controlada por frecuencia.
  * **Teclado físico asignado** para tocar notas musicales al vuelo.

* **💾 Guardado de Proyectos:**
  * Exportación de la matriz de secuencia y tempo en formato `.json` con un solo clic.

* **✨ Interfaz Cyberpunk & Visuals:**
  * Fondo reactivo de ondas matemáticas renderizado en un canvas WebGL.
  * Interfaz optimizada con Tailwind CSS y soporte para modo oscuro.

---

## 🎹 Mapeo del Teclado Físico

Usa las teclas de tu teclado como si fuera un controlador MIDI:

| Nota Musical | Tecla | Nota Musical | Tecla |
| :--- | :---: | :--- | :---: |
| **C3** (Do) | `A` | **F#3** (Fa#) | `T` |
| **C#3** (Do#) | `W` | **G3** (Sol) | `G` |
| **D3** (Re) | `S` | **G#3** (Sol#) | `Y` |
| **D#3** (Re#) | `E` | **A3** (La) | `H` |
| **E3** (Mi) | `D` | **A#3** (La#) | `U` |
| **F3** (Fa) | `F` | **B3** (Si) | `J` |
| **C4** (Do Octava) | `K` | | |

---

## 🚀 Instalación y Uso Local

No requiere de ningún gestor de paquetes o proceso de compilación (`npm` / `build`), ya que utiliza CDNs para cargar las librerías necesarias.

1. **Clona o descarga el repositorio:**
   ```bash
   git clone [https://github.com/tu-usuario/nautilus-lab.git](https://github.com/tu-usuario/nautilus-lab.git)
   cd nautilus-lab