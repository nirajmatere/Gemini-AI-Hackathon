# 🎤 Pocket Alchemy: 2-Minute Hackathon Pitch & Winner Guide

During the Gemini Tokyo Hackathon, you have exactly **2 minutes** for your live demo. With such a short window, you must capture the judges' attention immediately, prove your technical depth in the Google AI ecosystem, and show a working product. 

This guide outlines a script, slide structure, and judges-pleasing tactics to maximize your chances of winning.

---

## ⏱️ The 2-Minute Script (Second-by-Second Breakdown)

### 0:00 - 0:25 (The Hook & Concept)
* **Visual Action:** Slide 1 on screen (Title: *Pocket Alchemy*). Have your mobile phone screen mirrored to the projector using a tool like Scrcpy or screen-sharing.
* **Speaker Script:** 
  > *"Hello Tokyo! We are team Pocket Alchemy. Judges, we are tired of basic RAG chatbots, PDF search boxes, and AI wrappers. We wanted to build something that treats AI as a core creative generator. 
  > Pocket Alchemy is a multimodal rogue-lite card battler where the physical world becomes your game deck. By snapping a photo of any real-world object—convenience store coffee, a transit ticket, or even you, the judges—Gemini instantly transmutes it into a strategically balanced, playable alchemical card."*

### 0:25 - 1:25 (The Live Demo - The "Wow" Moment)
* **Visual Action:** Open the web app on your phone. Point your phone camera at one of the **judges in the front row** (or a can of **Boss Coffee** if they are out of range) and snap a photo. Click "Transmute".
* **Speaker Script:** 
  > *"Let's do this live. I am snapping a photo of our judge in the front row. The image is uploaded, parsed through Google Cloud Vision SafeSearch to ensure compliance, and sent to Gemini 3.5 Flash using strict Structured JSON outputs. 
  > Look at this! It has successfully transmuted the judge into a Legendary Neutral card: 'The Hackathon Judge' with balanced Stats—exactly 250 total points—and a special ability called 'Final Pitch Verdict' that deals 50 damage! Imagen 3.0 simultaneously synthesized this gorgeous fantasy artwork from the prompt Gemini generated on the fly. 
  > Let's field this card in the Battle Arena against a Campaign boss over WebSockets. We lock in our combat stance: we will use 'Focused Stance' to decrease our ability cooldown, and cast our newly forged 'Final Pitch Verdict' ability! The turn resolutions are computed deterministically on the FastAPI backend on Cloud Run, rendering damage popups instantly."*

### 1:25 - 1:45 (The Tactical Advisor & Fusion Flex)
* **Visual Action:** Click "Consult Chronos" in the battle scene, then transition back to inventory and select two cards to show the Fusion panel.
* **Speaker Script:** 
  > *"To assist players, we built 'Chronos'—an AI tactical advisor powered by Gemini that analyzes the live WebSocket match state to give on-the-fly battle hints. And in our Forge, we can fuse two visual cards (like a Shibuya Train Ticket and a Famichiki) to generate a customized, stats-boosted hybrid card using Gemini's alchemical fusion parameters."*

### 1:45 - 2:00 (The Google Stack & Resiliency closing)
* **Visual Action:** Slide 2 on screen (Architecture & Google Stack).
* **Speaker Script:** 
  > *"We built this on 100% Google infrastructure. Containerized FastAPI on Cloud Run with WebSocket concurrency, Cloud Storage, and Firestore. 
  > Because venue Wi-Fi is unpredictable, we engineered local storage JSON fallbacks and a cached offline mode so our app is cheat-proof and never crashes. We are ready to deploy on Google Play via Capacitor. Play Pocket Alchemy today and transmute Tokyo!"*

---

## 📊 Slide Deck Structure (3 Slides Max)

Keep slides visual. Let your live mirrored mobile screen do 80% of the work.

### Slide 1: Cover & Concept
* **Title:** Pocket Alchemy: Multimodal Object-to-Asset Card Battler
* **Sub-elements:** Gemini 3.5 Flash + Imagen 3 + Google Cloud Run
* **Visuals:** High-quality screenshots of the Cyberpunk trading card UI.

### Slide 2: How We Built It (The GCP AI Stack)
* **Vertex AI (Gemini 3.5 Flash):** For fast Structured Outputs (Schema validation) and alchemical fusions.
* **Imagen 3 (`imagen-3.0-generate-002`):** Generates high-fidelity alchemical card assets dynamically.
* **SafeSearch Middleware:** Cloud Vision API intercepts inputs to block inappropriate uploads.
* **Robust Hosting:** Cloud Run + Firestore + GCS.

### Slide 3: Technical Resiliency (Why it's Production-Grade)
* **Deterministic separation of concerns:** LLM designs the card; server-side python code resolves combat rounds. Zero hallucination, zero combat latency, zero prompt injection cheats.
* **Lobby Network Fallbacks:** Multi-database adapter (Firestore + local JSON database fallbacks) prevents database disconnect errors.
* **Capacitor Mobile wrapper:** Reusable codebase that builds straight to a native Android apk.

---

## 🏆 Judge-Pleasing Tricks (Google Japan & Tokyo Specifics)

1. **Transmute a Judge:** If you can, take a photo of a judge. In your code, you have a pre-baked card `The Hackathon Judge` (Stage 10 Boss / legendary card). If the model fails or matches a face, it displays `The Hackathon Judge` card which says: *"Equipped with a clipboard and high standards. One glare can dismiss a RAG chatbot instantly."* Judges will laugh and love it.
2. **Double Down on Tokyo Context:** Show off the Tokyo modifier rules. Mention that Gemini recognizes Japanese convenience items (Boss Coffee, Famichiki, Suica Cards) and grants automatic mechanical stat bonuses.
3. **Highlight the New I/O 2026 Stack:**
   * Specifically mention **Gemini 3.5 Flash** speed metrics (crucial for quick card generations).
   * Emphasize the use of the new **Google GenAI SDK** for strict Structured Outputs (`response_schema`), which allows zero-shot JSON validation.
4. **Resiliency Flex:** Mention that you built the app to be resilient against weak venue Wi-Fi by introducing local fallbacks. Most teams will have their demos fail because the internet slows down. Your fallback ensures you won't.
