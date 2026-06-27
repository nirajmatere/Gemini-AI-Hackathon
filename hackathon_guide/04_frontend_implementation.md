# 💻 Pocket Alchemy: Frontend UI & Styling Implementation

This document outlines the React-based mobile-responsive single-page dashboard structure (`App.jsx`), custom alchemical glassmorphic styling, and native compile pipelines.

---

## 1. Frontend Structure Overview

The frontend dashboard consists of a modular React application that dynamically switches views based on the `activeView` state:
* `'transmute'`: Camera portal and file uploader with scanning overlay animations.
* `'inventory'`: Card gallery, details detail modal, fusion console, and campaign lists.
* `'battle'`: Dual-sided card deck arena, speed-responsive animations, scrolling log terminal, and stance controllers.
* `'lobby'`: Peer lobbies, challenge boards, and custom matchmaking pins.

---

## 2. Main React Controller Structure (`App.jsx`)

To recreate the UI dashboard, here is the structure of the state systems and handlers:

```jsx
import React, { useState, useEffect, useRef } from 'react';

const HOST_IP = '192.168.1.15'; // Bind to local computer IP or Cloud Run address
const API_BASE = `http://${HOST_IP}:8000`;
const WS_BASE = `ws://${HOST_IP}:8000`;

export default function App() {
  // Client ID initialization
  const [clientId] = useState(() => {
    let id = sessionStorage.getItem('pocket_alchemy_client_id');
    if (!id) {
      id = 'player_' + Math.random().toString(36).substring(2, 9);
      sessionStorage.setItem('pocket_alchemy_client_id', id);
    }
    return id;
  });

  // UI View States
  const [activeView, setActiveView] = useState('transmute'); 
  const [cards, setCards] = useState([]);
  const [isUploading, setIsUploading] = useState(false);
  const [statusMessage, setStatusMessage] = useState('');
  const [newlyTransmutedCard, setNewlyTransmutedCard] = useState(null);

  // Battle Lobbies & Session State
  const [selectedCard, setSelectedCard] = useState(null);
  const [lobbyId, setLobbyId] = useState(null);
  const [battleState, setBattleState] = useState(null);
  const [battleLogs, setBattleLogs] = useState([]);
  const [socket, setSocket] = useState(null);
  const [actionLocked, setActionLocked] = useState(false);

  // Stats & Progress profile
  const [profile, setProfile] = useState({ aether_dust: 0, catalysts: 0, unlocked_campaign_stage: 1, badges: [] });
  const [selectedStance, setSelectedStance] = useState('focused'); // aggressive, defensive, focused
  const [hintText, setHintText] = useState(null);
  const [hintLoading, setHintLoading] = useState(false);
  const [popups, setPopups] = useState([]); // Array of {id, text, type, target}

  // Animation CSS variables
  const [myAnimClass, setMyAnimClass] = useState('');
  const [oppAnimClass, setOppAnimClass] = useState('');

  // Fetch inventory on mount
  useEffect(() => {
    fetch(`${API_BASE}/api/cards?client_id=${clientId}`)
      .then(res => res.json())
      .then(data => setCards(data));
  }, [clientId]);

  // Upload photo callback
  const uploadAndTransmute = async (file) => {
    setIsUploading(true);
    setStatusMessage('Piping raw atoms to Gemini Vision Matrix...');
    const formData = new FormData();
    formData.append('file', file);
    formData.append('client_id', clientId);

    try {
      const res = await fetch(`${API_BASE}/api/transmute`, { method: 'POST', body: formData });
      if (res.ok) {
        const card = await res.json();
        setNewlyTransmutedCard(card);
        setCards(prev => [card, ...prev]);
        setStatusMessage('Alchemical transmutation successful!');
      } else {
        setStatusMessage('Error. Check API logs.');
      }
    } catch {
      setStatusMessage('Network timeout. Server unreachable.');
    } finally {
      setIsUploading(false);
    }
  };

  // Connect websocket room
  const connectRoomWebSocket = (code, cardToRegister) => {
    const ws = new WebSocket(`${WS_BASE}/ws/room/${code}/${clientId}`);
    ws.onopen = () => {
      ws.send(JSON.stringify({ action: "register", card: cardToRegister }));
    };
    ws.onmessage = (event) => {
      const data = JSON.parse(event.data);
      if (data.type === 'room_state') {
        if (data.active_match) {
          setBattleState(data.active_match);
          setBattleLogs(data.active_match.logs);
        }
      }
    };
    setSocket(ws);
  };

  const sendAction = (move) => {
    if (socket) {
      setActionLocked(true);
      socket.send(JSON.stringify({
        action: "battle_action",
        combat_move: move,
        stance: selectedStance
      }));
    }
  };

  const getElementColor = (el) => {
    switch (el) {
      case 'Fire': return 'from-red-950 to-orange-950 border-red-500 shadow-red-500/20 text-red-400';
      case 'Water': return 'from-blue-950 to-cyan-950 border-blue-500 shadow-blue-500/20 text-blue-400';
      case 'Lightning': return 'from-purple-950 to-fuchsia-950 border-purple-500 shadow-purple-500/20 text-purple-400';
      case 'Earth': return 'from-emerald-950 to-green-950 border-green-500 shadow-green-500/20 text-green-400';
      default: return 'from-slate-900 to-zinc-900 border-slate-500 shadow-slate-500/20 text-slate-400';
    }
  };

  return (
    <div className="min-h-screen bg-[#08090d] text-white p-4">
      {/* Top Banner Navigation */}
      <header className="flex justify-between items-center mb-6 border-b border-white/10 pb-4">
        <h1 className="text-2xl font-black tracking-widest text-[#00f0ff]">🔮 POCKET ALCHEMY</h1>
        <div className="flex gap-4">
          <button onClick={() => setActiveView('transmute')} className={`px-3 py-1 rounded ${activeView==='transmute'?'bg-[#9d4edd]':''}`}>Transmute</button>
          <button onClick={() => setActiveView('inventory')} className={`px-3 py-1 rounded ${activeView==='inventory'?'bg-[#9d4edd]':''}`}>Forge Deck</button>
        </div>
      </header>

      {/* Dynamic View Selector */}
      {activeView === 'transmute' && (
        <div className="flex flex-col items-center">
          <div className="w-80 h-96 border border-white/10 relative rounded-lg bg-black/40 flex items-center justify-center">
            {isUploading ? (
              <div className="text-center">
                <div className="animate-scan"></div>
                <p className="text-sm font-mono mt-4 text-[#39ff14]">{statusMessage}</p>
              </div>
            ) : (
              <div>
                <input type="file" accept="image/*" capture="environment" onChange={(e)=>uploadAndTransmute(e.target.files[0])} className="hidden" id="cam-input"/>
                <label htmlFor="cam-input" className="cursor-pointer bg-[#00f0ff] text-black px-4 py-2 rounded font-bold">Snap Physical Object</label>
              </div>
            )}
          </div>
        </div>
      )}
      
      {/* Render matching inventories, battles, and fusion elements based on guidelines */}
    </div>
  );
}
```

---

## 3. Styling & Custom Animations (`index.css`)

Apply these styling sheets inside your CSS file to override standard utilities and generate cyberpunk elements.

```css
@import "tailwindcss";

