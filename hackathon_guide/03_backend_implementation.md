# 🐍 Pocket Alchemy: Backend Architecture & Implementation

This document details the code implementation of the Pocket Alchemy backend, which is divided into three primary modules:
1. `backend/transmute.py`: Handles Gemini structured card transmutation, Imagen art generation, stat balancing, and alchemical fusions.
2. `backend/battle.py`: Implements the turn-based deterministic combat math, active state objects, campaign stages, and post-match debrief generator.
3. `backend/main.py`: Integrates database operations (Firestore with local JSON fallbacks), WebSocket lobby rooms, REST APIs, and image moderation.

---

## 1. Card Transmutation Module (`backend/transmute.py`)

This file holds the card schemas and calls the **Google GenAI SDK** for strict schema-enforced generations.

```python
# backend/transmute.py
import os
import random
import logging
from pydantic import BaseModel, Field
from google import genai
from google.genai import types
from google.genai.errors import APIError

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("transmute")

# --- Pydantic Schemas ---

class GeminiGameCard(BaseModel):
    card_name: str = Field(description="Creative, thematic name for the card based on the object.")
    element: str = Field(description="Elemental affinity. One of: Fire, Water, Lightning, Earth, Neutral.")
    health: int = Field(description="Health points. Must be between 20 and 160.")
    attack: int = Field(description="Attack power. Must be between 20 and 160.")
    speed: int = Field(description="Speed. Must be between 20 and 160.")
    ability_name: str = Field(description="Name of the alchemical special ability.")
    effect_type: str = Field(description="Combat effect. One of: damage, heal, boost_speed, boost_attack, shield.")
    value: int = Field(description="Numeric value of the ability effect. Must be between 10 and 50.")
    lore: str = Field(description="A creative 1-2 sentence story connecting the physical object to its alchemical powers.")
    uniqueness_score: int = Field(default=50, description="Rarity score of the visual object from 0 to 100.")
    uniqueness_reason: str = Field(default="", description="1-sentence explanation of the uniqueness score.")
    sub_element: str = Field(default="Aether", description="Sub-elemental affinity. One of: Plasma, Frost, Quartz, Vapor, Aether.")
    rarity: str = Field(default="Common", description="Rarity tier: Common, Rare, Epic, Legendary.")
    imagen_prompt: str = Field(default="", description="Detailed fantasy/cyberpunk art prompt representing the object.")

class CardStats(BaseModel):
    health: int
    attack: int
    speed: int

class GameCard(BaseModel):
    card_name: str
    element: str
    base_stats: CardStats
    ability_name: str
    effect_type: str
    value: int
    lore: str
    image_url: str | None = None
    uniqueness_score: int = 50
    uniqueness_reason: str = ""
    sub_element: str = "Aether"
    rarity: str = "Common"
    image_art_url: str | None = None
    imagen_prompt: str | None = None
    created_date: str | None = None

# --- Stat Balancer Utility ---

def balance_stats(stats: CardStats, target_sum: int = 250) -> CardStats:
    """Enforces the alchemical balance rule: stats sum to exactly 250 (fusion = 270), individual stats in [20, 160]"""
    h, a, s = stats.health, stats.attack, stats.speed
    h = max(20, min(160, h))
    a = max(20, min(160, a))
    s = max(20, min(160, s))
    
    total = h + a + s
    if total == target_sum:
        return CardStats(health=h, attack=a, speed=s)
        
    factor = float(target_sum) / total
    h_adj = int(round(h * factor))
    a_adj = int(round(a * factor))
    s_adj = int(round(s * factor))
    
    diff = target_sum - (h_adj + a_adj + s_adj)
    h_adj += diff
    
    h_adj = max(20, min(160, h_adj))
    a_adj = max(20, min(160, a_adj))
    s_adj = max(20, min(160, s_adj))
    
    current_sum = h_adj + a_adj + s_adj
    iterations = 0
    while current_sum != target_sum and iterations < 100:
        iterations += 1
        diff = target_sum - current_sum
        step = 1 if diff > 0 else -1
        
        if 20 <= h_adj + step <= 160:
            h_adj += step
        elif 20 <= a_adj + step <= 160:
            a_adj += step
        elif 20 <= s_adj + step <= 160:
            s_adj += step
        else:
            h_adj = max(20, min(160, h_adj + diff))
            break
        current_sum = h_adj + a_adj + s_adj
        
    return CardStats(health=h_adj, attack=a_adj, speed=s_adj)

# --- Primary Transmutation Function ---

async def transmute_image_to_card(image_bytes: bytes, filename: str, mime_type: str = "image/jpeg") -> GameCard:
    api_key = os.environ.get("GEMINI_API_KEY", "")
    if not api_key:
        logger.warning("No API key. Returning offline mock card.")
        return GameCard(
            card_name="Offline Boss Coffee",
            element="Fire",
            base_stats=CardStats(health=100, attack=80, speed=70),
            ability_name="Caffeine Rush",
            effect_type="boost_speed",
            value=20,
            lore="Brewed in Tokyo. Demo card.",
            uniqueness_score=60,
            uniqueness_reason="Offline fallback",
            sub_element="Plasma",
            rarity="Rare",
            imagen_prompt="A glowing can of coffee."
        )

    client = genai.Client(api_key=api_key)
    
    system_instruction = (
        "You are the Core Mechanics Engine for 'Pocket Alchemy.' "
        "Analyze the visual, material, and contextual properties of the object in the image and transmute it.\n\n"
        "Constraints:\n"
        "1. Card Philosophy: Colors/materials map to mechanics (Steel = High HP, Red = Fire, Neon = Lightning).\n"
        "2. Tokyo Localization: If you see Japanese Kanji, Katakana, Hiragana, Tokyo Landmarks, or products "
        "(e.g., Famichiki, Boss Coffee, Suica), add regional ability names and combat bonuses.\n"
        "3. Base Stats: health, attack, speed must sum to 250, between 20 and 150 each.\n"
        "4. Uniqueness: Rate object visual rarity (0-100). Keyboard/mouse is common (<45), convenience items are rare (46-70), "
        "funny/human face is epic (71-89), hackathon judges/robots are legendary (90+).\n"
        "5. Sub-Element: One of: Plasma, Frost, Quartz, Vapor, Aether.\n"
        "6. Rarity: Common (<40), Rare (40-69), Epic (70-89), Legendary (90+).\n"
        "7. Imagen Prompt: A 1-2 sentence cyberpunk/alchemy art prompt for Imagen 3 describing a stylized magical trading-card asset.\n"
        "8. Return JSON object matching the requested schema."
    )

    response = client.models.generate_content(
        model="gemini-2.5-flash",
        contents=[
            types.Part.from_bytes(data=image_bytes, mime_type=mime_type),
            "Transmute this object into an alchemical game card."
        ],
        config=types.GenerateContentConfig(
            response_mime_type="application/json",
            response_schema=GeminiGameCard,
            system_instruction=system_instruction,
            temperature=0.2
        )
    )
    
    g_card = GeminiGameCard.model_validate_json(response.text)
    
    card = GameCard(
        card_name=g_card.card_name,
        element=g_card.element,
        base_stats=CardStats(health=g_card.health, attack=g_card.attack, speed=g_card.speed),
        ability_name=g_card.ability_name,
        effect_type=g_card.effect_type,
        value=g_card.value,
        lore=g_card.lore,
        uniqueness_score=g_card.uniqueness_score,
        uniqueness_reason=g_card.uniqueness_reason,
        sub_element=g_card.sub_element,
        rarity=g_card.rarity,
        imagen_prompt=g_card.imagen_prompt
    )
    card.base_stats = balance_stats(card.base_stats)

    # --- Imagen 3 Art Generation ---
    if card.imagen_prompt:
        try:
            art_filename = f"art_{filename}"
            uploads_dir = os.path.join(os.path.dirname(__file__), "uploads")
            art_filepath = os.path.join(uploads_dir, art_filename)
            
            img_res = client.models.generate_images(
                model='imagen-3.0-generate-002',
                prompt=card.imagen_prompt,
                config=types.GenerateImagesConfig(number_of_images=1, aspect_ratio="1:1")
            )
            if img_res.generated_images:
                gen_img = img_res.generated_images[0]
                if hasattr(gen_img, 'image') and gen_img.image:
                    gen_img.image.save(art_filepath, format="JPEG")
                    card.image_art_url = f"/uploads/{art_filename}"
        except Exception as e:
            logger.error(f"Imagen generation failed: {e}")
            
    return card

# --- Fusion Module ---

async def fuse_cards(card1: GameCard, card2: GameCard, filename_seed: str) -> GameCard:
    """Takes two GameCards and uses Gemini to synthesize a new, balanced hybrid card (270 stats)."""
    api_key = os.environ.get("GEMINI_API_KEY", "")
    if not api_key:
        # Fallback offline fusion logic
        fused_stats = CardStats(
            health=card1.base_stats.health + card2.base_stats.health,
            attack=card1.base_stats.attack + card2.base_stats.attack,
            speed=card1.base_stats.speed + card2.base_stats.speed
        )
        return GameCard(
            card_name=f"{card1.card_name.split()[0]} {card2.card_name.split()[-1]} Fusion",
            element=card1.element,
            base_stats=balance_stats(fused_stats, target_sum=270),
            ability_name="Fused Blast",
            effect_type="damage",
            value=35,
            lore="Synthesized fusion card.",
            uniqueness_score=80,
            rarity="Epic"
        )
        
    client = genai.Client(api_key=api_key)
    fusion_instruction = (
        "You are the Alchemical Fusion Chamber. Blend the following two cards into a hybrid:\n"
        f"Card 1: {card1.card_name} ({card1.element}, Stats: {card1.base_stats.health}/{card1.base_stats.attack}/{card1.base_stats.speed})\n"
        f"Card 2: {card2.card_name} ({card2.element}, Stats: {card2.base_stats.health}/{card2.base_stats.attack}/{card2.base_stats.speed})\n\n"
        "Constraints:\n"
        "1. Combine names creatively.\n"
        "2. Blend elements (Fire+Lightning=Plasma, Fire+Water=Vapor, Neutral+anything=Aether).\n"
        "3. Stats must sum to exactly 270. Each stat between 20 and 160.\n"
        "4. Output JSON adhering strictly to the schema GeminiGameCard."
    )
    
    response = client.models.generate_content(
        model="gemini-2.5-flash",
        contents="Perform alchemical fusion.",
        config=types.GenerateContentConfig(
            response_mime_type="application/json",
            response_schema=GeminiGameCard,
            system_instruction=fusion_instruction,
            temperature=0.4
        )
    )
    
    g_fused = GeminiGameCard.model_validate_json(response.text)
    fused_card = GameCard(
        card_name=g_fused.card_name,
        element=g_fused.element,
        base_stats=CardStats(health=g_fused.health, attack=g_fused.attack, speed=g_fused.speed),
        ability_name=g_fused.ability_name,
        effect_type=g_fused.effect_type,
        value=g_fused.value,
        lore=g_fused.lore,
        uniqueness_score=g_fused.uniqueness_score,
        uniqueness_reason=g_fused.uniqueness_reason,
        sub_element=g_fused.sub_element,
        rarity=g_fused.rarity,
        imagen_prompt=g_fused.imagen_prompt,
        image_url=card1.image_url
    )
    fused_card.base_stats = balance_stats(fused_card.base_stats, target_sum=270)
    
    # Generate fused Imagen artwork
    if fused_card.imagen_prompt:
        try:
            art_filename = f"fuse_{filename_seed}.jpg"
            uploads_dir = os.path.join(os.path.dirname(__file__), "uploads")
            art_filepath = os.path.join(uploads_dir, art_filename)
            
            img_res = client.models.generate_images(
                model='imagen-3.0-generate-002',
                prompt=fused_card.imagen_prompt,
                config=types.GenerateImagesConfig(number_of_images=1, aspect_ratio="1:1")
            )
            if img_res.generated_images:
                gen_img = img_res.generated_images[0]
                if hasattr(gen_img, 'image') and gen_img.image:
                    gen_img.image.save(art_filepath, format="JPEG")
                    fused_card.image_art_url = f"/uploads/{art_filename}"
        except Exception:
            fused_card.image_art_url = card1.image_art_url
            
    return fused_card
```

