# IA local para analizar tu Excel sin subir tus datos

Cuaderno del video: una IA que corre en tu computadora (Ollama + Gemma 4) analiza un archivo de pedidos sin que los datos salgan de tu máquina.

- `analisis_local.ipynb`: el cuaderno del video.
- `data/clientes.csv`: 2.000 pedidos **inventados** (no hay datos reales).

## Lo que necesitas

En la terminal de Visual Studio Code, dentro de la carpeta del proyecto:

1. Instalar Ollama: https://ollama.com/download
2. Descargar el modelo: `ollama pull gemma4:12b`
3. Crear el entorno de Python: `python -m venv .venv`
4. Activarlo (Windows): `.venv\Scripts\activate`
5. Instalar las librerías: `pip install ollama pandas ipykernel`
6. Abrir `analisis_local.ipynb` y elegir el kernel `.venv`.

## Cómo apagar del todo los modelos "cloud"

Los modelos que terminan en `-cloud` sí mandan tu texto a los servidores de Ollama. Para desactivarlos:

- Variable de entorno `OLLAMA_NO_CLOUD=1`, o
- `"disable_ollama_cloud": true` en `~/.ollama/server.json` (en Windows, `C:\Users\<tu usuario>\.ollama\server.json`).

Fuente: https://docs.ollama.com/faq