@theme {
  --color-cyber-purple: #9d4edd;
  --color-cyber-pink: #ff007f;
  --color-cyber-blue: #00f0ff;
  --color-cyber-green: #39ff14;
}

@layer base {
  body {
    background-color: #08090d;
    background-image: 
      radial-gradient(circle at 10% 20%, rgba(157, 78, 221, 0.15) 0%, transparent 40%),
      radial-gradient(circle at 90% 80%, rgba(0, 240, 255, 0.15) 0%, transparent 40%);
  }
}

/* scanner, strike shake, and popup keyframes */
@keyframes scanner {
  0% { top: 0%; opacity: 0.8; }
  100% { top: 100%; opacity: 0.1; }
}

@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-8px); }
}

@keyframes strike-right {
  0% { transform: translateX(0); }
  40% { transform: translateX(60px) scale(1.05); }
  100% { transform: translateX(0); }
}

@keyframes strike-left {
  0% { transform: translateX(0); }
  40% { transform: translateX(-60px) scale(1.05); }
  100% { transform: translateX(0); }
}

@keyframes damage-shake {
  0%, 100% { transform: translateX(0) rotate(0); }
  25% { transform: translateX(-8px) rotate(-1.5deg); }
  75% { transform: translateX(8px) rotate(1.5deg); }
}

@keyframes floating-damage {
  0% { transform: translateY(0) scale(0.8); opacity: 0; }
  20% { transform: translateY(-30px) scale(1.3); opacity: 1; }
  100% { transform: translateY(-80px) scale(0.9); opacity: 0; }
}

.animate-scan {
  position: absolute;
  width: 100%;
  height: 4px;
  background: #00f0ff;
  box-shadow: 0 0 10px #00f0ff;
  animation: scanner 2.5s linear infinite;
}

.animate-float {
  animation: float 4s ease-in-out infinite;
}

.animate-strike-right {
  animation: strike-right 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}

.animate-strike-left {
  animation: strike-left 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}

.animate-damage-shake {
  animation: damage-shake 0.5s linear;
}

.damage-popup {
  animation: floating-damage 1.2s ease-out forwards;
}

.cyber-glass {
  background: rgba(14, 16, 27, 0.65);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.08);
}
```

---

## 4. Compile as Native Android App (Capacitor Setup)

Compile the web files into a native Android wrapper to demo the game directly on your mobile device.

1. Ensure the capacitor configurations exist in `package.json` and sync libraries:
   ```bash
   npm i @capacitor/core @capacitor/cli @capacitor/android
   npx cap init "Pocket Alchemy" "com.pocketalchemy.app" --web-dir=dist
   npx cap add android
   ```
2. Build the production web bundle inside `/frontend`:
   ```bash
   npm run build
   ```
3. Sync Vite assets into Android Gradle structure:
   ```bash
   npx cap sync
   ```
4. Run the code directly on a connected device via USB:
   ```bash
   npx cap run android
   ```
   *(Or open inside Android Studio: `npx cap open android`)*
5. Ensure your Android manifest asks for camera access:
   ```xml
   <!-- android/app/src/main/AndroidManifest.xml -->
   <uses-permission android:name="android.permission.CAMERA" />
   <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
   ```
