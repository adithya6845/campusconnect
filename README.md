# Campus Connect



Campus Connect is a native Android application for discovering potential peer, researcher, and faculty connections around shared campus interests. It combines Jetpack Compose screens, local synthetic datasets, a matching simulator, and an optional FastAPI service.



> **Project status:** This is a hackathon-oriented prototype. The Android UI, mock data, matching flow, explanations, conversation starters, and feedback flow are present; direct Databricks/Genie integration and several production-oriented phases remain unfinished.
> 


## Features



- Research and placement-oriented discovery across interests, methods, domains, and roles.
- 
- Match cards with explanations of overlapping interests and experience.
- 
- Conversation-starter and connection flows for LinkedIn, email, and in-app chat surfaces.
- 
- Interactive “what-if” collaboration simulator.
- 
- Local JSON datasets for students, faculty, projects, research, and placement information.
- 
- Optional Databricks Genie querying through the FastAPI backend, with a simulated response path when live credentials are not configured.
- 


The bundled profiles and generated matches are synthetic examples, not real institutional data.



## Technology



- Kotlin, Android Gradle Plugin, Jetpack Compose, Material 3, Navigation Compose, and ViewModel/StateFlow patterns.
- 
- Python 3.11+, FastAPI, Uvicorn, Pydantic, `python-dotenv`, `httpx`, and `requests` for the backend.
- 
- Gradle Kotlin DSL with the included Gradle wrapper.
- 


The Android module currently declares `minSdk 26`, `targetSdk 35`, and `compileSdk 35`.



## Repository layout



```text

app/                         Android application module

backend campus/              FastAPI backend and Genie service

dataset/                     JSON datasets and SQL schema

app/src/main/assets/         Android-bundled dataset copies

gradlew, gradlew.bat         Gradle wrapper launchers

IMPLEMENTATION_PLAN.md       Architecture and implementation plan

PROJECT_TRACKER.md           Current phase tracker

```



## Setup



Open the repository root in Android Studio with a JDK 17-compatible Android SDK, allow Gradle to sync, and run the `app` configuration on an emulator or device:



```bash

./gradlew assembleDebug

```



For the optional backend:



```bash

cd "backend campus"

python -m venv .venv

source .venv/bin/activate

pip install -r requirements.txt

cp .env.example .env

python main.py

```



The backend exposes `/`, `/api/health`, `/api/ask`, and `/api/simulate`. Live Databricks queries require credentials in `.env`; the local simulated path can be used without them.



## Testing



The repository does not provide a comprehensive documented test command or CI run. The Gradle wrapper can run the Android tests with `./gradlew test`; the backend probe scripts require external API credentials.



## Security, privacy, and licensing



Keep `.env` files and API tokens out of version control. Before exposing the backend publicly, replace its permissive CORS setting with the specific client origins required. Review any future real student or faculty data for access-control and privacy requirements.



No `LICENSE` file is present, and GitHub reports no detected repository license. Treat the project as currently unlicensed unless the copyright holder adds an explicit license.