---

## 2. Deterministic Combat Engine (`backend/battle.py`)

This file processes speed orders, stances, combat logs, element multipliers, and PVE campaign bosses.

```python
# backend/battle.py
import random
from typing import Dict, Any, List, Optional
from backend.transmute import GameCard, CardStats

# --- Elemental Multipliers ---
MULTIPLIERS = {
    ("Fire", "Earth"): 1.5,
    ("Earth", "Lightning"): 1.5,
    ("Lightning", "Water"): 1.5,
    ("Water", "Fire"): 1.5,
    ("Earth", "Fire"): 0.7,
    ("Lightning", "Earth"): 0.7,
    ("Water", "Lightning"): 0.7,
    ("Fire", "Water"): 0.7,
}

def get_element_multiplier(attacker_element: str, defender_element: str) -> float:
    return MULTIPLIERS.get((attacker_element, defender_element), 1.0)

# --- AI Bosses (Stages 1-10) ---
CAMPAIGN_BOSSES = [
    GameCard(card_name="Akihabara Maid Golem", element="Lightning", base_stats=CardStats(health=150, attack=50, speed=50), ability_name="Moe Moe Discharge", effect_type="damage", value=20, lore="Made from arcade boards.", rarity="Common"),
    GameCard(card_name="Sumo Steam Roller", element="Earth", base_stats=CardStats(health=180, attack=60, speed=40), ability_name="Heavy Sumo Slam", effect_type="shield", value=0, lore="Crushes decks.", rarity="Common"),
    GameCard(card_name="Shibuya Crossing Spirit", element="Neutral", base_stats=CardStats(health=200, attack=70, speed=65), ability_name="Crosswalk Slipstream", effect_type="boost_speed", value=20, lore="Born in Shibuya.", rarity="Rare"),
    GameCard(card_name="Suntory Shogun", element="Fire", base_stats=CardStats(health=230, attack=80, speed=60), ability_name="Whisky Flareup", effect_type="boost_attack", value=20, lore="Fueled by vending machines.", rarity="Rare"),
    GameCard(card_name="Asakusa Lantern Dragon", element="Fire", base_stats=CardStats(health=260, attack=90, speed=55), ability_name="Senzoji Red Ember", effect_type="damage", value=30, lore="Manifests from temple lanterns.", rarity="Rare"),
    GameCard(card_name="Meiji Forest Tengu", element="Earth", base_stats=CardStats(health=290, attack=100, speed=80), ability_name="Wind Gale Deflection", effect_type="shield", value=0, lore=" Shrine protector.", rarity="Epic"),
    GameCard(card_name="Tsukiji Kraken", element="Water", base_stats=CardStats(health=320, attack=110, speed=70), ability_name="Wasabi Splash", effect_type="damage", value=40, lore="Spicy kraken.", rarity="Epic"),
    GameCard(card_name="Shinkansen Oni", element="Lightning", base_stats=CardStats(health=350, attack=125, speed=110), ability_name="Super-Express Strike", effect_type="boost_speed", value=30, lore="Bullet train demon.", rarity="Epic"),
    GameCard(card_name="Kabukicho Neon Drake", element="Water", base_stats=CardStats(health=400, attack=140, speed=95), ability_name="Cyber-Glow Heal", effect_type="heal", value=45, lore="Neon dragon.", rarity="Legendary"),
    GameCard(card_name="The Ultimate Hackathon Judge", element="Neutral", base_stats=CardStats(health=500, attack=160, speed=100), ability_name="No-Code Dismissal", effect_type="damage", value=60, lore="Dissolves systems.", rarity="Legendary")
]

class ActiveFighter:
    def __init__(self, card: GameCard):
        self.card = card
        self.max_health = card.base_stats.health
        self.current_health = card.base_stats.health
        self.attack = card.base_stats.attack
        self.speed = card.base_stats.speed
        self.shield_active = False
        self.ability_cooldown = 0
        self.attack_buff = 0
        self.speed_buff = 0
        self.stance = "focused" # aggressive, defensive, focused

    def apply_damage(self, damage: int) -> int:
        if self.shield_active:
            self.shield_active = False
            return 0
        reduction = 15 if self.stance == "defensive" else 0
        actual = max(5, int(damage) - reduction)
        self.current_health = max(0, self.current_health - actual)
        return actual

    def heal(self, amount: int) -> int:
        prev = self.current_health
        self.current_health = min(self.max_health, self.current_health + amount)
        return self.current_health - prev

    def tick_cooldown(self):
        if self.ability_cooldown > 0:
            # Focused stance reduces ability cooldowns at 2x rate
            self.ability_cooldown = max(0, self.ability_cooldown - (2 if self.stance == "focused" else 1))

    def to_dict(self):
        return {
            "card_name": self.card.card_name,
            "element": self.card.element,
            "sub_element": self.card.sub_element,
            "max_health": self.max_health,
            "current_health": self.current_health,
            "attack": self.attack + self.attack_buff,
            "speed": self.speed + self.speed_buff,
            "shield_active": self.shield_active,
            "ability_cooldown": self.ability_cooldown,
            "ability_name": self.card.ability_name,
            "effect_type": self.card.effect_type,
            "value": self.card.value,
            "image_url": self.card.image_url,
            "image_art_url": self.card.image_art_url,
            "stance": self.stance
        }

class BattleSession:
    def __init__(self, lobby_id: str, player1_card: GameCard, is_pvp: bool = False, opponent_card: GameCard = None, campaign_stage: Optional[int] = None):
        self.lobby_id = lobby_id
        self.is_pvp = is_pvp
        self.campaign_stage = campaign_stage
        self.members = {}
        self.player1 = ActiveFighter(player1_card) if player1_card else None
        self.player1_id = "1" if player1_card else None
        self.player2 = ActiveFighter(opponent_card) if opponent_card else None
        self.player2_id = "boss" if opponent_card else None
        self.player1_action = None
        self.player2_action = None
        self.round_number = 1
        self.game_over = False
        self.winner = ""
        self.combat_logs = []
        self.post_match_summary = ""
        self.rewards = {}

        if not is_pvp:
            if campaign_stage and 1 <= campaign_stage <= len(CAMPAIGN_BOSSES):
                self.player2 = ActiveFighter(CAMPAIGN_BOSSES[campaign_stage - 1])
                self.combat_logs = [f"Campaign Stage {campaign_stage} vs {self.player2.card.card_name}"]
            else:
                self.player2 = ActiveFighter(opponent_card or random.choice(CAMPAIGN_BOSSES))
                self.combat_logs = [f"Solo Match vs {self.player2.card.card_name}"]

    def register_member(self, client_id: str, card: GameCard, ws):
        self.members[client_id] = {"client_id": client_id, "card": card, "status": "spectating", "ws": ws}
        if self.is_pvp and not self.player1_id:
            self.player1_id = client_id
            self.player1 = ActiveFighter(card)
            self.members[client_id]["status"] = "fighting"

    def challenge_player(self, challenger_id: str, target_id: str) -> bool:
        if challenger_id in self.members and target_id in self.members:
            self.members[challenger_id]["status"] = "challenging"
            self.members[target_id]["status"] = "challenged"
            return True
        return False

    def accept_challenge(self, host_id: str, challenger_id: str) -> bool:
        self.player1_id = challenger_id
        self.player2_id = host_id
        self.player1 = ActiveFighter(self.members[challenger_id]["card"])
        self.player2 = ActiveFighter(self.members[host_id]["card"])
        self.members[challenger_id]["status"] = "fighting"
        self.members[host_id]["status"] = "fighting"
        self.combat_logs = [f"⚔️ Match started: {self.player1.card.card_name} vs {self.player2.card.card_name}"]
        return True

    def select_action(self, client_id: str, action: str, stance: str) -> bool:
        struct = {"action": action, "stance": stance}
        if not self.is_pvp:
            self.player1_action = struct
            self.player2_action = {"action": "ability" if self.player2.ability_cooldown == 0 and random.random() < 0.4 else "attack", "stance": random.choice(["aggressive", "defensive", "focused"])}
            return True
        if client_id == self.player1_id:
            self.player1_action = struct
        elif client_id == self.player2_id:
            self.player2_action = struct
        return self.player1_action is not None and self.player2_action is not None

    def execute_round(self):
        self.player1.stance = self.player1_action["stance"]
        self.player2.stance = self.player2_action["stance"]
        self.player1.tick_cooldown()
        self.player2.tick_cooldown()

        p1_spd = int(self.player1.speed * (1.25 if self.player1.stance == "focused" else 0.9 if self.player1.stance == "aggressive" else 1.0))
        p2_spd = int(self.player2.speed * (1.25 if self.player2.stance == "focused" else 0.9 if self.player2.stance == "aggressive" else 1.0))

        p1_first = p1_spd >= p2_spd if p1_spd != p2_spd else random.choice([True, False])
        fighters = [(self.player1, self.player2, self.player1_action["action"], "Player 1")] if p1_first else [(self.player2, self.player1, self.player2_action["action"], "Player 2")]
        fighters.append((self.player2, self.player1, self.player2_action["action"], "Player 2") if p1_first else (self.player1, self.player2, self.player1_action["action"], "Player 1"))

        self.combat_logs.append(f"--- Resolve Round {self.round_number} ---")
        for attacker, defender, act, label in fighters:
            if attacker.current_health <= 0 or defender.current_health <= 0:
                continue
            self.resolve_action(attacker, defender, act)
            if defender.current_health <= 0:
                self.game_over = True
                self.winner = label
                self.combat_logs.append(f"🏆 {attacker.card.card_name} wins!")
                self.calculate_rewards(label)
                break

        self.round_number += 1
        self.player1_action = None
        self.player2_action = None

    def resolve_action(self, attacker: ActiveFighter, defender: ActiveFighter, action: str):
        if action == "attack":
            dmg = attacker.attack + attacker.attack_buff
            dmg = int(dmg * (1.2 if attacker.stance == "aggressive" else 0.8 if attacker.stance == "defensive" else 1.0))
            mult = get_element_multiplier(attacker.card.element, defender.card.element)
            final_dmg = int(dmg * mult * random.uniform(0.9, 1.1))
            actual = defender.apply_damage(final_dmg)
            self.combat_logs.append(f"⚔️ {attacker.card.card_name} deals {actual} damage to {defender.card.card_name}!")
        elif action == "ability":
            eff = attacker.card.effect_type
            val = attacker.card.value
            if eff == "damage":
                actual = defender.apply_damage(val)
                self.combat_logs.append(f"💥 {attacker.card.ability_name} deals {actual} magic damage!")
            elif eff == "heal":
                h = attacker.heal(val)
                self.combat_logs.append(f"❤️ {attacker.card.ability_name} heals +{h} HP!")
            elif eff == "boost_attack":
                attacker.attack_buff += val
                self.combat_logs.append(f"💪 Attack temporarily boosted by +{val}!")
            elif eff == "boost_speed":
                attacker.speed_buff += val
                self.combat_logs.append(f"⚡ Speed temporarily boosted by +{val}!")
            elif eff == "shield":
                attacker.shield_active = True
                self.combat_logs.append("🛡️ Magic shield activated!")
            attacker.ability_cooldown = 3

    def calculate_rewards(self, winner_label: str):
        if winner_label == "Player 1" and not self.is_pvp:
            dust = random.randint(40, 80)
            if self.campaign_stage:
                dust = int(dust * (1.0 + self.campaign_stage * 0.2))
            cat = 1 if random.random() < 0.35 else 0
            self.rewards = {"aether_dust": dust, "catalysts": cat, "unlocked_stage": (self.campaign_stage + 1) if self.campaign_stage else None}

    async def broadcast_state(self):
        members_list = [{"client_id": k, "card_name": v["card"].card_name if v["card"] else "Unregistered", "status": v["status"]} for k, v in self.members.items()]
        active_match = None
        if self.player1 and self.player2:
            active_match = {
                "player1_id": self.player1_id, "player2_id": self.player2_id,
                "player1": self.player1.to_dict(), "player2": self.player2.to_dict(),
                "round_number": self.round_number, "game_over": self.game_over, "winner": self.winner,
                "logs": self.combat_logs[-10:], "rewards": self.rewards, "campaign_stage": self.campaign_stage
            }
        payload = {"type": "room_state", "lobby_id": self.lobby_id, "is_pvp": self.is_pvp, "members": members_list, "active_match": active_match}
        for m in list(self.members.values()):
            if m["ws"]:
                await m["ws"].send_json(payload)
```

