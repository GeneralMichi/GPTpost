# GPTpost — AI Brand Identity & Slogan Generator

A full-stack web platform for generating brand identity marketing posts, visuals, and Spanish brand slogans. Combines a **PHP + MySQL** web application with **OpenAI (GPT-4 & DALL-E)** content generation and a custom **TensorFlow/Keras + TensorFlow.js** slogan language model (trained in [`kellu-slogan-llm`](https://github.com/GeneralMichi/kellu-slogan-llm)) served via both browser inference and a **Python Flask** REST API.

![PHP](https://img.shields.io/badge/Backend-PHP-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/AI%20Service-Python%20Flask-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/ML-TensorFlow%20%2F%20TF.js-FF6F00?logo=tensorflow&logoColor=white)
![OpenAI](https://img.shields.io/badge/API-OpenAI%20GPT--4%20%26%20DALL--E-412991?logo=openai&logoColor=white)
![JavaScript](https://img.shields.io/badge/Frontend-HTML5%20%2F%20JS-F7DF1E?logo=javascript&logoColor=black)

## Architecture & Data Flow

```mermaid
flowchart TD
    Browser["Web Client\nindex.html · login.php · profile.php · prompts.php · eslogan.php"] --> PHP["PHP Web Layer\nlogin_usuario_be.php · registro_usuario_be.php\nadmin.php · process.php"]
    PHP <--> MySQL[("MySQL (gptpos)\nusuarios table · role-based access")]
    PHP --> OpenAI["OpenAI API\nGPT-4 Text + DALL-E Image Generation"]
    Browser --> TFJS["TensorFlow.js (Client-Side)\nAI/model.json + 4 binary shards"]
    Browser -.-> Flask["Python Flask API (app.py :5000)\nPOST /predict"]
    Flask --> Keras["Keras BiLSTM Slogan Model (.h5)\nCustom h5py loader + tokens.txt"]
```

## Key Technical Features

- **Dual Slogan Generation Engine:** Supports both client-side inference via **TensorFlow.js** (`AI/model.json` + sharded weights) and server-side autoregressive inference via a **Flask** microservice (`POST /predict` in `app.py`) using a custom `h5py` compatibility loader for `.h5` Keras weights.
- **Multimodal Brand Content Generation:** Integrates OpenAI text generation and DALL-E image generation (`process.php`, `prompts.php`) to produce marketing copy and campaign visuals from brand prompts.
- **Role-Based Authentication & Admin Panel:** PHP session authentication backed by MySQL (`php/conexion_be.php`), routing standard users (`id_rol = 2`) to `profile.php` and administrators (`id_rol = 1`) to `admin.php` for user management.
- **Bundled Slogan Corpus & Model Artifacts:** Includes the exported TensorFlow.js model graph (`AI/model.json`), weight shards (`group1-shard1of4.bin`–`4of4.bin`), and the `esloganes.csv` corpus.

## Project Structure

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
├── php/
│   ├── conexion_be.php        # MySQL connection configuration
│   ├── login_usuario_be.php   # Session authentication & role routing
│   ├── registro_usuario_be.php # User registration handler
│   ├── editar_usuario.php     # Admin user edit endpoint
│   ├── eliminar_usuario.php   # Admin user deletion endpoint
│   └── logout.php             # Session teardown
├── AI/
│   ├── model.json             # TensorFlow.js model topology
│   ├── group1-shard*of4.bin   # Exported TF.js model weights
│   └── esloganes.csv          # Spanish brand slogans dataset
├── assets/                    # Static CSS, JS, images, and Keras model directory
└── .env.example               # Environment variable template
```

## Quick Start (Local Execution)

### 1. Clone & configure environment

```bash
git clone https://github.com/GeneralMichi/GPTpost.git
cd GPTpost
cp .env.example .env
```

Set `OPENAI_API_KEY` in your local environment (never hardcode API keys in PHP or client-side JavaScript).

### 2. Run the PHP + MySQL web app

1. Start a local Apache/PHP + MySQL stack (e.g., XAMPP, Laragon, or Docker).
2. Create the `gptpos` MySQL database with a `usuarios` table (`id_usuarios`, `nombre_completo`, `email`, `usuario`, `contrasena`, `id_rol`) and verify credentials in `php/conexion_be.php`.
3. Export `OPENAI_API_KEY` in your web server environment and open `http://localhost/GPTpost/index.html`.

### 3. (Optional) Run the Flask slogan inference API

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install flask tensorflow numpy h5py
python app.py
# Listens on http://0.0.0.0:5000 (POST /predict with {"seed_text": "futuro", "next_words": 10})
```
