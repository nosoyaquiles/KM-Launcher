# KM-Launcher
Un launcher  de ROMs estilo consola/Netflix desarrollado en Python, con interfaz gráfica  y sistema automático de descarga.

---

## 🚀 Descripción

KM Launcher es un frontend retro diseñado para:

- 📦 Explorar consolas y ROMs
- 🖼 Mostrar portadas automáticamente
- 📥 Descargar ROMs con barra de progreso
- 🚀 Prepararse para lanzar juegos con RetroArch
- 🔄 Sincronizar repositorios dinámicamente

Está construido con una arquitectura modular y escalable.

---

## 🧰 Tecnologías Utilizadas

- **Python 3.10+**
- **customtkinter** – Interfaz 
- **requests** – Descargas HTTP
- **Pillow (PIL)** – Manejo de imágenes
- Threading – Descargas sin congelar UI

---

## 📁 Estructura del Proyecto

```
km_launcher/
│
├── main.py
│
├── ui/
│   └── main_window.py
│
├── services/
│   ├── repo_service.py
│   ├── rom_service.py
│   ├── cover_service.py
│
├── data/
│   └── consoles.json
│
├── repository/
│   └── *.jsonl
│
├── roms/
│   └── <console>/
│
└── covers/
```

---

## 🧠 Arquitectura

### 🔹 Consolas
Se cargan desde `data/consoles.json`.

### 🔹 ROMs
Se cargan dinámicamente desde archivos `.jsonl` descargados del repositorio.

Ejemplo de entrada:

```json
{
  "type": "file",
  "p": "https://servidor.com/juego.zip",
  "n": "Nombre del Juego"
}
```

- `n` → Nombre visible
- `p` → URL directa de descarga

### 🔹 Covers

Sistema automático:

1. Busca portada local
2. Si no existe:
   - Intenta descargar portada real
   - Si falla → genera placeholder dinámico
3. Guarda en carpeta `covers/`

---

## 📥 Descarga de ROMs

- Descarga en segundo plano (thread)
- Barra de progreso en tiempo real
- Guardado automático en:

```
roms/<console>/<archivo>
```

La interfaz nunca se congela.

---

## 🎨 Interfaz

### Panel Izquierdo
Lista de consolas disponibles.

### Panel Central
Listado scrollable de ROMs.

### Panel Derecho
- Portada grande
- Botón “Descargar y Lanzar”
- Barra de progreso
- Estado de descarga

---

## ⚙️ Instalación

### 1️⃣ Clonar repositorio

```
git clone https://github.com/tu_usuario/km_launcher.git
cd km_launcher
```

### 2️⃣ Crear entorno virtual (opcional pero recomendado)

```
python -m venv venv
source venv/bin/activate   # Linux / Mac
venv\Scripts\activate      # Windows
```

### 3️⃣ Instalar dependencias

```
pip install -r requirements.txt
```

Si no tienes `requirements.txt`, instala manualmente:

```
pip install customtkinter pillow requests
```

### 4️⃣ Ejecutar

```
python main.py
```

---

## 📌 Funcionalidades Actuales

- ✅ Carga dinámica de consolas
- ✅ Carga dinámica de ROMs
- ✅ Descarga con barra de progreso
- ✅ Sistema automático de covers
- ✅ Eliminación automática de JSONL tras procesado
- ✅ UI moderna y estable
- ✅ Arquitectura modular

---

## 🚧 Próximas Funcionalidades

- 🚀 Lanzar RetroArch automáticamente
- 🔍 Buscador de juegos
- 🧠 Detectar ROM ya descargada
- ⏸ Cancelar descarga
- 📦 Descarga múltiple
- 🎮 Selector automático de core
- 🧩 Vista tipo grid
- 🌐 Scraper/API real de covers

---

## 🎯 Objetivo del Proyecto

Convertir KM Launcher en un frontend retro ligero y completamente automático que funcione como una consola digital multiplataforma.

---

## 📜 Licencia

Proyecto en desarrollo. Licencia pendiente de definir.

---

## 👨‍💻 Autor

Desarrollado por Aquiles  
Proyecto personal en evolución 🚀
