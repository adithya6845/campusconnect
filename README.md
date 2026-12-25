# Campus Connect

Campus Connect is a native Android prototype for finding campus peers and faculty around research, placement, and project interests. It uses bundled synthetic JSON data, Jetpack Compose screens, local matching logic, and an optional FastAPI service.

> **Status:** Prototype. The Android research and placement flows can query Databricks Genie and fall back to local responses. The FastAPI backend is a separate service. The What If simulator analyzes bundled data locally. These pieces are not a production deployment.

## What the prototype includes

- Research and placement query flows, match cards, and explanations of shared skills or experience.
- A What If simulator for exploring collaborators, skill coverage, project feasibility, and suggested outcomes.
- Conversation starters and chat screens. The chat client uses Supabase; its current user and connection identifiers are mock values, and there is no sign-in flow.
- Bundled JSON datasets for students, faculty, projects, research, and placements. The root `dataset/` files have copies in the Android assets.
- A separate FastAPI service with health, question, and scenario-simulation endpoints. Its question endpoint uses Databricks Genie when configured and otherwise returns a local simulated response.

The bundled profiles and matches are synthetic examples, not real institutional data. The matching and simulation logic is prototype logic and should not be treated as verified recommendations.

## Project structure

```text
app/                         Android application module
app/src/main/java/           Compose screens, navigation, view models, and data logic
app/src/main/assets/         JSON datasets packaged with the Android app
backend campus/              Optional FastAPI service and Genie client
dataset/                     JSON source datasets and SQL schema
gradle/                      Gradle wrapper and dependency version catalog
IMPLEMENTATION_PLAN.md       Project architecture notes
PROJECT_TRACKER.md           Development phase tracker
```

The Android app uses local JSON assets and also contains a direct Databricks client. The backend is not the Android app's server or configuration layer. Backend `.env` settings do not configure the Android client.

## Android setup and run

Install Android Studio with JDK 21 for the Gradle daemon and Android SDK platform 35. The app compiles for Java 17 and supports Android SDK 26 or newer. Open the repository root in Android Studio, let Gradle sync, then run the `app` configuration on an emulator or device.

To build a debug APK from the repository root:

```bash
./gradlew assembleDebug
```

To install it on a connected device or running emulator:

```bash
./gradlew installDebug
```

The included Gradle wrapper downloads Gradle 8.9 if it is not already available.

## Optional Android provider configuration

The NVIDIA and Supabase Android clients read optional values from the repository-root `local.properties` file, which is already ignored by Git. Add these entries to the existing file (keep any `sdk.dir` entry Android Studio has written):

```properties
nvidiaApiKey=your-local-NVIDIA-key
supabaseKey=your-Supabase-anon-key
```

With no NVIDIA key, answer enhancement falls back to the Genie response. Supabase-backed chat/profile requests require a configured key. Never use a Supabase `service_role` key in the Android client. Values placed in Gradle `BuildConfig` are compiled into the APK and can be extracted; do not distribute an APK containing a private NVIDIA key. For production, route privileged provider calls through a server-side service and configure Supabase row-level security. Removing credentials from the current source does not remove them from Git history; revoke or rotate any key that was real.

## Optional FastAPI backend

The backend requires Python and pip. From the repository root:

```bash
cd "backend campus"
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python main.py
```

The service listens on `0.0.0.0:8000` by default. `HOST` and `PORT` in `.env` can override those values. For live Genie queries, set `DATABRICKS_HOST`, `DATABRICKS_TOKEN`, and `GENIE_SPACE_ID` in the backend `.env` file. Without configured values, `/api/ask` uses the local simulated response path. Keep real tokens in the ignored `.env` file; do not commit them.

Available routes are `GET /`, `GET /api/health`, `POST /api/ask`, and `POST /api/simulate`. FastAPI's interactive API docs are at `/docs` while the service is running.

The backend currently allows requests from any CORS origin. Restrict the allowed origins before exposing it beyond local development.

## Tests and validation

Run the Android Gradle test task from the repository root:

```bash
./gradlew test
```

There are no committed Android unit or instrumentation test source files at present. The repository's `backend campus/test_genie.py` and root `test_nvidia_api.py` are live provider probes, not offline unit tests; they require external service access and credentials. Do not run them as part of a credential-free local test pass.

For a backend syntax check, run this from `backend campus/`:

```bash
python -m compileall -q main.py services
```

## License

No `LICENSE` file is included in this repository.
