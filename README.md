# GPTpost — AI Brand Identity & Slogan Generator

![PHP](https://img.shields.io/badge/Backend-PHP-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/AI%20Service-Python%20Flask-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/ML-TensorFlow%20%2F%20TF.js-FF6F00?logo=tensorflow&logoColor=white)
![OpenAI](https://img.shields.io/badge/API-OpenAI%20GPT--4%20%26%20DALL--E-412991?logo=openai&logoColor=white)
![JavaScript](https://img.shields.io/badge/Frontend-HTML5%20%2F%20JS-F7DF1E?logo=javascript&logoColor=black)

> **Language / Idioma:** [English](#english) | [Español](#espanol)

---

<a id="english"></a>
## English

A full-stack web platform for generating brand identity marketing posts, visuals, and Spanish brand slogans. Combines a **PHP + MySQL** web application with **OpenAI (GPT-4 & DALL-E)** content generation and a custom **TensorFlow/Keras + TensorFlow.js** slogan language model (trained in [`kellu-slogan-llm`](https://github.com/GeneralMichi/kellu-slogan-llm)) served via both browser inference and a **Python Flask** REST API.

### Architecture & Data Flow

```mermaid
flowchart TD
    Browser["Web Client\nindex.html · login.php · profile.php · prompts.php · eslogan.php"] --> PHP["PHP Web Layer\nlogin_usuario_be.php · registro_usuario_be.php\nadmin.php · process.php"]
    PHP <--> MySQL[("MySQL (gptpos)\nusuarios table · role-based access")]
    PHP --> OpenAI["OpenAI API\nGPT-4 Text + DALL-E Image Generation"]
    Browser --> TFJS["TensorFlow.js (Client-Side)\nAI/model.json + 4 binary shards"]
    Browser -.-> Flask["Python Flask API (app.py :5000)\nPOST /predict"]
    Flask --> Keras["Keras BiLSTM Slogan Model (.h5)\nCustom h5py loader + tokens.txt"]
```

### Key Technical Features

- **Dual Slogan Generation Engine:** Supports both client-side inference via **TensorFlow.js** (`AI/model.json` + sharded weights) and server-side autoregressive inference via a **Flask** microservice (`POST /predict` in `app.py`) using a custom `h5py` compatibility loader for `.h5` Keras weights.
- **Multimodal Brand Content Generation:** Integrates OpenAI text generation and DALL-E image generation (`process.php`, `prompts.php`) to produce marketing copy and campaign visuals from brand prompts.
- **Role-Based Authentication & Admin Panel:** PHP session authentication backed by MySQL (`php/conexion_be.php`), routing standard users (`id_rol = 2`) to `profile.php` and administrators (`id_rol = 1`) to `admin.php` for user management.
- **Bundled Slogan Corpus & Model Artifacts:** Includes the exported TensorFlow.js model graph (`AI/model.json`), weight shards (`group1-shard1of4.bin`–`4of4.bin`), and the `esloganes.csv` corpus.

### Project Structure

```text
GPTpost/
├── app.py                     # Flask REST API (/predict) serving the Keras slogan model
├── index.html                 # Public landing page
├── empezar.html               # Onboarding / getting-started view
├── login.php                  # User login & registration UI
├── profile.php                # Authenticated user workspace
├── admin.php                  # Administrator user management panel
├── prompts.php                # Brand identity prompt & AI generation UI
├── eslogan.php                # Slogan generator UI (TensorFlow.js)
├── process.php                # Server-side PHP handler for OpenAI GPT-4 & DALL-E calls
├── details.html / results.html # Generation detail and output views
├── php/                       # MySQL connection, auth, registration, and admin CRUD endpoints
├── AI/                        # TensorFlow.js model.json, binary shards, and esloganes.csv
├── assets/                    # Static CSS, JS, images, and Keras model directory
└── .env.example               # Environment variable template
```

### Quick Start (Local Execution)

1. Clone the repository and copy `.env.example` to `.env`, configuring `OPENAI_API_KEY` and MySQL credentials (never hardcode API keys in PHP or client-side JS).
2. Start a local Apache/PHP + MySQL stack (e.g., XAMPP, Laragon, or Docker), create the `gptpos` database with the `usuarios` table, and export `OPENAI_API_KEY` in the server environment.
3. *(Optional)* Start the Flask inference microservice:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install flask tensorflow numpy h5py
   python app.py
   # POST http://localhost:5000/predict -> {"seed_text": "futuro", "next_words": 10}
   ```

---

<a id="espanol"></a>
## Español

Plataforma web full-stack para generar publicaciones de identidad de marca, imágenes publicitarias y eslóganes en español. Integra una aplicación web en **PHP + MySQL**, generación multimodal con **OpenAI (GPT-4 y DALL-E)** y un modelo propio de generación de eslóganes en **TensorFlow/Keras + TensorFlow.js** (entrenado en [`kellu-slogan-llm`](https://github.com/GeneralMichi/kellu-slogan-llm)), disponible tanto en el navegador como mediante una API REST en **Python Flask**.

### Características Técnicas Principales

- **Motor dual de generación de eslóganes:** Inferencia directa en navegador con **TensorFlow.js** (`AI/model.json` + 4 *shards* binarios) e inferencia en servidor vía **Flask** (`POST /predict` en `app.py`) con cargador personalizado `h5py` para pesos `.h5`.
- **Generación multimodal de marca:** Conecta con OpenAI para redactar textos publicitarios y generar imágenes con DALL-E desde `process.php` y `prompts.php`.
- **Autenticación por roles y panel de administración:** Sesiones PHP sobre MySQL (`php/conexion_be.php`), separando acceso de usuario estándar (`profile.php`) y administrador (`admin.php`).

### Instalación y Ejecución Local

1. Clona el repositorio y copia `.env.example` a `.env` configurando `OPENAI_API_KEY` y tus credenciales de MySQL (sin exponer claves en el código fuente).
2. Levanta Apache/PHP + MySQL (XAMPP, Laragon o Docker), crea la base de datos `gptpos` con la tabla `usuarios` y exporta `OPENAI_API_KEY` en el entorno del servidor.
3. *(Opcional)* Ejecuta `python app.py` en un entorno virtual con `flask`, `tensorflow`, `numpy` y `h5py` para habilitar `POST /predict` en el puerto `5000`.
