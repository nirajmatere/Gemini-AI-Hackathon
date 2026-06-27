# 🤖 Pocket Alchemy: Prompts for AI Generation (Zero-to-One Setup)

This document contains copy-pasteable prompts to feed into AI coding assistants (like Antigravity, Cursor, or Gemini Advanced) to generate the backend and frontend modules of **Pocket Alchemy** from scratch.

---

## Prompt 1: Card Transmutation Module (`transmute.py`)
```text
Act as a Senior AI Integration Engineer. Write a Python script named `transmute.py` located in the `backend/` directory of a FastAPI app. This script must integrate the Google GenAI SDK (`google-genai`) to handle card transmutations and fusions.

Implement the following:
1. Define a Pydantic model `GeminiGameCard` containing:
   - card_name (str): Creative name based on the visual object.
   - element (str): Elemental affinity (Fire, Water, Lightning, Earth, Neutral).
   - health (int), attack (int), speed (int): Stats, each clamped in [20, 160].
   - ability_name (str): Name of alchemical skill.
   - effect_type (str): Combat effect (damage, heal, boost_speed, boost_attack, shield).
   - value (int): Ability value, clamped in [10, 50].
   - lore (str): 1-2 sentence alchemical backstory.
   - uniqueness_score (int): Object visual rarity (0-100).
   - uniqueness_reason (str): 1-sentence reason.
   - sub_element (str): Plasma, Frost, Quartz, Vapor, Aether.
   - rarity (str): Common (<40), Rare (40-69), Epic (70-89), Legendary (90+).
   - imagen_prompt (str): Detailed 1-2 sentence visual prompt for image generation.
2. Define a Pydantic model `GameCard` containing all the fields of `GeminiGameCard` but structured as base_stats (CardStats), along with `image_url` (str), `image_art_url` (str), and `created_date` (str).
3. Create a utility function `balance_stats(stats: CardStats, target_sum: int = 250) -> CardStats` that enforces that stats (health + attack + speed) equal exactly `target_sum`, with individual stats clamped between 20 and 160.
4. Implement an async function `transmute_image_to_card(image_bytes: bytes, filename: str, mime_type: str) -> GameCard` that:
   - Configures a genai.Client using `os.environ.get("GEMINI_API_KEY")`.
   - Calls model `gemini-2.5-flash` passing the image bytes.
   - Uses strict Structured Outputs (`response_schema=GeminiGameCard`).
   - Uses a system instruction defining the alchemical card transmuting guidelines and local Tokyo context modifiers (grant regional ability names for Kanji, landmarks, or local foods like Boss Coffee).
   - Balances stats to 250.
   - Calls `client.models.generate_images` using model `imagen-3.0-generate-002` with the returned `imagen_prompt` to generate square artwork. Saves image to `backend/uploads/art_filename.jpg` and writes path to `card.image_art_url`.
   - Handles exceptions by falling back to pre-baked cards.
5. Implement an async function `fuse_cards(card1: GameCard, card2: GameCard, filename_seed: str) -> GameCard` that blends two parent cards via `gemini-2.5-flash` structured outputs, balances stats to 270 (fusion bonus), generates new Imagen 3.0 artwork, and inherits card1's thumbnail.
```

---

## Prompt 2: Turn-Based Combat Simulation (`battle.py`)
```text
Act as a Core Games Mechanics Engineer. Write a Python script named `battle.py` located in the `backend/` directory of a FastAPI app. This script must implement a deterministic, turn-based card battle simulation.

Include the following mechanics:
1. Elemental Multipliers: Fire beats Earth, Earth beats Lightning, Lightning beats Water, Water beats Fire (1.5x damage). Inverse deals 0.7x damage. Other match-ups are 1.0x.
2. A list of 10 incremental campaign bosses:
   - Stage 1: Akihabara Maid Golem (Lightning, HP:150)
   - Stage 2: Sumo Steam Roller (Earth, HP:180)
   - Stage 3: Shibuya Crossing Spirit (Neutral, HP:200)
   - Stage 4: Suntory Shogun (Fire, HP:230)
   - Stage 5: Asakusa Lantern Dragon (Fire, HP:260)
   - Stage 6: Meiji Forest Tengu (Earth, HP:290)
   - Stage 7: Tsukiji Kraken (Water, HP:320)
   - Stage 8: Shinkansen Oni (Lightning, HP:350)
   - Stage 9: Kabukicho Neon Drake (Water, HP:400)
   - Stage 10: The Ultimate Hackathon Judge (Neutral, HP:500)
3. Class `ActiveFighter` tracking card stats during a match:
   - max_health, current_health, attack, speed.
   - States: shield_active (bool), ability_cooldown (int), attack_buff (int), speed_buff (int), stance (str).
   - Methods: apply_damage(damage: int) (applies stance-based reduction, drops shield if active), heal(amount: int), tick_cooldown() (stance 'focused' reduces cooldowns at 2x rate).
4. Class `BattleSession` managing rooms, spectator tables, and turn action loops:
   - Properties: lobby_id, is_pvp, round_number, game_over, winner, combat_logs (List[str]), rewards (Dict).
   - Registers lobby members, handles challenge requests, and maps player actions.
   - Function `select_action(client_id, action, stance)`: registers a client's choice (stance: aggressive [1.2x attack, 0.9x speed], defensive [reduce damage, 0.8x attack], or focused [1.25x speed, fast cooldowns]; action: attack or ability).
   - Function `execute_round()`: computes turn speeds, resolves combat actions in speed order, applies element multipliers, ticks cooldowns, processes abilities (damage, heal, boost_attack, boost_speed, shield), handles faints, and awards aether dust / fusion catalysts to the winner.
   - Function `broadcast_state()`: sends JSON room states to all connected web sockets.
```

