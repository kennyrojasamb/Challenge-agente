# Alura Agente - Asistente Virtual Inteligente (RAG)
## Descripción General
El **Alura Agente** es un agente de Inteligencia Artificial que permite consultar información
clave contenida en documentos corporativos (PDF o CSV) utilizando lenguaje natural. La solución
implementa una arquitectura **RAG (Retrieval-Augmented Generation)** y está desplegada en la
nube de **Oracle Cloud Infrastructure (OCI Compute)**.
## Arquitectura de la Solución
1. **Ingestión de Datos:** Carga de documentos PDF/CSV y división en fragmentos (chunks)
optimizados.
2. **Vectorización:** Generación de embeddings utilizando modelos de lenguaje y almacenamiento
vectorial.
3. **Búsqueda Semántica:** Recuperación de fragmentos relevantes según la consulta del usuario.
4. **Generación de Respuesta:** Ensamblaje de contexto + prompt y generación con LLM.
5. **Despliegue Cloud:** Aplicación servida desde una instancia VM en OCI.
## Tecnologías Utilizadas
- **Lenguaje:** Python 3.10+
- **Orquestación:** LangChain
- **Procesamiento de Archivos:** PyPDF / Pandas
- **Base de Datos Vectorial:** FAISS / ChromaDB
- **Modelo de Lenguaje:** Cohere / OpenAI / HuggingFace
- **Infraestructura Cloud:** OCI Compute (Ubuntu VM)
## Instrucciones de Ejecución Local
### 1. Clonar el repositorio y crear entorno virtual
```bash
git clone https://github.com/tu-usuario/alura-agente.git
cd alura-agente
python3 -m venv venv
source venv/bin/activate # En Windows: venv\Scripts\activate
```
### 2. Instalar dependencias
```bash
pip install -r requirements.txt
```
### 3. Configurar variables de entorno
Crea un archivo `.env` en la raíz con tus claves API:
```env
OPENAI_API_KEY=tu_api_key_aqui
# O COHERE_API_KEY=tu_cohere_key
```
### 4. Ejecutar la aplicación
```bash
python app.py
```
## Ejemplos de Preguntas y Respuestas
**Pregunta:** ¿Cuál fue el producto más vendido en diciembre de 2015?
**Respuesta:** Con base en el informe de ventas, el producto más vendido en diciembre de 2015
fue la laptop modelo X200 con un total de 1,450 unidades.
**Pregunta:** ¿Cuál es la política de reembolsos para viáticos de transporte?
**Respuesta:** Según la Sección 4.2 del manual de políticas internas, los reembolsos de
viáticos deben presentarse dentro de los primeros 5 días hábiles del mes siguiente con sus
respectivos comprobantes digitales.
## Evidencia de Deploy en Oracle Cloud (OCI)
- **Instancia OCI:** Ubuntu 22.04 LTS (Always Free Tier)
- **URL Pública:** `http://150.136.x.x:8501` (o captura adjunta en `/assets/oci_deploy.png`)
