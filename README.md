# JuanpaBot — Chatbot Educativo con IA

Chatbot local con roles especializados, conectado a un modelo de lenguaje mediante Ollama. Desarrollado con FastAPI (backend) y HTML/CSS/JS puro (frontend).

## Requisitos previos

- Python 3.10+
- [Ollama](https://ollama.com) instalado y corriendo
- Modelo `llama3` descargado en Ollama

## Instalación

```bash
# 1. Clonar el repositorio
git clone https://github.com/jcastanedar6/Chatbot-educativo.git
cd Chatbot-educativo

# 2. Crear entorno virtual
python3 -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows

# 3. Instalar dependencias
pip install -r requirements.txt
```

## Configurar Ollama

```bash
# Descargar el modelo (solo la primera vez)
ollama pull llama3

# Verificar que Ollama esté corriendo
ollama serve
```

## Ejecutar el backend

```bash
uvicorn main:app --port 8001
```

## Abrir el frontend

Abrí el archivo `juanpabot.html` directamente en tu navegador.

## Materias del profesor especializado

- Ciencias Naturales
- Matemática
- Idioma Español
- Idioma Inglés
- Física Fundamental
- Programación

## Stack

| Capa | Tecnología | Puerto |
|------|-----------|--------|
| LLM local | Ollama + llama3 | 11434 |
| Backend | Python + FastAPI | 8001 |
| Frontend | HTML + CSS + JS | archivo local |
