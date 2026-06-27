# 🔮 Pocket Alchemy: Overview & Architecture Blueprint

This document explains the core concept, user flows, architecture, and technology stack of **Pocket Alchemy**—a Google-native, multimodal card battler where real-world physical objects are transformed into playable game assets using Gemini.

---

## 1. Core Game Concept

**Pocket Alchemy** is a high-velocity, mobile-responsive, rogue-lite card battler. The physical world becomes the ultimate game deck.

### Key Gameplay Loop
```
[Capture Image] ──> [Gemini Vision Transmutation] ──> [Imagen 3 Art Generation]
       │                                                          │
       ▼                                                          ▼
[Alchemical Fusion] ◄─── [Deterministic Battle Arena] ◄── [Add to Inventory]
```

1. **Capture & Ingestion:** The player snaps a photo of any real-world object (e.g., coffee can, keyboard, transit ticket, or teammate).
2. **AI Transmutation:** The backend pipes the photo to **Gemini 1.5/2.5 Flash** with a highly tuned system instruction and Pydantic schema to extract the object's visual properties and map them to balanced card stats (health, attack, speed), elements, and a thematic special ability.
3. **Artwork Generation:** **Imagen 3** generates stylized alchemical/cyberpunk artwork based on an AI-synthesized prompt describing the object in a fantasy trading-card style.
4. **The Battle Arena:** Players field their cards in turn-based, deterministic combat against progressive AI Bosses (Campaign Stages 1 to 10) or other players. Combat uses WebSockets for real-time lobbies and matches, resolved entirely via server-side Python math (no LLM combat rolling to prevent latency, cheating, and hallucinations).
5. **Alchemical Fusion:** Players can spend "Fusion Catalysts" (won in battles) to blend two parent cards into a powerful hybrid card (e.g., *Boss Coffee Shogun* + *Suica Ninja* = *Shogun Gate Ninja*) with boosted stats (+20 stats bonus) and combined abilities.

---

## 2. Technical Architecture & Data Flow

To ensure high availability and sub-second latency under live pitch conditions, the application is divided into three layers:

```
┌──────────────────────────────────────────────────────────────┐
│                  Mobile Web Client (React)                   │
│  - Captures base64 photo via device camera fallback          │
│  - Streams combat actions over WebSockets                   │
└──────────────┬────────────────────────────────┬──────────────┘
               │ (REST APIs)                    │ (WebSockets /ws/room)
               ▼                                ▼
┌──────────────────────────────────────────────────────────────┐
│                    FastAPI Backend Engine                    │
│  - Restricts schema output via Vertex AI responseSchema      │
│  - Implements state loops for match actions                  │
│  - Resolves turn speed-order & element combat logic          │
└──────────────┬──────────────────────────────┬─┬──────────────┘
               │                              │ │ (Vertex SDK)
               ▼                              │ ▼
┌──────────────────────────────┐              │ ┌──────────────────────────────┐
│       Database Layer         │              │ │       Google AI APIs         │
│  - Primary: Cloud Firestore  │              │ │  - Gemini 2.5 Flash (Vision) │
│  - Fallback: Local JSON      │              │ │  - Imagen 3 (Artwork Gen)    │
└──────────────────────────────┘              │ │  - Cloud Vision (SafeSearch) │
                                              │ └──────────────────────────────┘
                                              ▼
                               ┌──────────────────────────────┐
                               │   Google Cloud Storage (GCS) │
                               │  - Publicly accessible bucket│
                               │  - Stores photos and artwork │
                               └──────────────────────────────┘
```

### Data Pipeline
1. **Ingestion API:** `/api/transmute` receives a multipart form with client ID and image file bytes.
2. **SafeSearch Middleware:** The backend calls **Google Cloud Vision API (SafeSearch)**. If the image is flagged (adult, violence, racy), the transmutation is rejected with an HTTP 400 error.
3. **Structured Transmutation:** The image bytes and a system instruction prompt are sent to `gemini-2.5-flash` using strict Pydantic parsing.
4. **Artwork Summoning:** The synthesized `imagen_prompt` from Gemini is sent to `imagen-3.0-generate-002` to render a 1:1 square fantasy artifact card artwork.
5. **Database Storage:** The resulting card is saved to **Cloud Firestore** under the user's inventory. If Firestore is disconnected, the engine falls back to local JSON stores (`cards_inventory.json`).
6. **Lobby & Battle WebSocket Loop:** Players connect to `/ws/room/{lobby_id}/{client_id}`. Once two players lock in actions, the server computes turn math and broadcasts the new state.

---

## 3. Technology Stack

* **Frontend:** React (v19) + Vite + TailwindCSS (v4) + Capacitor (for compiling to native Android).
* **Backend:** Python (v3.12) + FastAPI + Uvicorn + WebSockets.
* **Google Cloud Infrastructure:**
  * **Google Cloud Run:** Auto-scaling server hosting containerized FastAPI.
  * **Google Cloud Storage (GCS):** Bucket to host uploaded photos and generated artworks.
  * **Cloud Firestore:** Database in Native mode for lobby states, profiles, and card decks.
* **Google AI SDKs:**
  * `google-genai` (Official SDK for Gemini 2.5 Flash and Imagen 3).
  * `google-cloud-vision` (SafeSearch image moderator).
  * `google-cloud-firestore` & `google-cloud-storage` (GCP client libraries).

---

## 4. Key Design Decisions for a Winning Pitch

* **Deterministic separation of concerns:** Gemini creates the assets, but the combat calculations are entirely deterministic code. This eliminates LLM latency and prompt injection cheating during a live demo.
* **Strict local storage fallback:** Venue Wi-Fi is notorious for failing. The database wrapper (`AlchemicalDB`) automatically switches to local `.json` file saves if Firestore connectivity drops.
* **Pre-baked gallery cards:** The backend has a hardcoded array of 5 styled local cards (including *The Hackathon Judge* card). If the internet dies entirely, a toggle button instantly activates offline "Gallery Mode" using local mocks.
* **Tokyo Localized Modifier:** The system instructions award bonus points and custom Element multipliers for Japanese Kanji, Tokyo landmarks, and local convenience store items (like Famichiki or Boss Coffee).
