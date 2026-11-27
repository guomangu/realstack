# 05 — Frontend Universel (Expo Router), SPA, Offline & SEO

> **Chapitre 5** | **Statut :** Socle `[IMPL]` + SPA/Offline/SEO `[SPEC]` | **Maj :** 2026-11-27
> **Voir aussi :** [06_charte_ux_ui.md](./06_charte_ux_ui.md) (tokens & UX/UI) · [03_backend_db_modele.md](./03_backend_db_modele.md) (API)

## 1. Compatibilité universelle & Configuration API `[IMPL]`

- **1 codebase → 3 cibles :** Web (SPA / static rendering / SSR via React Native Web), Android natif, iOS natif (Expo 57 + Expo Router 57 + React Native 0.86).
- **Résolution API (`frontend/src/lib/config.ts`) :** `resolveApiBaseUrl()` lit `EXPO_PUBLIC_API_URL` (défaut `http://localhost:3000`). Sur Android (`Platform.OS === 'android'`), réécrit automatiquement `localhost`/`127.0.0.1` en `10.0.2.2`.
- **Client HTTP (`frontend/src/lib/api.ts`) :** `requestJson<T>()` avec `AbortController`, timeout 8 s, propagation d'annulation externe, erreurs typées `ClientApiError(status, code, message)`.
  - Fonctions : `fetchHealth(signal?)`, `fetchLocations({ q?, limit?, signal? })` (clamp `1..200`), `triggerHarvest(adapter, externalId, signal?)`.

## 2. Routes & Modules actuels `[IMPL]`

| Chemin (`frontend/src/`) | Rôle |
| :--- | :--- |
| `app/_layout.tsx` | Layout racine Expo Router, onglets (`AppTabs`). |
| `app/index.tsx` | Écran Accueil : état système (`/health`), liste des `LocationCard`, bouton `Actualiser`. |
| `app/explore.tsx` | Écran Explorer : recherche locale `/api/locations?q=...`, déclencheur tag `+ Collecter` → `HarvestBubble`. |
| `hooks/use-locations.ts` | `useStackOverview(limit)` : charge santé + locations avec annulation au démontage et `finally`. |
| `components/glass-surface.tsx` | Surface vitrée bleu clair arrondie (`Radius.card = 20`), `backdropFilter: blur(12px)` Web + repli opaque natif. |
| `components/async-section.tsx` | Enveloppe unifiée `loading` / `error` (+ `Réessayer`) / `empty` / `success` (sans masquer les données déjà affichées lors d'un refresh). |
| `components/location-card.tsx` | Carte d'entité normalisée (titre, badge source, description ou « indisponible », coords WGS 84 + distance). |
| `components/harvest-bubble.tsx` | Bulle contextuelle (1 champ) appelant `POST /api/harvest/example`. |

## 3. Architecture Cible : Routes & Composants `[SPEC]`

### Arborescence cible (`frontend/src/app/`)
```text
app/
├── _layout.tsx               # Providers (thème, réseau, cache local)
├── (tabs)/                   # Menu principal persistant (Accueil, Recherche, Compte)
│   ├── index.tsx
│   ├── search.tsx
│   └── account.tsx
├── entity/[type]/[slug].tsx  # Détail d'entité (URL sémantique)
└── discussion/[id].tsx       # Discussion & panier lié
```

### Modules réutilisables cibles
- **Implémentés :** `GlassSurface`, `AsyncSection`, `LocationCard`, `HarvestBubble`.
- **À créer :** `EntityCard`, `EntityHeader`, `RelationList` (enfants + complétude), `LoadingSpinner`, `ErrorState`, `ActionTag` (pilule collée à la valeur), `ProgressiveForm` (bulle contextuelle 1–2 champs max).

## 4. États asynchrones, Couches de Données & Mode Hors-Ligne `[SPEC]`

### Contrat d'états visuels
| État | Comportement UI obligatoire |
| :--- | :--- |
| `loading` | Spinner local ou squelette **uniquement** sur la zone concernée (jamais d'écran blanc global). |
| `partial` | Données parentes affichées + spinner local sur les enfants en cours d'hydratation. |
| `success` | Données complètes, réordonnées selon le contexte métier (jamais payload brut API). |
| `empty` | Message explicite (« information indisponible ») + action pertinente. |
| `error` | Message lisible + bouton `Réessayer`, **sans effacer** les données déjà visibles. |
| `offline` | Bandeau discret « hors-ligne » + service depuis le cache local persistant. |

> **Invariants :** reset `loading` dans `finally` ; annuler les requêtes au démontage (`AbortController`).

### 4 couches de données client (`[SPEC]`)
1. **État serveur** (source de vérité).
2. **Cache local persistant** (`AsyncStorage` / `services/local-cache.ts`) : réponses normalisées + date de fraîcheur (jamais de données sensibles en clair).
3. **Cache mémoire** : rendu instantané et déduplication.
4. **File de mutations hors-ligne** (`useNetworkState` + `useOfflineQueue`) : écritures stockées avec clé idempotente, rejouées dans l'ordre à la reconnexion (backoff + plafond), conflits résolus en conservant la version serveur + proposition locale + log, invalidation via bus réactif (`emitEntityChanged`).

## 5. SEO, URLs & Performance Appareils Modestes `[SPEC]`

- **URLs sémantiques lisibles :** `/entity/place/<slug>`, `/u/<slug>` (jamais d'ID opaque seul).
- **Métadonnées :** `og:title`, `og:description`, `og:image`, `og:url` + Schema.org JSON-LD (`Person`, `Organization`, `Service`) sur chaque page publique + `GET /api/sitemap.xml` dynamique.
- **Performance :** listes virtualisées > 50 éléments, lazy-loading images/sections secondaires, animations limitées à `opacity` et `transform`, jamais de `backdrop-filter` animé ni sur toute une liste virtualisée.
