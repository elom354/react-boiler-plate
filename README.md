React Clean Architecture Boilerplate

Un boilerplate moderne basé sur React + Vite + TypeScript + TailwindCSS + shadcn/ui, avec une structure inspirée de la Clean Architecture pour garder une séparation claire entre UI, pages et logique métier.

📂 Structure du projet
src/
 ├─ app/                # Configuration et styles globaux
 │   ├─ styles/         # Fichiers CSS globaux (ex: globals.css, tailwind.css)
 │   └─ providers/      # Context providers (Theme, Router, Query, etc.)
 │
 ├─ components/         # Composants UI réutilisables (boutons, cartes, modals...)
 │
 ├─ pages/              # Pages de l’application (Dashboard, Profile, etc.)
 │
 ├─ services/           # Logique d'accès backend (API calls, stockage, etc.)
 │   ├─ api/            # Fichiers centralisant les appels API
 │   └─ config/         # Base URL, clés API, etc.
 │
 ├─ utils/              # Fonctions utilitaires génériques
 │
 ├─ App.tsx             # Composant racine
 └─ main.tsx            # Point d’entrée de l’application

⚡ Installation
# 1. Installer les dépendances
pnpm install   # ou npm install / yarn install

# 2. Lancer en mode développement
pnpm dev       # ou npm run dev / yarn dev

# 3. Build de production
pnpm build

# 4. Aperçu du build
pnpm preview

🎨 UI & Styles

TailwindCSS : utilitaires CSS modernes.

shadcn/ui : bibliothèque de composants déjà stylés avec Tailwind.

👉 Pour ajouter un composant shadcn :

npx shadcn@latest add button

🔗 API & Services

Les appels backend passent par src/services/api/.

La configuration (base URL, clés API, etc.) est centralisée dans src/services/config/api.ts.

Exemple src/services/config/api.ts :

export const API_CONFIG = {
  baseURL: "http://localhost:3000/api",
  apiKey: "your-api-key-here",
}


Exemple d’un service simple (src/services/api/userService.ts) :

import { API_CONFIG } from "../config/api"

export async function fetchUsers() {
  const res = await fetch(`${API_CONFIG.baseURL}/users`, {
    headers: {
      "Authorization": `Bearer ${API_CONFIG.apiKey}`,
    },
  })
  return res.json()
}

🛠 Outils intégrés

React 18 avec TypeScript

Vite pour le bundling rapide

TailwindCSS pour le style utilitaire

shadcn/ui pour des composants élégants et réutilisables

ESLint & Prettier (optionnel, à ajouter si besoin)

🚧 À venir

Gestion de l’état (React Query / Zustand / Redux selon besoin)

Authentification (login/logout, tokens)

Tests unitaires (Vitest / Testing Library)