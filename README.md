# LOLGRAPH

Application desktop personnelle de type Blitz.gg / Porofessor, 100% locale, construite avec Electron + React.
Aucun service tiers — tout tourne sur ton propre PC.

---

## Fonctionnalités

- **Overlay in-game** — affiche les stats en temps réel pendant une partie (or, KDA, CS, niveaux, items, etc.)
- **Historique de matchs** — consulte tes dernières parties avec les stats détaillées
- **Profil joueur** — KDA moyen, winrate, champions les plus joués

---

## Stack technique

| Outil | Rôle | Version recommandée |
|-------|------|---------------------|
| [Node.js](https://nodejs.org) | Runtime JavaScript | 20+ LTS |
| [Electron](https://electronjs.org) | App desktop | 30+ |
| [React](https://react.dev) | Interface utilisateur | 18+ |
| [Vite](https://vitejs.dev) | Bundler / dev server | 5+ |
| [electron-vite](https://electron-vite.org) | Intégration Electron + Vite | 2+ |

---

## Architecture des dossiers

```
LOLGRAPH/
├── README.md
├── package.json
├── .gitignore
├── .env                        ← clé API Riot (NE PAS COMMITTER)
├── src/
│   ├── main/                   ← Electron : process principal (Node.js)
│   │   ├── index.js            ← point d'entrée, crée les fenêtres
│   │   ├── overlay.js          ← fenêtre overlay transparente always-on-top
│   │   ├── lcu.js              ← lit le lockfile LoL, interroge la LCU API
│   │   └── liveGame.js         ← polling de la Live Game API (port 2999)
│   ├── renderer/               ← UI principale (React)
│   │   ├── App.jsx
│   │   ├── pages/
│   │   │   ├── Profile.jsx     ← stats joueur + historique des matchs
│   │   │   └── Match.jsx       ← détail d'un match spécifique
│   │   └── components/         ← composants réutilisables (KDA, items, etc.)
│   └── overlay/                ← UI de l'overlay in-game (React, fenêtre séparée)
│       └── Overlay.jsx
└── assets/                     ← icônes et images statiques locales
```

---

## APIs utilisées

### 1. Riot Games API (distante)

API officielle pour récupérer les données de compte et l'historique des matchs.

**Obtenir une clé API :**
1. Va sur [developer.riotgames.com](https://developer.riotgames.com)
2. Connecte-toi avec ton compte Riot
3. Génère une clé de développement (renouvelée toutes les 24h)
4. Pour une utilisation permanente, fais une demande de clé personnelle

**Stockage :** dans le fichier `.env` à la racine du projet
```
RIOT_API_KEY=RGAPI-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

**Endpoints utilisés :**

| Endpoint | URL | Description |
|----------|-----|-------------|
| Compte par Riot ID | `GET https://europe.api.riotgames.com/riot/account/v1/accounts/by-riot-id/{gameName}/{tagLine}` | Retourne le PUUID |
| Invocateur par PUUID | `GET https://euw1.api.riotgames.com/lol/summoner/v4/summoners/by-puuid/{puuid}` | Infos profil |
| Historique des matchs | `GET https://europe.api.riotgames.com/lol/match/v5/matches/by-puuid/{puuid}/ids` | Liste des IDs de matchs |
| Détail d'un match | `GET https://europe.api.riotgames.com/lol/match/v5/matches/{matchId}` | Stats complètes d'une partie |
| Partie en cours | `GET https://euw1.api.riotgames.com/lol/spectator/v5/active-games/by-summoner/{encryptedPUUID}` | Infos live game via Riot API |

> **Régions :** Pour l'Europe, utilise `euw1.api.riotgames.com` pour les données joueur
> et `europe.api.riotgames.com` pour les matchs (v5). Les deux sont différentes.

**Rate limits :** 20 requêtes/seconde, 100 requêtes/2 minutes (clé de développement)

---

### 2. LCU API — League Client Update (locale)

API REST exposée par le **client League of Legends** sur ton PC quand il est ouvert.
Permet d'accéder à la champion select, aux infos du compte connecté, etc.

**Comment ça marche :**
- Le client LoL génère un fichier `lockfile` au démarrage
- Ce fichier contient le port et le mot de passe temporaires de l'API locale
- **Chemin du lockfile (Windows) :** `C:\Riot Games\League of Legends\lockfile`
- **Format :** `LeagueClient:PID:PORT:PASSWORD:PROTOCOL`

**Exemple de lockfile :**
```
LeagueClient:12345:50123:abc123xyz:https
```

**Connexion :**
```
URL de base : https://127.0.0.1:{PORT}
Auth : Basic auth — username: "riot", password: {PASSWORD}
SSL : Certificat auto-signé → ignorer la validation SSL
```

**Endpoints utiles :**

| Endpoint | Description |
|----------|-------------|
| `GET /lol-summoner/v1/current-summoner` | Joueur connecté (nom, niveau, PUUID) |
| `GET /lol-champ-select/v1/session` | Session de champion select (picks, bans, équipe) |
| `GET /lol-match-history/v1/products/lol/{puuid}/matches` | Historique local |

> **Important :** La LCU API n'est PAS officielle. Riot la tolère mais ne la garantit pas.
> Elle peut changer sans prévenir lors d'une mise à jour du client.

---

### 3. Live Game API (locale, port 2999)

API HTTP exposée par le **jeu lui-même** (pas le client) pendant une partie.
Disponible uniquement quand tu es en jeu.

**Connexion :**
```
URL de base : https://127.0.0.1:2999
Auth : Aucune
SSL : Certificat auto-signé → ignorer la validation SSL
```

**Endpoints disponibles :**

| Endpoint | Description |
|----------|-------------|
| `GET /liveclientdata/allgamedata` | Toutes les données de la partie (joueurs, événements, timer) |
| `GET /liveclientdata/activeplayer` | Données du joueur actif (runes, stats, gold) |
| `GET /liveclientdata/playerlist` | Liste de tous les joueurs avec leurs stats |
| `GET /liveclientdata/eventdata` | Événements de la partie (kills, objectifs, etc.) |
| `GET /liveclientdata/gamestats` | Timer, mode de jeu, état de la partie |

**Stratégie de polling :** interroger `/allgamedata` toutes les 2-5 secondes pendant la partie.

---

### 4. Data Dragon (CDN statique de Riot)

CDN public de Riot pour toutes les images et données statiques (champions, items, runes).
Aucune authentification requise.

**URL de base :** `https://ddragon.leagueoflegends.com/cdn/{version}/`

**Récupérer la dernière version :**
```
GET https://ddragon.leagueoflegends.com/api/versions.json
→ retourne un tableau, le premier élément est la version actuelle (ex: "14.10.1")
```

**Assets utiles :**

| Ressource | URL |
|-----------|-----|
| Données champions | `https://ddragon.leagueoflegends.com/cdn/{version}/data/fr_FR/champion.json` |
| Icône champion | `https://ddragon.leagueoflegends.com/cdn/{version}/img/champion/{ChampionName}.png` |
| Splash art | `https://ddragon.leagueoflegends.com/cdn/img/champion/splash/{ChampionName}_0.jpg` |
| Données items | `https://ddragon.leagueoflegends.com/cdn/{version}/data/fr_FR/item.json` |
| Icône item | `https://ddragon.leagueoflegends.com/cdn/{version}/img/item/{itemId}.png` |
| Icône invocateur | `https://ddragon.leagueoflegends.com/cdn/{version}/img/profileicon/{iconId}.png` |

**Stratégie de cache :** télécharger et stocker localement dans `assets/` au premier lancement.
Les données ne changent qu'aux patchs.

---

## Overlay Electron — Notes techniques

La fenêtre overlay est une `BrowserWindow` Electron avec ces options :

```javascript
{
  transparent: true,       // fond transparent
  alwaysOnTop: true,       // toujours au-dessus des autres fenêtres
  skipTaskbar: true,       // pas visible dans la barre des tâches
  focusable: false,        // ne vole pas le focus (important pour jouer)
  frame: false,            // sans bordure Windows
  webPreferences: {
    nodeIntegration: false,
    contextIsolation: true
  }
}
```

Pour rendre l'overlay "cliquable à travers" (ne bloque pas les clics in-game) :
```javascript
overlayWindow.setIgnoreMouseEvents(true, { forward: true });
```

---

## Installation

### Prérequis
- [Node.js 20+](https://nodejs.org) installé
- [Git](https://git-scm.com) installé
- Un compte Riot Games + clé API sur [developer.riotgames.com](https://developer.riotgames.com)

### Étapes

```bash
# 1. Cloner le repo
git clone https://github.com/eliottvanw-code/LOLGRAPH.git
cd LOLGRAPH

# 2. Installer les dépendances
npm install

# 3. Configurer la clé API
# Créer un fichier .env à la racine :
# RIOT_API_KEY=RGAPI-ta-cle-ici

# 4. Lancer en mode développement
npm run dev

# 5. Builder l'application (exe)
npm run build
```

---

## Roadmap

### Phase 1 — Fondations
- [ ] Initialiser le projet Electron + React avec electron-vite
- [ ] Configurer `.env` pour la clé API Riot
- [ ] Implémenter la lecture du lockfile LCU
- [ ] Connexion à la LCU API (account connecté)

### Phase 2 — Historique & Stats
- [ ] Recherche d'un joueur par Riot ID (gameName#tagLine)
- [ ] Affichage de l'historique des 20 derniers matchs
- [ ] Détail d'un match (KDA, items, CS, dégâts, etc.)
- [ ] Statistiques globales (winrate, KDA moyen, champions joués)

### Phase 3 — Overlay In-Game
- [ ] Fenêtre overlay transparente always-on-top
- [ ] Détection automatique d'une partie en cours (polling port 2999)
- [ ] Affichage des stats live (or, KDA, CS, timer)
- [ ] Liste des joueurs des deux équipes avec leurs stats

### Phase 4 — Finitions
- [ ] Cache local des assets Data Dragon
- [ ] Interface soignée (thème sombre, style LoL)
- [ ] Build en `.exe` installable

---

## Notes importantes

- **Ne jamais committer le fichier `.env`** — il contient ta clé API. Il est dans le `.gitignore`.
- **La LCU API n'est pas officielle** — elle peut changer ou disparaître sans prévenir lors d'une mise à jour de LoL.
- **Port 2999** — uniquement disponible pendant une partie. L'app doit détecter son absence et attendre.
- **`127.0.0.1` = localhost** — cette adresse désigne toujours "ce PC". L'app est entièrement portable : elle fonctionnera identiquement sur n'importe quel PC avec LoL installé, sans aucun changement de configuration.
- **SSL auto-signé** — LCU et Live Game API utilisent HTTPS avec des certificats auto-signés. Dans Electron, désactiver la vérification SSL pour les requêtes localhost uniquement.

---

## Ressources

- [Riot Developer Portal](https://developer.riotgames.com) — clé API, documentation officielle
- [Documentation Riot API](https://developer.riotgames.com/apis) — tous les endpoints
- [Hextechdocs — LCU API](https://hextechdocs.dev/getting-started-with-the-lcu-api/) — guide LCU non officiel
- [Live Game API — port 2999](https://github.com/oracle-devrel/leagueoflegends-optimizer/blob/main/articles/article5.md) — documentation
- [Data Dragon](https://developer.riotgames.com/docs/lol#data-dragon) — assets statiques
- [electron-vite](https://electron-vite.org) — template Electron + Vite + React
- [Electron — Fenêtres transparentes](https://www.electronjs.org/docs/latest/tutorial/window-customization) — overlay

---

*Projet personnel — usage privé uniquement.*