---

## 3. Server API Service (`backend/main.py`)

This handles user uploads, safe search vision checks, and database adapters.

```python
# backend/main.py
import os
import uuid
import json
import logging
import asyncio
from fastapi import FastAPI, UploadFile, File, Form, WebSocket, WebSocketDisconnect, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from fastapi.staticfiles import StaticFiles
from pydantic import BaseModel
from typing import Dict, List, Any

from backend.transmute import transmute_image_to_card, fuse_cards, GameCard, CardStats
from backend.battle import BattleSession, CAMPAIGN_BOSSES

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("main")

app = FastAPI(title="Pocket Alchemy")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# --- Hybrid Database Adapter (Local JSON Fallback) ---
class AlchemicalDB:
    def __init__(self):
        self.firestore_db = None
        self.local_cards_file = "cards_inventory.json"
        self.local_profile_file = "player_profile.json"
        try:
            from google.cloud import firestore
            self.firestore_db = firestore.Client()
            logger.info("Cloud Firestore initialized.")
        except Exception:
            logger.warning("Firestore client failed. Falling back to local JSON.")

    def get_inventory(self, client_id: str) -> List[Dict]:
        if self.firestore_db:
            try:
                doc = self.firestore_db.collection("users").document(client_id).get()
                if doc.exists:
                    return doc.to_dict().get("inventory", [])
            except Exception:
                pass
        # Fallback
        if os.path.exists(self.local_cards_file):
            with open(self.local_cards_file, "r") as f:
                all_cards = json.load(f)
                return [c for c in all_cards if c.get("creator_id") == client_id]
        return []

    def save_card(self, client_id: str, card: GameCard):
        card_dict = card.model_dump()
        card_dict["creator_id"] = client_id
        if self.firestore_db:
            try:
                from google.cloud import firestore
                ref = self.firestore_db.collection("users").document(client_id)
                ref.set({"inventory": firestore.ArrayUnion([card_dict])}, merge=True)
                return
            except Exception:
                pass
        # Fallback
        all_cards = []
        if os.path.exists(self.local_cards_file):
            with open(self.local_cards_file, "r") as f:
                all_cards = json.load(f)
        all_cards.append(card_dict)
        with open(self.local_cards_file, "w") as f:
            json.dump(all_cards, f, indent=2)

    def get_profile(self, client_id: str) -> Dict:
        default_profile = {"aether_dust": 200, "catalysts": 2, "unlocked_campaign_stage": 1, "badges": []}
        if self.firestore_db:
            try:
                doc = self.firestore_db.collection("users").document(client_id).collection("profile").document("stats").get()
                if doc.exists:
                    return doc.to_dict()
            except Exception:
                pass
        if os.path.exists(self.local_profile_file):
            with open(self.local_profile_file, "r") as f:
                profiles = json.load(f)
                return profiles.get(client_id, default_profile)
        return default_profile

    def update_profile(self, client_id: str, updates: Dict):
        p = self.get_profile(client_id)
        p.update(updates)
        if self.firestore_db:
            try:
                self.firestore_db.collection("users").document(client_id).collection("profile").document("stats").set(p)
                return
            except Exception:
                pass
        profiles = {}
        if os.path.exists(self.local_profile_file):
            with open(self.local_profile_file, "r") as f:
                profiles = json.load(f)
        profiles[client_id] = p
        with open(self.local_profile_file, "w") as f:
            json.dump(profiles, f, indent=2)

db_client = AlchemicalDB()
battle_sessions = {}
uploads_dir = os.path.join(os.path.dirname(__file__), "uploads")
os.makedirs(uploads_dir, exist_ok=True)

# --- Safe Search Moderation ---
def check_safe_search(image_bytes: bytes) -> bool:
    """Verifies content safety through Vision API. Returns True if safe or offline."""
    if not os.environ.get("GOOGLE_APPLICATION_CREDENTIALS"):
        return True
    try:
        from google.cloud import vision
        client = vision.ImageAnnotatorClient()
        image = vision.Image(content=image_bytes)
        response = client.safe_search_detection(image=image)
        safe = response.safe_search_annotation
        unsafe = ["LIKELY", "VERY_LIKELY"]
        if safe.adult.name in unsafe or safe.violence.name in unsafe or safe.racy.name in unsafe:
            return False
    except Exception:
        pass
    return True

# --- REST Endpoints ---

@app.get("/api/health")
def health():
    return {"status": "healthy"}

@app.post("/api/transmute")
async def transmute(file: UploadFile = File(...), client_id: str = Form("local_user")):
    content = await file.read()
    if not check_safe_search(content):
        raise HTTPException(status_code=400, detail="SafeSearch blocked image: unsafe content.")
    
    unique_filename = f"{uuid.uuid4()}.jpg"
    filepath = os.path.join(uploads_dir, unique_filename)
    with open(filepath, "wb") as f:
        f.write(content)

    card = await transmute_image_to_card(content, unique_filename, file.content_type)
    card.image_url = f"/uploads/{unique_filename}"
    db_client.save_card(client_id, card)
    return card

@app.post("/api/campaign/fight")
def fight(client_id: str = Form(...), card_name: str = Form(...), stage: int = Form(...)):
    inventory = db_client.get_inventory(client_id)
    target = next((c for c in inventory if c["card_name"] == card_name), None)
    if not target:
        raise HTTPException(status_code=404, detail="Card not found.")
    
    lobby_id = f"c_{str(uuid.uuid4())[:6]}"
    session = BattleSession(lobby_id, GameCard.model_validate(target), is_pvp=False, campaign_stage=stage)
    battle_sessions[lobby_id] = session
    return {"lobby_id": lobby_id}

@app.websocket("/ws/room/{lobby_id}/{client_id}")
async def websocket_room(websocket: WebSocket, lobby_id: str, client_id: str):
    session = battle_sessions.get(lobby_id)
    if not session:
        session = BattleSession(lobby_id, None, is_pvp=True)
        battle_sessions[lobby_id] = session

    await websocket.accept()
    try:
        while True:
            data = await websocket.receive_json()
            action = data.get("action")
            if action == "register":
                card = GameCard.model_validate(data.get("card"))
                session.register_member(client_id, card, websocket)
                await session.broadcast_state()
            elif action == "battle_action":
                ready = session.select_action(client_id, data.get("combat_move"), data.get("stance"))
                await session.broadcast_state()
                if ready:
                    await asyncio.sleep(0.5)
                    session.execute_round()
                    await session.broadcast_state()
                    if session.game_over and session.winner == "Player 1" and not session.is_pvp:
                        # Give stage rewards and update user stats
                        profile = db_client.get_profile(client_id)
                        profile["aether_dust"] += session.rewards.get("aether_dust", 0)
                        profile["catalysts"] += session.rewards.get("catalysts", 0)
                        if session.rewards.get("unlocked_stage"):
                            profile["unlocked_campaign_stage"] = session.rewards["unlocked_stage"]
                        db_client.update_profile(client_id, profile)
    except WebSocketDisconnect:
        session.remove_member(client_id)
        await session.broadcast_state()

app.mount("/uploads", StaticFiles(directory=uploads_dir), name="uploads")
```
