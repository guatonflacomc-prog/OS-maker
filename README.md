# OS-maker
# 🖥️ OS Maker

**OS Maker** es un creador visual de sistemas operativos para Windows que te permite diseñar, personalizar y exportar imágenes `.iso` arrancables (compatibles con **BIOS** y **UEFI**) sin necesidad de configurar compiladores complejos.

---

## ✨ Características principales
* **Editor Visual con Vista Previa:** Personaliza el nombre del sistema, el título de la ventana, los mensajes y los colores en tiempo real.
* **Entorno Gráfico Estilo Windows 3.0:** Genera sistemas operativos con escritorio gráfico (`640x480`), barra superior y ventanas clásicas.
* **Compatibilidad Universal (BIOS + UEFI):** Las imágenes `.iso` generadas funcionan en **VirtualBox**, **QEMU**, **VMware** y **UTM (macOS)** sin configuraciones adicionales.
* **100% Nativo en Windows:** Funciona con doble clic directo desde Python, sin requerir WSL ni máquinas virtuales de compilación.

---

## 📋 Requisitos previos

Antes de usar **OS Maker**, asegúrate de tener instalado lo siguiente en tu computadora con Windows:

1. **Python 3.8 o superior:**
   * Descárgalo desde [python.org](https://python.org).
   * ⚠️ **Importante:** Durante la instalación, marca la casilla **"Add Python to PATH"**.
2. **Librería `pycdlib`** (necesaria para fabricar el archivo `.iso`):
   * Abre el Símbolo del sistema (`CMD`) o PowerShell y ejecuta:
     ```cmd
     pip install pycdlib
     ```

---

## 🚀 Instalación y Ejecución

1. **Descarga el proyecto:**
   * Ve a la sección de [Releases](https://github.com) y descarga el archivo `.zip` de la última versión (o clona este repositorio).
2. **Extrae la carpeta:**
   * Descomprime todo el contenido en una carpeta de tu computadora (por ejemplo, en el Escritorio).
3. **Inicia el programa:**
   * Haz **doble clic** sobre el archivo **`main.py`** (o `os_maker.py` en versiones beta anteriores).
4. **Crea tu Sistema Operativo:**
   * Escribe el nombre de tu SO, personaliza la ventana y el tema de color en el editor.
   * Haz clic en **"GENERAR ISO GRÁFICA"**.
   * Tu archivo `.iso` aparecerá listo dentro de la misma carpeta del proyecto.

---

## 🧪 Cómo probar tu archivo `.iso`

Puedes probar el sistema operativo que acabas de crear en cualquier programa de virtualización:

* **UTM (macOS):** Crea una máquina virtual nueva (*Emulate* -> *x86_64*), selecciona tu `.iso` en *Boot ISO Image* y arranca.
* **VirtualBox (Windows/Linux):** Crea una máquina virtual (*Tipo: Other*, *Versión: Other/Unknown (64-bit)*), carga tu `.iso` en la unidad óptica y pulsa *Iniciar*.
* **QEMU (Consola):**
  ```bash
  qemu-system-x86_64 -cdrom tu_sistema.iso
  ```

---

## 📁 Estructura del Proyecto

```text
os-maker/
├── main.py                  # Punto de entrada principal de la aplicación
├── README.md                # Guía de instalación y uso
├── core/                    # Motor de generación de kernel y construcción de ISO
│   ├── iso_builder.py
│   └── kernel_gen.py
├── ui/                      # Interfaz gráfica del editor y temas visuales
│   ├── editor_window.py
│   └── themes.py
└── templates/               # Archivos binarios base del bootloader (Limine)
```
info hecho con ia porque yo no se como explicar eso