---

## Prompt 3: Web Server & Integration API (`main.py`)
```text
Act as a Senior Backend Developer. Write a Python FastAPI application named `main.py` located in the `backend/` directory. This script acts as the primary web and integration server.

Requirements:
1. Initialize FastAPI app, add permissive CORS origins middleware, and create a REST health endpoint at `/api/health`.
2. Define a class `AlchemicalDB` serving as database adapter.
   - Try to import `google.cloud.firestore`.
   - If available, read/write inventories, player profiles (containing dust, catalysts, unlocked stage, badges), and uniqueness leaderboards from GCP Firestore collections.
   - If unavailable, fall back to reading/writing data locally to JSON files: `cards_inventory.json` and `player_profile.json`.
3. Implement image upload endpoint `/api/transmute`:
   - Receive form fields containing client_id and photo files.
   - Call Google Cloud Vision API (`safe_search_detection`) on the image bytes. If unsafe metrics are flagged (adult, racy, violence), return HTTP 400.
   - Save image locally under `backend/uploads/`.
   - Call `transmute_image_to_card` from backend.transmute, save resulting asset, and register to inventory.
4. Implement campaign start endpoint `/api/campaign/fight` that takes client_id and chosen card_name, loads the card from inventory, instantiates a BattleSession (not PvP) against the matching Campaign stage boss, and returns a lobby ID.
5. Implement WebSocket route `/ws/room/{lobby_id}/{client_id}` that:
   - Accepts WebSocket connections.
   - Manages client registers, combat move choices (battle_action containing combat_move and stance), resolves rounds when both choices are locked in, updates user profile items when the campaign battle concludes, and broadcasts states.
6. Mount static directories: `/uploads` serving uploaded files, and `/` serving built Vite files from `frontend/dist`.
```

---

## Prompt 4: React Application Interface (`App.jsx`)
```text
Act as a Senior Frontend Developer. Build a highly polished, responsive Single Page Application named `App.jsx` located in the `frontend/src/` directory. The UI should feature a premium, glassmorphic cyberpunk theme with neon glowing panels.

Requirements:
1. State Management:
   - Track clientId (session-cached), activeView ('transmute', 'inventory', 'battle', 'lobby'), inventory cards, statusMessage, isUploading, selectedCard, lobbyId, battleState, battleLogs (scrolling console), selectedStance, popups, and profile stats.
2. View 1: "The Transmutation Matrix"
   - Features a camera scan viewport showing live browser camera stream (`navigator.mediaDevices.getUserMedia`).
   - If camera access fails or is blocked on HTTP origins, render a fallback "Activate Mobile Camera" button using `<input type="file" accept="image/*" capture="environment" />` to trigger device cameras directly.
   - Play a glowing cyan scan bar animation (`animate-scan`) and display step-by-step progress status messages during uploads.
3. View 2: "The Alchemical Deck"
   - Display player inventories as grid layouts of beautifully styled card assets.
   - Card displays must show elemental symbols, progress bars for stats (Health, Attack, Speed), element badges, and lore details. Apply neon glowing borders based on card elements.
   - Integrate a "Fusion Console": select two parent cards, check if player has catalysts > 0, call `/api/cards/fuse`, and trigger card draw popups.
   - Display a scrollable list of Campaign Bosses (Stages 1 to 10) with locked/unlocked progress indicators. Clicking a stage triggers campaigns with the active card.
4. View 3: "The Battle Arena"
   - Split layout representing player card vs opponent card.
   - Render stats progress bars, active stances, and status alerts.
   - Display a floating popup overlay system: when HP is modified, animate floating text labels showing values (e.g. "-30" in red, "+20" in green, "SHIELD" in purple).
   - Display stance selector buttons (aggressive, defensive, focused) with description guides.
   - Provide "Attack" and "Ability" trigger buttons.
   - Consult Chronos button: Spend 15 aether dust to call `/api/battle/hint`, showing AI tactical combat advice.
   - Scrolling terminal log console at the bottom rendering combat rounds text logs.
```

---

## Prompt 5: Tailwind Stylesheet & Keyframes (`index.css`)
```text
Act as a UI Designer. Write a Tailwind CSS stylesheet named `index.css` inside `frontend/src/` to support the alchemical cyberpunk dashboard.

Include the following styles:
1. Import Tailwind layers. Define theme tokens for custom colors: `--color-cyber-purple` (#9d4edd), `--color-cyber-pink` (#ff007f), `--color-cyber-blue` (#00f0ff), `--color-cyber-green` (#39ff14).
2. Set Outifit/Inter as default fonts. Define background body style using a dark gradient (#08090d) with micro-grid layout lines.
3. Keyframe Animations:
   - `scanner`: slides a line from top (0%) to bottom (100%) for card scans.
   - `float`: slow vertical translate bounce for inventory card highlights.
   - `strike-right` and `strike-left`: brief rapid translations to represent melee card hits during combat.
   - `damage-shake`: quick rapid rotation and translates representing card hits.
   - `floating-damage`: moves text upwards while scaling it up and fading it out.
4. Custom Glassmorphic Classes:
   - `.cyber-glass`: background opacity, blur filter, thin white borders.
   - `.neon-border-[fire, water, lightning, earth, neutral]`: applies drop-shadow filters and colored borders.
5. Custom retro-scrollbar formatting for logs console.
6. Mobile CSS overrides: on screens < 640px, adjust card sizes, decrease image containers, hide card lore fields, and reduce padding.
```
